# Praktikum 09: IAM, OIDC, PKCE, dan RBAC dengan Keycloak

> **Mata Kuliah:** Workshop DevOps  
> **Dosen Pengampu:** Dr. Ferry Astika Saputra, S.T., M.Sc.  
> **Kelompok:** 5  
> **Anggota:**
> - Muhammad Fajrul Fatih Abul ‘Ilmi (3124600040)
> - Nur Aini Agusthina (3124600050)
> - Abdullah Falich (3124600059)
> 
> **Program Studi:** D4 Teknik Informatika, Departemen Teknik Informatika dan Komputer  
> **Institusi:** Politeknik Elektronika Negeri Surabaya (PENS) - 2026

---

## Ringkasan & Hasil Belajar

Aktivitas laboratorium ini membangun **Keycloak 26.7.2** dan **PostgreSQL 17.11** sebagai layanan Identity and Access Management (IAM), kemudian menghubungkannya dengan aplikasi **Flask** (*relying party*) melalui **OpenID Connect (OIDC) Authorization Code Flow** dengan **PKCE (`S256`)** serta penegakan **Role-Based Access Control (RBAC)**.

> **Batas penggunaan:** Konfigurasi ini dirancang untuk laboratorium lokal pada satu laptop (`start-dev` dan HTTP pada antarmuka loopback `127.0.0.1`). Mode ini tidak boleh dipindahkan langsung ke lingkungan produksi tanpa mode `start`, TLS/HTTPS, hostname publik tervalidasi, secret manager, backup, high availability, dan monitoring.

Setelah menyelesaikan praktikum ini, mahasiswa mampu:
1. Menjelaskan perbedaan autentikasi, otorisasi, OAuth 2.0, dan OpenID Connect.
2. Menjalankan Keycloak 26.7.2 dengan PostgreSQL 17.11 dalam Docker Compose.
3. Mengelola *realm*, *confidential client*, pengguna, *realm role*, dan *scope mapping* sebagai kode (*Infrastructure/IAM as Code*).
4. Menerapkan Authorization Code Flow dengan PKCE `S256` pada aplikasi Flask menggunakan Authlib.
5. Membuktikan penerapan RBAC melalui pengujian positif (`200 OK`) dan pengujian negatif (`302`/`400`/`403`).
6. Mengumpulkan *evidence* teknis yang terverifikasi tanpa membocorkan password, *client secret*, cookie sesi, atau token utuh.

---

## Arsitektur & Trust Boundary

```mermaid
flowchart TD
    U["Browser pengguna"] -->|"HTTP loopback (127.0.0.1:5000)"| A["Flask relying party"]
    U -->|"Login & consent (keycloak.localhost:8080)"| K["Keycloak identity provider"]
    A -->|"Code ditukar dengan token (iam-net)"| K
    K -->|"JDBC pada jaringan internal (iam-net)"| D["PostgreSQL (db:5432)"]
    A -->|"Enforcement role viewer/admin"| P["Endpoint terlindungi (/viewer, /admin)"]
```

- **Trust boundary** terdiri atas browser pengguna, relying party (`app`), identity provider (`keycloak`), dan database (`db`).
- Browser hanya mengakses port `5000` (Flask) dan `8080` (Keycloak) melalui `127.0.0.1`; port manajemen `9000` dibatasi pada loopback untuk readiness check.
- PostgreSQL (`db:5432`) berada murni pada network internal `iam-net` (`internal: true`) tanpa *port mapping* ke host.
- Nama `keycloak.localhost` digunakan sebagai issuer yang konsisten: browser mengaksesnya sebagai loopback, sedangkan Docker DNS memetakannya ke service `keycloak` melalui network alias.

| Komponen | Alamat | Fungsi Keamanan |
|---|---|---|
| Flask (`app`) | `http://localhost:5000` | OIDC relying party, manajemen cookie sesi `HttpOnly`, dan enforcement RBAC |
| Keycloak (`keycloak`) | `http://keycloak.localhost:8080` | Autentikasi, sesi SSO, penerbit token OIDC, dan validasi PKCE `S256` |
| Management | `http://localhost:9000/health/ready` | Endpoint readiness lokal (tidak dipublikasikan pada produksi) |
| PostgreSQL (`db`) | `db:5432` pada `iam-net` | Penyimpanan persisten state Keycloak tanpa eksposur port host |
| Realm | `devsecops-lab` | Batas administrasi identitas laboratorium |

### Versi Komponen yang Digunakan

| Komponen | Versi / Tag | Peran |
|---|---|---|
| Keycloak | `quay.io/keycloak/keycloak:26.7.2` | Identity Provider (OIDC / OAuth 2.0) |
| PostgreSQL | `postgres:17.11-alpine3.24` | Backend database relasional Keycloak |
| Python | `python:3.11.16-slim` | Base image multi-stage build aplikasi Flask |
| Flask | `3.1.3` | Web framework relying party |
| Authlib | `1.7.2` | OIDC/OAuth client, PKCE `S256`, & validasi ID Token (`state`/`nonce`) |
| Requests | `2.32.3` | HTTP client dependency untuk `Authlib` Flask integration |
| Gunicorn | `26.1.0` | WSGI server produksi |

---

## PRAKTIKUM

### 1. Menyiapkan Direktori Kerja (`lab-9/`)

```bash
mkdir -p lab-9/{app,realm,scripts,reports}
cd lab-9
touch reports/.gitkeep
```

Struktur direktori proyek:

```text
lab-9/
├── .dockerignore
├── .env.example
├── .env                        # Dibuat secara lokal oleh scripts/generate-env.sh (tidak di-commit)
├── .gitignore
├── compose.yaml
├── reports-manifest-sha256.txt # Manifest checksum seluruh file evidence
├── app/
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
├── realm/
│   └── devsecops-lab-realm.json
├── reports/
│   └── .gitkeep
└── scripts/
    ├── collect-evidence.sh
    ├── generate-env.sh
    ├── negative-tests.sh
    └── validate-lab.sh
```

---

### 2. Konfigurasi Environment, Git, & Docker Ignore

#### File `.env.example`

> **Nama file:** `.env.example`  
> **Lokasi:** `lab-9/.env.example`

```dotenv
POSTGRES_DB=keycloak
POSTGRES_USER=keycloak
POSTGRES_PASSWORD=GANTI_DENGAN_NILAI_ACAK

KC_BOOTSTRAP_ADMIN_USERNAME=kcadmin
KC_BOOTSTRAP_ADMIN_PASSWORD=GANTI_DENGAN_NILAI_ACAK

FLASK_CLIENT_ID=flask-app
FLASK_CLIENT_SECRET=GANTI_DENGAN_NILAI_ACAK
FLASK_SESSION_SECRET=GANTI_DENGAN_NILAI_ACAK

MAHASISWA_PASSWORD=GANTI_DENGAN_NILAI_ACAK
ADMINLAB_PASSWORD=GANTI_DENGAN_NILAI_ACAK
```

#### File `.gitignore`

> **Nama file:** `.gitignore`  
> **Lokasi:** `lab-9/.gitignore`

```gitignore
.env
reports/*
!reports/.gitkeep
__pycache__/
*.py[cod]
.pytest_cache/
```

#### File `.dockerignore`

> **Nama file:** `.dockerignore`  
> **Lokasi:** `lab-9/.dockerignore`

```dockerignore
.env
.git
.gitignore
reports
realm
scripts
__pycache__
*.pyc
*.pyo
```

---

### 3. Konfigurasi Realm Keycloak sebagai Kode

#### File `realm/devsecops-lab-realm.json`

> **Nama file:** `devsecops-lab-realm.json`  
> **Lokasi:** `lab-9/realm/devsecops-lab-realm.json`  
> **Catatan:** Client dikonfigurasi sebagai *confidential client* dengan `standardFlowEnabled: true`, mewajibkan PKCE `S256`, menonaktifkan *implicit* dan *direct access grant*, serta menambahkan `protocolMappers` (`oidc-usermodel-realm-role-mapper`) agar `realm_access.roles` disertakan pada klaim ID Token dan UserInfo.

```json
{
  "realm": "devsecops-lab",
  "displayName": "Laboratorium DevSecOps",
  "enabled": true,
  "registrationAllowed": false,
  "resetPasswordAllowed": false,
  "rememberMe": false,
  "verifyEmail": false,
  "bruteForceProtected": true,
  "accessTokenLifespan": 300,
  "ssoSessionIdleTimeout": 900,
  "ssoSessionMaxLifespan": 28800,
  "roles": {
    "realm": [
      {
        "name": "viewer",
        "description": "Membaca resource yang telah diautentikasi"
      },
      {
        "name": "admin",
        "description": "Mengakses endpoint administrasi aplikasi lab"
      }
    ]
  },
  "clients": [
    {
      "clientId": "${FLASK_CLIENT_ID}",
      "name": "Flask DevSecOps Lab",
      "enabled": true,
      "protocol": "openid-connect",
      "publicClient": false,
      "secret": "${FLASK_CLIENT_SECRET}",
      "clientAuthenticatorType": "client-secret",
      "standardFlowEnabled": true,
      "implicitFlowEnabled": false,
      "directAccessGrantsEnabled": false,
      "serviceAccountsEnabled": false,
      "fullScopeAllowed": false,
      "rootUrl": "http://localhost:5000",
      "baseUrl": "http://localhost:5000/",
      "redirectUris": [
        "http://localhost:5000/callback"
      ],
      "webOrigins": [
        "http://localhost:5000"
      ],
      "attributes": {
        "pkce.code.challenge.method": "S256",
        "post.logout.redirect.uris": "http://localhost:5000/logged-out"
      },
      "defaultClientScopes": [
        "web-origins",
        "acr",
        "roles",
        "profile",
        "basic",
        "email"
      ],
      "protocolMappers": [
        {
          "name": "realm-roles-in-id-and-userinfo",
          "protocol": "openid-connect",
          "protocolMapper": "oidc-usermodel-realm-role-mapper",
          "consentRequired": false,
          "config": {
            "multivalued": "true",
            "userinfo.token.claim": "true",
            "id.token.claim": "true",
            "access.token.claim": "true",
            "claim.name": "realm_access.roles",
            "jsonType.label": "String"
          }
        }
      ]
    }
  ],
  "scopeMappings": [
    {
      "client": "${FLASK_CLIENT_ID}",
      "roles": [
        "viewer",
        "admin"
      ]
    }
  ],
  "users": [
    {
      "username": "mahasiswa1",
      "enabled": true,
      "emailVerified": true,
      "firstName": "Mahasiswa",
      "lastName": "Viewer",
      "email": "mahasiswa1@example.invalid",
      "realmRoles": [
        "viewer"
      ],
      "credentials": [
        {
          "type": "password",
          "value": "${MAHASISWA_PASSWORD}",
          "temporary": false
        }
      ]
    },
    {
      "username": "adminlab",
      "enabled": true,
      "emailVerified": true,
      "firstName": "Administrator",
      "lastName": "Laboratorium",
      "email": "adminlab@example.invalid",
      "realmRoles": [
        "viewer",
        "admin"
      ],
      "credentials": [
        {
          "type": "password",
          "value": "${ADMINLAB_PASSWORD}",
          "temporary": false
        }
      ]
    }
  ]
}
```

---

### 4. Aplikasi Flask OIDC Relying Party & Dockerfile Hardening

#### File `app/requirements.txt`

> **Nama file:** `requirements.txt`  
> **Lokasi:** `lab-9/app/requirements.txt`

```text
Flask==3.1.3
Authlib==1.7.2
requests==2.32.3
gunicorn==26.1.0
```

#### File `app/app.py`

> **Nama file:** `app.py`  
> **Lokasi:** `lab-9/app/app.py`

```python
import os
from functools import wraps
from authlib.integrations.base_client.errors import OAuthError
from authlib.integrations.flask_client import OAuth
from flask import Flask, jsonify, redirect, render_template_string, session, url_for


ISSUER = os.getenv(
    "OIDC_ISSUER",
    "http://keycloak.localhost:8080/realms/devsecops-lab",
).rstrip("/")
CLIENT_ID = os.environ["OIDC_CLIENT_ID"]

app = Flask(__name__)
app.secret_key = os.environ["FLASK_SESSION_SECRET"]
app.config.update(
    SESSION_COOKIE_NAME="devsecops_lab_session",
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SAMESITE="Lax",
    SESSION_COOKIE_SECURE=False,
    PERMANENT_SESSION_LIFETIME=900,
)

oauth = OAuth(app)
oauth.register(
    name="keycloak",
    client_id=CLIENT_ID,
    client_secret=os.environ["OIDC_CLIENT_SECRET"],
    server_metadata_url=f"{ISSUER}/.well-known/openid-configuration",
    client_kwargs={
        "scope": "openid profile email roles",
        "code_challenge_method": "S256",
        "token_endpoint_auth_method": "client_secret_basic",
    },
)


def current_user():
    return session.get("user")


def require_role(required_role):
    def decorator(view):
        @wraps(view)
        def wrapped(*args, **kwargs):
            user = current_user()
            if not user:
                return redirect(url_for("login"))
            if required_role not in user.get("roles", []):
                return jsonify(
                    error="forbidden",
                    required_role=required_role,
                ), 403
            return view(*args, **kwargs)

        return wrapped

    return decorator


@app.get("/")
def home():
    return render_template_string(
        """
        <!doctype html>
        <html lang="id">
        <head>
          <meta charset="utf-8">
          <title>DevSecOps IAM Lab</title>
          <style>
            body { font: 16px system-ui; max-width: 820px; margin: 3rem auto; }
            nav a { margin-right: 1rem; }
            code, pre { background: #f3f4f6; padding: .2rem .4rem; }
            pre { padding: 1rem; overflow: auto; }
          </style>
        </head>
        <body>
          <h1>Laboratorium IAM dan RBAC</h1>
          <nav>
            <a href="{{ url_for('login') }}">Login</a>
            <a href="{{ url_for('viewer') }}">Viewer</a>
            <a href="{{ url_for('admin') }}">Admin</a>
            <a href="{{ url_for('local_logout') }}">Logout lokal</a>
            <a href="{{ url_for('sso_logout') }}">Logout SSO</a>
          </nav>
          {% if user %}
            <h2>Identitas tervalidasi</h2>
            <pre>{{ user | tojson(indent=2) }}</pre>
          {% else %}
            <p>Belum terdapat sesi lokal. Gunakan tautan <strong>Login</strong>.</p>
          {% endif %}
        </body>
        </html>
        """,
        user=current_user(),
    )


@app.get("/login")
def login():
    redirect_uri = url_for("callback", _external=True)
    return oauth.keycloak.authorize_redirect(redirect_uri)


@app.get("/callback")
def callback():
    token = oauth.keycloak.authorize_access_token()
    claims = token.get("userinfo", {})
    roles = claims.get("realm_access", {}).get("roles", [])
    session.clear()
    session["user"] = {
        "sub": claims.get("sub"),
        "preferred_username": claims.get("preferred_username"),
        "email": claims.get("email"),
        "roles": sorted(set(roles)),
    }
    return redirect(url_for("home"))


@app.get("/viewer")
@require_role("viewer")
def viewer():
    return jsonify(
        result="PASS",
        message="Role viewer diterima.",
        user=current_user()["preferred_username"],
    )


@app.get("/admin")
@require_role("admin")
def admin():
    return jsonify(
        result="PASS",
        message="Role admin diterima.",
        user=current_user()["preferred_username"],
    )


@app.get("/logout")
def local_logout():
    session.clear()
    return redirect(url_for("home"))


@app.get("/logout-sso")
def sso_logout():
    session.clear()
    return oauth.keycloak.logout_redirect(
        post_logout_redirect_uri=url_for("logged_out", _external=True),
        client_id=CLIENT_ID,
    )


@app.get("/logged-out")
def logged_out():
    oauth.keycloak.validate_logout_response()
    session.clear()
    return redirect(url_for("home"))


@app.get("/healthz")
def healthz():
    return jsonify(status="UP")


@app.errorhandler(OAuthError)
def oauth_error(error):
    app.logger.warning("OIDC request rejected: %s", error.error)
    return jsonify(error="oidc_request_rejected"), 400
```

#### File `app/Dockerfile`

> **Nama file:** `Dockerfile`  
> **Lokasi:** `lab-9/app/Dockerfile`

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.11.16-slim AS builder

ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1 \
    PYTHONDONTWRITEBYTECODE=1

WORKDIR /build
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:${PATH}"

COPY requirements.txt .
RUN pip install --no-cache-dir --requirement requirements.txt

FROM python:3.11.16-slim AS runtime

ENV PATH="/opt/venv/bin:${PATH}" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

RUN groupadd --gid 10001 appgroup \
    && useradd --uid 10001 --gid appgroup --no-create-home --shell /usr/sbin/nologin appuser

WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
COPY --chown=10001:10001 app.py .

USER 10001:10001
EXPOSE 5000

HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=5 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/healthz', timeout=2)"]

CMD ["gunicorn", "--bind=0.0.0.0:5000", "--workers=2", "--threads=2", "--timeout=30", "app:app"]
```

---

### 5. Orkestrasi Docker Compose (`compose.yaml`)

> **Nama file:** `compose.yaml`  
> **Lokasi:** `lab-9/compose.yaml`  
> **Catatan Arsitektur Jaringan:** `db` ditempatkan eksklusif pada `iam-net` (`internal: true`) tanpa eksposur port host, sedangkan `keycloak` dan `app` terhubung ke `iam-net` (untuk komunikasi internal database & OIDC backchannel) serta `edge-net` agar *port binding* `127.0.0.1` (`8080`, `9000`, `5000`) dapat dipublikasikan di Docker Engine.

```yaml
name: devsecops-bab09

services:
  db:
    image: postgres:17.11-alpine3.24
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB:?POSTGRES_DB wajib diisi}
      POSTGRES_USER: ${POSTGRES_USER:?POSTGRES_USER wajib diisi}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?POSTGRES_PASSWORD wajib diisi}
    volumes:
      - keycloak-db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 20
    networks:
      - iam-net
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - DAC_OVERRIDE
      - FOWNER
      - SETGID
      - SETUID
    pids_limit: 200
    mem_limit: 512m

  keycloak:
    image: quay.io/keycloak/keycloak:26.7.2
    restart: unless-stopped
    command:
      - start-dev
      - --import-realm
    environment:
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://db:5432/${POSTGRES_DB}
      KC_DB_USERNAME: ${POSTGRES_USER}
      KC_DB_PASSWORD: ${POSTGRES_PASSWORD}
      KC_BOOTSTRAP_ADMIN_USERNAME: ${KC_BOOTSTRAP_ADMIN_USERNAME}
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${KC_BOOTSTRAP_ADMIN_PASSWORD}
      KC_HOSTNAME: http://keycloak.localhost:8080
      KC_HEALTH_ENABLED: "true"
      KC_METRICS_ENABLED: "true"
      FLASK_CLIENT_ID: ${FLASK_CLIENT_ID}
      FLASK_CLIENT_SECRET: ${FLASK_CLIENT_SECRET}
      MAHASISWA_PASSWORD: ${MAHASISWA_PASSWORD}
      ADMINLAB_PASSWORD: ${ADMINLAB_PASSWORD}
    volumes:
      - ./realm/devsecops-lab-realm.json:/opt/keycloak/data/import/devsecops-lab-realm.json:ro
    ports:
      - "127.0.0.1:8080:8080"
      - "127.0.0.1:9000:9000"
    depends_on:
      db:
        condition: service_healthy
    networks:
      iam-net:
        aliases:
          - keycloak.localhost
      edge-net:
        aliases:
          - keycloak.localhost
    security_opt:
      - no-new-privileges:true
    pids_limit: 400
    mem_limit: 1024m

  app:
    build:
      context: ./app
    image: devsecops-bab09-flask:1.0
    restart: unless-stopped
    environment:
      FLASK_SESSION_SECRET: ${FLASK_SESSION_SECRET}
      OIDC_CLIENT_ID: ${FLASK_CLIENT_ID}
      OIDC_CLIENT_SECRET: ${FLASK_CLIENT_SECRET}
      OIDC_ISSUER: http://keycloak.localhost:8080/realms/devsecops-lab
    ports:
      - "127.0.0.1:5000:5000"
    depends_on:
      - keycloak
    networks:
      - iam-net
      - edge-net
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=32m
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    pids_limit: 100
    mem_limit: 256m

networks:
  iam-net:
    internal: true
  edge-net:
    driver: bridge

volumes:
  keycloak-db-data:
```

---

### 6. Otomasi Skrip Pengujian & Evidence (`scripts/`)

#### `scripts/generate-env.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "${BASH_SOURCE[0]}")/.."
umask 077

if [[ -e .env ]]; then
  echo "ERROR: .env sudah ada; file tidak ditimpa." >&2
  exit 1
fi

command -v openssl >/dev/null 2>&1 || {
  echo "ERROR: openssl tidak ditemukan." >&2
  exit 1
}

random_hex() {
  openssl rand -hex 24
}

cat > .env <<EOF
POSTGRES_DB=keycloak
POSTGRES_USER=keycloak
POSTGRES_PASSWORD=$(random_hex)

KC_BOOTSTRAP_ADMIN_USERNAME=kcadmin
KC_BOOTSTRAP_ADMIN_PASSWORD=$(random_hex)

FLASK_CLIENT_ID=flask-app
FLASK_CLIENT_SECRET=$(random_hex)
FLASK_SESSION_SECRET=$(random_hex)

MAHASISWA_PASSWORD=$(random_hex)
ADMINLAB_PASSWORD=$(random_hex)
EOF

chmod 600 .env 2>/dev/null || true
echo "PASS: .env dibuat. Simpan kredensial di password manager; jangan commit file ini."
```

#### `scripts/validate-lab.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "${BASH_SOURCE[0]}")/.."

if command -v python3 >/dev/null 2>&1 && python3 --version >/dev/null 2>&1; then
  PYTHON_BIN=python3
else
  PYTHON_BIN=python
fi

"$PYTHON_BIN" - <<'PY'
import json
from pathlib import Path

realm_path = Path("realm/devsecops-lab-realm.json")
realm = json.loads(realm_path.read_text(encoding="utf-8"))

assert realm["realm"] == "devsecops-lab"
assert realm["bruteForceProtected"] is True

clients = realm["clients"]
assert len(clients) == 1
client = clients[0]
assert client["publicClient"] is False
assert client["standardFlowEnabled"] is True
assert client["implicitFlowEnabled"] is False
assert client["directAccessGrantsEnabled"] is False
assert client["serviceAccountsEnabled"] is False
assert client["fullScopeAllowed"] is False
assert client["redirectUris"] == ["http://localhost:5000/callback"]
assert all("*" not in uri for uri in client["redirectUris"])
assert client["attributes"]["pkce.code.challenge.method"] == "S256"
assert client["secret"] == "${FLASK_CLIENT_SECRET}"

roles = {item["name"] for item in realm["roles"]["realm"]}
assert roles == {"viewer", "admin"}
users = {item["username"]: set(item["realmRoles"]) for item in realm["users"]}
assert users["mahasiswa1"] == {"viewer"}
assert users["adminlab"] == {"viewer", "admin"}

print("PASS: JSON realm dan kebijakan OIDC/RBAC valid.")
PY

"$PYTHON_BIN" -m py_compile app/app.py

grep -q '^USER 10001:10001$' app/Dockerfile
grep -q 'read_only: true' compose.yaml
grep -q 'cap_drop:' compose.yaml

if [[ -f .env ]]; then
  docker compose config --quiet
else
  echo "INFO: .env belum ada; jalankan scripts/generate-env.sh sebelum validasi Compose."
fi

echo "PASS: validasi statis selesai."
```

#### `scripts/negative-tests.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "${BASH_SOURCE[0]}")/.."
mkdir -p reports

set -a
# shellcheck disable=SC1091
source .env
set +a

failures=0

expect_status() {
  local name="$1"
  local expected="$2"
  local url="$3"
  local actual
  actual="$(curl --silent --output /dev/null --write-out '%{http_code}' "$url")"
  if [[ "$actual" == "$expected" ]]; then
    printf 'PASS: %s menghasilkan HTTP %s\n' "$name" "$actual"
  else
    printf 'FAIL: %s menghasilkan HTTP %s; diharapkan %s\n' "$name" "$actual" "$expected" >&2
    failures=$((failures + 1))
  fi
}

expect_status "viewer tanpa sesi" "302" "http://localhost:5000/viewer"
expect_status "admin tanpa sesi" "302" "http://localhost:5000/admin"

bad_redirect_status="$(curl --silent --output reports/invalid-redirect.html \
  --write-out '%{http_code}' \
  --get 'http://keycloak.localhost:8080/realms/devsecops-lab/protocol/openid-connect/auth' \
  --data-urlencode "client_id=${FLASK_CLIENT_ID}" \
  --data-urlencode 'response_type=code' \
  --data-urlencode 'scope=openid' \
  --data-urlencode 'redirect_uri=http://attacker.invalid/callback' \
  --data-urlencode 'code_challenge=AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA' \
  --data-urlencode 'code_challenge_method=S256')"

if [[ "$bad_redirect_status" == "400" ]]; then
  echo "PASS: redirect URI tidak terdaftar ditolak dengan HTTP 400."
else
  echo "FAIL: redirect URI tidak sah menghasilkan HTTP ${bad_redirect_status}." >&2
  failures=$((failures + 1))
fi

missing_pkce_status="$(curl --silent --dump-header reports/missing-pkce-headers.txt --output reports/missing-pkce.html \
  --write-out '%{http_code}' \
  --get 'http://keycloak.localhost:8080/realms/devsecops-lab/protocol/openid-connect/auth' \
  --data-urlencode "client_id=${FLASK_CLIENT_ID}" \
  --data-urlencode 'response_type=code' \
  --data-urlencode 'scope=openid' \
  --data-urlencode 'redirect_uri=http://localhost:5000/callback')"

if [[ "$missing_pkce_status" == "400" ]]; then
  echo "PASS: permintaan tanpa PKCE ditolak dengan HTTP 400."
elif [[ "$missing_pkce_status" == "302" ]] && grep -qiE 'Location: .*error=invalid_request.*code_challenge' reports/missing-pkce-headers.txt; then
  echo "PASS: permintaan tanpa PKCE ditolak dengan HTTP 302 (OAuth error=invalid_request: Missing code_challenge_method)."
else
  echo "FAIL: permintaan tanpa PKCE menghasilkan HTTP ${missing_pkce_status}." >&2
  failures=$((failures + 1))
fi

direct_grant_status="$(curl --silent --output reports/direct-grant.json \
  --write-out '%{http_code}' \
  --request POST \
  --user "${FLASK_CLIENT_ID}:${FLASK_CLIENT_SECRET}" \
  --data-urlencode 'grant_type=password' \
  --data-urlencode 'username=nonexistent-user' \
  --data-urlencode 'password=not-a-real-password' \
  'http://keycloak.localhost:8080/realms/devsecops-lab/protocol/openid-connect/token')"

if [[ "$direct_grant_status" == "400" || "$direct_grant_status" == "401" ]]; then
  echo "PASS: Direct Access Grant dinonaktifkan dan permintaan ditolak."
else
  echo "FAIL: Direct Access Grant menghasilkan HTTP ${direct_grant_status}." >&2
  failures=$((failures + 1))
fi

printf 'Jumlah kegagalan: %d\n' "$failures"
exit "$failures"
```

#### `scripts/collect-evidence.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "${BASH_SOURCE[0]}")/.."
mkdir -p reports

docker compose ps > reports/compose-ps.txt
docker compose images > reports/compose-images.txt
docker compose config --no-interpolate > reports/compose-no-interpolate.yaml
docker compose logs --no-color --tail 200 > reports/service-logs.txt

set -a
# shellcheck disable=SC1091
source .env
set +a

curl --fail --silent --show-error \
  http://localhost:9000/health/ready \
  > reports/keycloak-readiness.json

curl --fail --silent --show-error \
  http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration \
  > reports/openid-configuration.json

curl --fail --silent --show-error \
  http://localhost:5000/healthz \
  > reports/app-health.json

sha256sum \
  compose.yaml \
  realm/devsecops-lab-realm.json \
  app/Dockerfile \
  app/app.py \
  app/requirements.txt \
  > reports/source-sha256.txt

if grep -R --fixed-strings --quiet "${FLASK_CLIENT_SECRET:-VALUE_NOT_SET}" reports; then
  echo "FAIL: client secret terdeteksi dalam reports." >&2
  exit 1
fi

echo "PASS: evidence tersimpan pada reports/. Tinjau ulang sebelum dibagikan."
```

---

## Eksekusi & Hasil Pengujian Aktual

### A. Pembuatan `.env` dan Validasi Statis

```bash
./scripts/generate-env.sh
./scripts/validate-lab.sh
docker compose config --services
docker compose config --images
```

Output aktual:

```text
PASS: .env dibuat. Simpan kredensial di password manager; jangan commit file ini.
PASS: JSON realm dan kebijakan OIDC/RBAC valid.
PASS: validasi statis selesai.
db
keycloak
app
devsecops-bab09-flask:1.0
postgres:17.11-alpine3.24
quay.io/keycloak/keycloak:26.7.2
```

### B. Build, Startup, dan Kesiapan Service

```bash
docker compose pull
docker compose build --pull app
docker compose up -d
docker compose ps
```

Status container aktual (`reports/compose-ps.txt`):

```text
NAME                         IMAGE                              COMMAND                  SERVICE    CREATED         STATUS                   PORTS
devsecops-bab09-app-1        devsecops-bab09-flask:1.0          "gunicorn --bind=0.0…"   app        5 minutes ago   Up 2 minutes (healthy)   127.0.0.1:5000->5000/tcp
devsecops-bab09-db-1         postgres:17.11-alpine3.24          "docker-entrypoint.s…"   db         5 minutes ago   Up 2 minutes (healthy)   5432/tcp
devsecops-bab09-keycloak-1   quay.io/keycloak/keycloak:26.7.2   "/opt/keycloak/bin/k…"   keycloak   5 minutes ago   Up 2 minutes             127.0.0.1:8080->8080/tcp, 127.0.0.1:9000->9000/tcp
```

Verifikasi readiness Keycloak (`http://localhost:9000/health/ready`) dan health Flask (`http://localhost:5000/healthz`):

```json
{
    "status": "UP",
    "checks": [
        { "name": "Graceful Shutdown", "status": "UP" },
        { "name": "Keycloak database connections async health check", "status": "UP" },
        { "name": "Keycloak Initialized", "status": "UP" }
    ]
}
```

```json
{"status":"UP"}
```

---

### C. Pengujian OIDC Login & RBAC End-to-End

1. **Kondisi awal sebelum login (`http://localhost:5000/`):**  
   Aplikasi menampilkan status belum ada sesi lokal dan menyediakan tautan login OIDC.

   ![Halaman Utama Sebelum Login](uploads/praktikum-09/image-01.png)

2. **Redirect ke Keycloak Identity Provider (`http://keycloak.localhost:8080/realms/devsecops-lab/protocol/openid-connect/auth`):**  
   Klik **Login** mengarahkan browser ke halaman autentikasi Keycloak realm `Laboratorium DevSecOps` dengan parameter `code_challenge` & `code_challenge_method=S256`.

   ![Halaman Login Keycloak](uploads/praktikum-09/image-02.png)

3. **Autentikasi sebagai `mahasiswa1` (role: `viewer`):**  
   Setelah autentikasi sukses, callback memvalidasi token serta menyimpan klaim minimum tersanitasi tanpa token/secret ke cookie sesi.

   ![Identitas Tervalidasi mahasiswa1](uploads/praktikum-09/image-03.png)

4. **Akses `/viewer` oleh `mahasiswa1` (Pengujian Positif — HTTP 200):**

   ```json
   {"message":"Role viewer diterima.","result":"PASS","user":"mahasiswa1"}
   ```

   ![Endpoint Viewer PASS untuk mahasiswa1](uploads/praktikum-09/image-04.png)

5. **Akses `/admin` oleh `mahasiswa1` (Pengujian Negatif RBAC — HTTP 403):**  
   Meskipun `mahasiswa1` telah terautentikasi, otorisasi menolak akses ke endpoint admin.

   ```json
   {"error":"forbidden","required_role":"admin"}
   ```

   ![Endpoint Admin Forbidden 403 untuk mahasiswa1](uploads/praktikum-09/image-05.png)

6. **Perbandingan `/logout` (Lokal) vs `/logout-sso` (IAM-14):**
   - Mengakses `/logout` menghapus sesi lokal Flask, namun ketika tautan **Login** diklik kembali, sesi SSO Keycloak yang masih aktif otomatis mengautentikasi ulang tanpa meminta kredensial.
   - Mengakses `/logout-sso` mengarahkan ke `end_session_endpoint` Keycloak; setelah konfirmasi logout SSO, sesi pada Identity Provider diakhiri dan pengguna diarahkan kembali ke aplikasi dalam kondisi belum login.

7. **Autentikasi ulang sebagai `adminlab` (role: `admin`, `viewer`) & Akses `/admin` (HTTP 200):**

   ![Identitas Tervalidasi adminlab](uploads/praktikum-09/image-06.png)

   ![Endpoint Admin PASS untuk adminlab](uploads/praktikum-09/image-07.png)

---

### D. Pengujian Negative Test Otomatis & Validasi State Callback

```bash
./scripts/negative-tests.sh > reports/negative-tests.txt
curl -sS -i 'http://localhost:5000/callback?state=tampered&code=invalid'
```

Output `reports/negative-tests.txt`:

```text
PASS: viewer tanpa sesi menghasilkan HTTP 302
PASS: admin tanpa sesi menghasilkan HTTP 302
PASS: redirect URI tidak terdaftar ditolak dengan HTTP 400.
PASS: permintaan tanpa PKCE ditolak dengan HTTP 302 (OAuth error=invalid_request: Missing code_challenge_method).
PASS: Direct Access Grant dinonaktifkan dan permintaan ditolak.
Jumlah kegagalan: 0
```

Pengujian callback dengan `state` tidak sah (`IAM-07`):

```http
HTTP/1.1 400 BAD REQUEST
Content-Type: application/json

{"error":"oidc_request_rejected"}
```

---

### E. Pemeriksaan Container Hardening & Persistensi Realm

```bash
docker compose exec -T app id
docker inspect devsecops-bab09-app-1 --format 'ReadOnly={{.HostConfig.ReadonlyRootfs}} CapDrop={{json .HostConfig.CapDrop}} Pids={{.HostConfig.PidsLimit}} Memory={{.HostConfig.Memory}}'
docker compose exec -T app sh -c 'touch /should-fail'
docker compose exec -T app sh -c 'touch /tmp/allowed && test -f /tmp/allowed && echo PASS_TMP'
docker compose exec -T db psql -U keycloak -d keycloak -c 'SELECT COUNT(*) AS realm_count FROM realm;'
docker compose restart keycloak
```

Output aktual:

```text
uid=10001(appuser) gid=10001(appgroup) groups=10001(appgroup)
ReadOnly=true CapDrop=["ALL"] Pids=100 Memory=268435456
touch: cannot touch '/should-fail': Read-only file system
PASS_TMP
 realm_count 
-------------
           2
(1 row)
```

Setelah `docker compose restart keycloak`, endpoint `http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration` kembali merespons normal dan data realm tetap persisten pada volume `devsecops-bab09_keycloak-db-data`.

---

### F. Pengumpulan Evidence & Verifikasi Kebersihan Secret

```bash
./scripts/collect-evidence.sh
sha256sum reports/* > reports-manifest-sha256.txt
```

Seluruh artefak evidence tersimpan pada `lab-9/reports/` dengan manifest checksum di `lab-9/reports-manifest-sha256.txt`. Pemeriksaan otomatis memastikan tidak ada password, cookie sesi, token utuh, maupun `FLASK_CLIENT_SECRET` yang tercatat pada berkas laporan.

---

## Tabel Verifikasi PASS/FAIL (IAM-01 s.d. IAM-14)

| ID | Kontrol atau Skenario | Evidence yang Diperoleh | Hasil |
|---|---|---|---|
| **IAM-01** | PostgreSQL tidak memiliki port host | `compose.yaml` & `reports/compose-ps.txt` hanya menampilkan `5432/tcp` pada `iam-net` | **PASS** |
| **IAM-02** | Keycloak dan app hanya pada loopback | Binding efektif `127.0.0.1:8080`, `127.0.0.1:9000`, dan `127.0.0.1:5000` | **PASS** |
| **IAM-03** | Realm dikelola sebagai kode | `validate-lab.sh` PASS dan realm `devsecops-lab` aktif pada discovery | **PASS** |
| **IAM-04** | Redirect URI eksak | `http://attacker.invalid/callback` ditolak dengan HTTP `400` | **PASS** |
| **IAM-05** | PKCE `S256` diwajibkan | Permintaan tanpa `code_challenge_method` ditolak (`302` dengan `error=invalid_request`) | **PASS** |
| **IAM-06** | Direct Access Grant dimatikan | Grant `password` ke token endpoint ditolak HTTP `400` (`unauthorized_client`) | **PASS** |
| **IAM-07** | `state` / `nonce` diverifikasi | Callback `/callback?state=tampered&code=invalid` ditolak HTTP `400` (`oidc_request_rejected`) | **PASS** |
| **IAM-08** | Viewer berhak membaca `/viewer` | Login `mahasiswa1` ke `/viewer` menghasilkan HTTP `200` (`PASS`) | **PASS** |
| **IAM-09** | Viewer tidak menjadi admin | Login `mahasiswa1` ke `/admin` ditolak HTTP `403` (`forbidden`) | **PASS** |
| **IAM-10** | Admin memperoleh akses minimum | Login `adminlab` ke `/viewer` dan `/admin` keduanya HTTP `200` (`PASS`) | **PASS** |
| **IAM-11** | Token/secret tidak menjadi evidence | Pengecekan seluruh file di `reports/` & screenshot menghasilkan **0** temuan secret/token | **PASS** |
| **IAM-12** | Aplikasi Flask diperkeras | `UID/GID 10001`, `ReadOnly=true`, `CapDrop=["ALL"]`, `Pids=100`, `Memory=256MB` | **PASS** |
| **IAM-13** | State database persisten | `realm_count = 2`; setelah `restart keycloak`, endpoint OIDC tetap tersedia | **PASS** |
| **IAM-14** | Logout lokal vs SSO dipahami tepat | `/logout` hanya menghapus sesi Flask; `/logout-sso` mengakhiri sesi SSO Keycloak | **PASS** |

---

## Analisis Keamanan & Temuan Teknis Selama Pengujian

### Analisis Keamanan
1. **PKCE tidak menggantikan validasi Redirect URI:** PKCE mengikat *authorization code* pada pembuat request (`code_verifier`), sedangkan validasi redirect URI membatasi tujuan pengiriman respons agar code tidak bocor ke domain penyerang.
2. **Validasi Token Lengkap:** Keputusan akses hanya boleh memakai klaim dari token yang signature, `iss`, `aud`, masa berlaku, `state`, dan `nonce`-nya telah tervalidasi.
3. **RBAC Wajib di Resource Server:** Keycloak menerbitkan role, tetapi endpoint Flask tetap menegakkan `@require_role(...)` pada setiap request sehingga kontrol akses tidak bergantung pada UI.
4. **Pemisahan Lapisan Logout:** Menghapus cookie sesi aplikasi (`/logout`) tidak otomatis mengakhiri sesi SSO pada Identity Provider (`/logout-sso`).
5. **Mode `start-dev` Khusus Lab:** Pada produksi wajib menggunakan `start`, TLS, secret manager, backup terenkripsi, dan kontrol akses jaringan yang ketat.

### Catatan Penyesuaian & Troubleshooting dari Implementasi Nyata
1. **Dependensi `requests` untuk Authlib:** Saat container Flask pertama kali dijalankan, `authlib.integrations.flask_client` memunculkan `ModuleNotFoundError: No module named 'requests'`. Penambahan `requests==2.32.3` di `app/requirements.txt` menyelesaikan masalah tersebut.
2. **Mapping Role pada ID Token / UserInfo di Keycloak 26.7.2:** Secara default, client scope bawaan `roles` hanya menyematkan `realm_access.roles` ke Access Token, belum ke ID Token/UserInfo yang dibaca oleh `oauth.keycloak.authorize_access_token()`. Penambahan `protocolMappers` (`oidc-usermodel-realm-role-mapper` dengan `id.token.claim=true` dan `userinfo.token.claim=true`) pada `devsecops-lab-realm.json` membuat klaim `roles` terbaca konsisten oleh aplikasi Flask.
3. **Publikasi Port pada Network `internal: true`:** Pada Docker Engine `29.4.0`, menaruh container hanya pada network `internal: true` mencegah port `127.0.0.1` dipublikasikan ke host. Memisahkan `iam-net` (`internal: true` untuk komunikasi internal `db`, `keycloak`, `app`) dan `edge-net` (bridge untuk publikasi port loopback `keycloak` dan `app`) menjaga isolasi database sekaligus memungkinkan akses browser dari host.
4. **Respons Keycloak 26 pada Request Tanpa PKCE:** Apabila `redirect_uri` valid namun `code_challenge_method` tidak dikirim, Keycloak mengembalikan `HTTP 302 Found` yang mengarahkan ke `redirect_uri?error=invalid_request&error_description=Missing+parameter%3A+code_challenge_method` (sesuai RFC 6749), yang kemudian ditolak aplikasi Flask.

---

## Cleanup

Menghentikan dan menghapus container serta network lab tanpa menghapus volume database persisten (`devsecops-bab09_keycloak-db-data`):

```bash
docker compose down --remove-orphans
```
