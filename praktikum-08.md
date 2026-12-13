# Praktikum 08: Hardening Container, Secret Management, Trivy Security Gate, dan Private Registry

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

## Ringkasan & Tujuan Praktikum

Praktikum 08 menerapkan pendekatan **DevSecOps Supply Chain & Runtime Security** pada aplikasi container Flask (`pens-web:1.0`):
1. **Multi-stage Build & Runtime Hardening:** Membangun image minimal non-root (`UID/GID 10001`), menghapus paket build (`pip`, `setuptools`, `wheel`) pada stage runtime, mengaktifkan `read_only: true`, `tmpfs /tmp` (`noexec,nosuid`), `cap_drop: [ALL]`, `no-new-privileges:true`, `seccomp`, serta pembatasan PID, CPU, dan memori.
2. **Secret Management Aman:** Menyuntikkan secret aplikasi melalui Docker Compose `secrets` (`/run/secrets/app_secret`) alih-alih environment variable (`ENV`/`.env`), lalu memverifikasi ketiadaan secret di riwayat layer (`docker history`) maupun filesystem image.
3. **Security Gate & SBOM dengan Trivy (`0.74.0`):** Memindai image offline (`.tar`), Dockerfile misconfiguration, deteksi secret, menghasilkan SBOM format CycloneDX (`.cdx.json`), serta menegakkan *security gate* (`PASS` / `BLOCKED` pada kerentanan `HIGH`/`CRITICAL` yang memiliki perbaikan).
4. **Private Registry TLS + Autentikasi:** Menjalankan `registry:3.1.1` lokal dengan sertifikat TLS RSA 3072-bit self-signed, autentikasi `htpasswd` bcrypt (`-B`), serta verifikasi *digest*, katalog, dan tag setelah *push* & *pull* ulang.

---

## Arsitektur & Alur Kerja

```mermaid
flowchart LR
    B["Multi-stage Build<br/>(pens-web:1.0, UID 10001)"] --> V["Verify Secret Absence<br/>(history & filesystem)"]
    V --> T["Trivy 0.74.0 Gate<br/>(Vuln, Config, Secret, SBOM)"]
    T -->|"gate-status = PASS"| R["Private Registry 3.1.1<br/>(TLS + htpasswd bcrypt)"]
    S["Docker Secret<br/>(/run/secrets/app_secret)"] --> A["Hardened App Runtime<br/>(read_only, cap_drop ALL)"]
    R -->|"Pull by digest"| A
```

| Komponen | Image / Versi | Alamat Host | Fungsi Keamanan |
|---|---|---|---|
| `app` (`pens-web:1.0`) | `python:3.11-slim` (multi-stage) | `127.0.0.1:8088 -> 8080` | Layanan Flask + Gunicorn non-root, read-only rootfs, membaca secret dari `/run/secrets/app_secret` |
| `registry` | `registry:3.1.1` | `127.0.0.1:5000 -> 5000` | Private OCI registry dengan TLS self-signed & autentikasi `htpasswd` bcrypt, delete dinonaktifkan |
| `trivy` | `aquasec/trivy:0.74.0` | Profile `tools` (CLI) | Pemindaian kerentanan, misconfiguration Dockerfile, secret, dan generator SBOM CycloneDX |

---

## PRAKTIKUM

### 1. Struktur Direktori (`lab-8/`)

```text
lab-8/
├── .dockerignore
├── .env.example
├── .gitignore
├── compose.yaml
├── app/
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
├── registry/
│   ├── auth/
│   │   └── htpasswd              # Dihasilkan oleh generate-registry-assets.sh
│   └── certs/
│       ├── domain.crt
│       └── domain.key
├── reports/
│   ├── .gitkeep
│   ├── gate-status.txt
│   ├── pens-web-1.0.cdx.json
│   ├── registry-catalog.json
│   ├── registry-digests.json
│   ├── registry-tags.json
│   ├── scanned-image-id.txt
│   ├── SHA256SUMS
│   ├── trivy-config.txt
│   ├── trivy-gate.txt
│   ├── trivy-image.json
│   ├── trivy-secret.txt
│   └── trivy-version.txt
├── scripts/
│   ├── generate-registry-assets.sh
│   ├── push-registry.sh
│   ├── scan-image.sh
│   ├── verify-hardening.sh
│   └── verify-secret-absence.sh
└── secrets/
    ├── app_secret.txt            # Secret lokal (tidak di-commit)
    └── app_secret.txt.example
```

---

### 2. Konfigurasi Dasar & Secret Placeholder

#### File `.env.example`

```dotenv
APP_IMAGE=pens-web:1.0
REGISTRY_HOST=localhost:5000
REGISTRY_USER=labpublisher
REGISTRY_PASSWORD=registrypass123
```

#### File `.gitignore`

```gitignore
.env
secrets/*.txt
!secrets/*.txt.example
registry/auth/*
registry/certs/*
reports/*
!reports/.gitkeep
*.tar
*.log
```

#### File `.dockerignore`

```dockerignore
.git
.env
.env.*
secrets/
registry/
reports/
scripts/
compose*.yaml
*.md
**/*.py[cod]
**/*.log
**/*.tar
```

---

### 3. Aplikasi Flask & Multi-Stage Hardened Dockerfile

#### File `app/app.py`

Aplikasi membaca secret langsung dari `/run/secrets/app_secret` dan memastikan panjang minimal 32 byte sebelum menyatakan `/health` sehat (`200 OK`).

```python
import os
from pathlib import Path

from flask import Flask, jsonify


app = Flask(__name__)
SECRET_PATH = Path("/run/secrets/app_secret")
MIN_SECRET_BYTES = 32


def secret_ready() -> bool:
    """Secret siap bila dapat dibaca UID aplikasi dan cukup panjang."""
    try:
        return len(SECRET_PATH.read_bytes().strip()) >= MIN_SECRET_BYTES
    except OSError:
        return False


@app.get("/")
def index():
    return jsonify(
        service="pens-web",
        status="running",
        uid=os.getuid(),
        gid=os.getgid(),
        secret_ready=secret_ready(),
    )


@app.get("/health")
def health():
    if not secret_ready():
        return jsonify(status="degraded", reason="secret_unavailable"), 503
    return jsonify(status="ok"), 200
```

#### File `app/Dockerfile`

Stage `builder` menginstal dependensi ke `/opt/venv` lalu menghapus `pip`, `setuptools`, dan `wheel`. Stage `runtime` membersihkan package manager Python, membuat user non-root `appuser` (`10001:10001`), dan menjalankan Gunicorn dengan `--worker-tmp-dir=/tmp` agar kompatibel dengan `read_only: true`.

```dockerfile
# syntax=docker/dockerfile:1

FROM python:3.11-slim AS builder

ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /build

COPY app/requirements.txt ./requirements.txt

RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir --upgrade pip setuptools wheel \
    && /opt/venv/bin/pip install --no-cache-dir --requirement requirements.txt \
    && /opt/venv/bin/pip uninstall -y pip setuptools wheel


FROM python:3.11-slim AS runtime

ARG APP_UID=10001
ARG APP_GID=10001

ENV PATH="/opt/venv/bin:${PATH}" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

RUN apt-get update \
    && apt-get install -y --no-install-recommends zlib1g \
    && rm -rf /var/lib/apt/lists/* \
    && (pip uninstall -y pip setuptools wheel || true) \
    && rm -rf /usr/local/lib/python3.11/site-packages/pip* \
              /usr/local/lib/python3.11/site-packages/setuptools* \
              /usr/local/lib/python3.11/site-packages/wheel* \
              /usr/local/bin/pip* \
              /usr/local/lib/python3.11/ensurepip

RUN groupadd --gid "${APP_GID}" appgroup \
    && useradd \
        --uid "${APP_UID}" \
        --gid "${APP_GID}" \
        --no-create-home \
        --shell /usr/sbin/nologin \
        appuser

WORKDIR /app

COPY --from=builder /opt/venv /opt/venv
COPY --chown=10001:10001 app/app.py ./app.py

USER 10001:10001

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"]

CMD ["gunicorn", "--bind=0.0.0.0:8080", "--workers=2", "--threads=2", "--worker-tmp-dir=/tmp", "--access-logfile=-", "--error-logfile=-", "app:app"]
```

---

### 4. Orkestrasi Docker Compose (`compose.yaml`)

```yaml
services:
  app:
    build:
      context: .
      dockerfile: app/Dockerfile
    image: ${APP_IMAGE}
    user: "10001:10001"
    init: true
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m,mode=1777
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 100
    cpus: 0.50
    mem_limit: 256m
    memswap_limit: 256m
    secrets:
      - app_secret
    ports:
      - "127.0.0.1:8088:8080"
    networks:
      - app-net
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 5s
    restart: unless-stopped

  registry:
    image: registry:3.1.1
    environment:
      REGISTRY_HTTP_ADDR: 0.0.0.0:5000
      REGISTRY_HTTP_TLS_CERTIFICATE: /certs/domain.crt
      REGISTRY_HTTP_TLS_KEY: /certs/domain.key
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: DevSecOps Registry
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
      REGISTRY_STORAGE_DELETE_ENABLED: "false"
      OTEL_TRACES_EXPORTER: none
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=32m
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    ports:
      - "127.0.0.1:5000:5000"
    volumes:
      - registry-data:/var/lib/registry
      - ./registry/certs/domain.crt:/certs/domain.crt:ro
      - ./registry/certs/domain.key:/certs/domain.key:ro
      - ./registry/auth/htpasswd:/auth/htpasswd:ro
    networks:
      - registry-net
    restart: unless-stopped

  trivy:
    image: aquasec/trivy:0.74.0
    profiles:
      - tools
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=512m
    volumes:
      - .:/workspace:ro
      - trivy-cache:/root/.cache
    security_opt:
      - no-new-privileges:true

secrets:
  app_secret:
    file: ./secrets/app_secret.txt

volumes:
  registry-data:
  trivy-cache:

networks:
  app-net: {}
  registry-net: {}
```

---

### 5. Skrip Otomasi & Security Gate (`scripts/`)

#### `scripts/generate-registry-assets.sh`
Membuat sertifikat TLS RSA 3072-bit (`domain.crt`, `domain.key`) untuk `CN=localhost` serta file `htpasswd` bcrypt (`$2y$`).

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
export MSYS_NO_PATHCONV=1

cd "$(dirname "$0")/.."

if [[ ! -f .env ]]; then
    echo "[FAIL] File .env tidak ditemukan." >&2
    exit 1
fi

set -a
source .env
set +a

: "${REGISTRY_USER:?REGISTRY_USER belum diatur}"
: "${REGISTRY_PASSWORD:?REGISTRY_PASSWORD belum diatur}"

command -v openssl >/dev/null || {
    echo "[FAIL] OpenSSL tidak tersedia." >&2
    exit 1
}

mkdir -p registry/certs registry/auth
umask 077

if [[ -e registry/certs/domain.key || -e registry/auth/htpasswd ]]; then
    echo "[FAIL] Aset registry sudah ada; rotasi harus dilakukan secara sadar." >&2
    exit 1
fi

openssl req \
    -newkey rsa:3072 \
    -nodes \
    -sha256 \
    -x509 \
    -days 365 \
    -keyout registry/certs/domain.key \
    -out registry/certs/domain.crt \
    -subj "/CN=localhost/O=DevSecOps Lab" \
    -addext "subjectAltName=DNS:localhost,IP:127.0.0.1" \
    -addext "extendedKeyUsage=serverAuth"

printf '%s\n' "$REGISTRY_PASSWORD" \
    | docker run --rm -i \
        --entrypoint htpasswd \
        httpd:2.4-alpine \
        -Bni "$REGISTRY_USER" \
    > registry/auth/htpasswd

grep -qF "${REGISTRY_USER}:\$2y\$" registry/auth/htpasswd || {
    echo "[FAIL] htpasswd tidak berisi hash bcrypt untuk $REGISTRY_USER." >&2
    exit 1
}

chmod 700 registry registry/certs registry/auth
chmod 644 registry/certs/domain.crt
chmod 444 registry/certs/domain.key registry/auth/htpasswd

echo "[PASS] Sertifikat dan htpasswd berhasil dibuat."
```

#### `scripts/scan-image.sh`
Mengekspor image ke arsip `.tar`, menyimpan ID image yang dipindai (`scanned-image-id.txt`), menjalankan Trivy (`vuln`, `secret`, `misconfig`, `cyclonedx` SBOM), menegakkan security gate `HIGH,CRITICAL`, dan membuat `reports/SHA256SUMS`.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
export MSYS_NO_PATHCONV=1

cd "$(dirname "$0")/.."

if [[ ! -f .env ]]; then
    echo "[FAIL] File .env tidak ditemukan." >&2
    exit 1
fi

set -a
source .env
set +a

: "${APP_IMAGE:?APP_IMAGE belum diatur}"

mkdir -p reports
archive_name="pens-web-1.0.tar"

docker image inspect "$APP_IMAGE" --format '{{.Id}}' > reports/scanned-image-id.txt
docker image save --output "reports/$archive_name" "$APP_IMAGE"

run_trivy() {
    docker compose --profile tools run --rm --no-deps trivy "$@"
}

run_trivy --version > reports/trivy-version.txt

run_trivy image \
    --input "/workspace/reports/$archive_name" \
    --scanners vuln,secret \
    --image-config-scanners misconfig,secret \
    --format json \
    > reports/trivy-image.json

run_trivy image \
    --input "/workspace/reports/$archive_name" \
    --format cyclonedx \
    > reports/pens-web-1.0.cdx.json

run_trivy config \
    --severity MEDIUM,HIGH,CRITICAL \
    /workspace/app \
    > reports/trivy-config.txt

run_trivy fs \
    --scanners secret \
    /workspace/app \
    > reports/trivy-secret.txt

set +e
run_trivy image \
    --input "/workspace/reports/$archive_name" \
    --scanners vuln \
    --severity HIGH,CRITICAL \
    --ignore-unfixed \
    --exit-code 1 \
    > reports/trivy-gate.txt
gate_status=$?
set -e

if [[ "$gate_status" -eq 0 ]]; then
    printf 'PASS\n' > reports/gate-status.txt
    echo "[PASS] Security gate lulus."
else
    printf 'BLOCKED\n' > reports/gate-status.txt
    echo "[BLOCKED] Temuan HIGH/CRITICAL yang dapat diperbaiki terdeteksi." >&2
    exit 1
fi

sha256sum \
    reports/scanned-image-id.txt \
    reports/trivy-version.txt \
    reports/trivy-image.json \
    reports/pens-web-1.0.cdx.json \
    reports/trivy-config.txt \
    reports/trivy-secret.txt \
    reports/trivy-gate.txt \
    > reports/SHA256SUMS
```

#### `scripts/verify-secret-absence.sh` & `scripts/push-registry.sh`
- `verify-secret-absence.sh`: Memeriksa `docker history --no-trunc pens-web:1.0` dan `grep -rF` di dalam filesystem container (`/app /opt /etc /tmp`) untuk membuktikan secret tidak tertanam di dalam image.
- `push-registry.sh`: Memastikan `reports/gate-status.txt == PASS` dan `docker image inspect` cocok dengan `reports/scanned-image-id.txt` sebelum `docker login`, `docker push`, `docker pull`, serta mengambil bukti katalog, tag, dan digest registry.

---

## Eksekusi & Hasil Pengujian Aktual

### A. Verifikasi Hardening Runtime (`verify-hardening.sh`)

```bash
cd lab-8
docker compose up -d
./scripts/verify-hardening.sh
```

Output aktual (13/13 kontrol terverifikasi):

```text
[PASS] Proses aplikasi berjalan sebagai UID 10001.
[PASS] Penulisan ke filesystem root ditolak karena rootfs read-only.
[PASS] tmpfs /tmp dapat digunakan aplikasi.
[PASS] Seluruh Linux capability efektif telah dihapus.
[PASS] NoNewPrivs aktif.
[PASS] Profil seccomp aktif (mode filter).
[PASS] Secret dapat dibaca UID aplikasi.
[PASS] Secret tidak diekspos sebagai APP_SECRET.
[PASS] Docker socket tidak tersedia di container aplikasi.
[PASS] Limit memory, swap, CPU, PID, dan read-only rootfs aktif.
[PASS] Health endpoint aplikasi merespons sukses.
[PASS] Registry menolak akses anonim dengan HTTP 401.
[PASS] Klien tanpa CA lab menolak sertifikat registry.
[PASS] Total kontrol terverifikasi: 13
```

### B. Verifikasi Endpoint Aplikasi & Secret Readiness

1. **Endpoint Utama (`http://localhost:8088/`):**  
   Menampilkan `uid: 10001`, `gid: 10001`, `secret_ready: true`, dan `status: "running"`.

   ![Response Endpoint Utama pens-web](uploads/praktikum-08/image-01.png)

2. **Endpoint Health (`http://localhost:8088/health`):**  
   Menampilkan HTTP 200 `{"status":"ok"}`.

   ![Response Health Endpoint](uploads/praktikum-08/image-02.png)

### C. Verifikasi Ketiadaan Secret dalam Image (`verify-secret-absence.sh`)

```bash
./scripts/verify-secret-absence.sh
```

Output aktual:

```text
[TEST 1] Mengecek riwayat layer image pens-web:1.0...
[PASS] Secret tidak ada pada layer history.
[TEST 2] Mengecek filesystem image pens-web:1.0...
[PASS] Secret tidak ada pada filesystem image.
[PASS] Semua pengujian ketiadaan secret berhasil lulus.
```

### D. Hasil Trivy Security Gate & SBOM (`reports/`)

- **Versi Trivy (`reports/trivy-version.txt`):** `Version: 0.74.0`, Vulnerability DB v2.
- **Security Gate (`reports/gate-status.txt`):** `PASS`
- **Dockerfile Misconfiguration (`reports/trivy-config.txt`):** `0` temuan pada `Dockerfile`.
- **Vulnerability Gate (`reports/trivy-gate.txt`):** `0` kerentanan `HIGH/CRITICAL` pada `debian 13.7` maupun 10 paket Python di `/opt/venv` (`Flask 3.1.3`, `Gunicorn 26.2.0`, `Werkzeug 3.1.9`, `Jinja2 3.1.6`, dll.).
- **SBOM & Checksum:** Dihasilkan pada `reports/pens-web-1.0.cdx.json` dan diverifikasi melalui `reports/SHA256SUMS`:

```text
63ec3a5c4b7db82b2b2d667b97832f5024fde5de718ddc01901d5d4c43e41b13 *reports/scanned-image-id.txt
25b0a4ad6e7303aa790d459f1691331888e0d3994c5892500a7faac1017e44e5 *reports/trivy-version.txt
ce5ca4364cc7020fa8dbf1de2a7715122bc8f1e31ddd496a095af7f5ac0e3d9b *reports/trivy-image.json
f5ca80840265975e8f98c61e0e3e90c9ee15f61292d146a1fe05dc6399f6a0f1 *reports/pens-web-1.0.cdx.json
83e03cfacd27b9bb33c5c99781a1336df26323ee5257550e05b1df5c7021ea38 *reports/trivy-config.txt
63b4c88479e3b0c9a4588e83788018c8cb9feb658ee06dd7ab28a89dc03d6da7 *reports/trivy-secret.txt
dd88f3a440ff21b39597720a7105b1c26b3050e579d64e7966e0275da622f1fd *reports/trivy-gate.txt
```

### E. Verifikasi Private Registry TLS + Auth (`reports/registry-*.json`)

- `reports/registry-catalog.json`:
  ```json
  {"repositories":["pens-web"]}
  ```
- `reports/registry-tags.json`:
  ```json
  {"name":"pens-web","tags":["1.0"]}
  ```
- `reports/registry-digests.json`:
  ```json
  ["pens-web@sha256:940de38200942e85cdcc5ecf3b954a34000c391267e357b9daeacf6b01b193bb","localhost:5000/pens-web@sha256:940de38200942e85cdcc5ecf3b954a34000c391267e357b9daeacf6b01b193bb"]
  ```

---

## Tabel Verifikasi PASS/FAIL

| Kontrol | Deskripsi Pengujian | Evidence / Metode | Hasil |
|---|---|---|---|
| **Non-root User** | Proses berjalan sebagai `UID/GID 10001` | `verify-hardening.sh` & endpoint `/` | **PASS** |
| **Read-only Rootfs & tmpfs** | Root filesystem tidak dapat ditulis; `/tmp` tersedia | `read_only: true` + `tmpfs /tmp` | **PASS** |
| **Capabilities & Seccomp** | `CapEff=0000000000000000`, `NoNewPrivs=1`, `Seccomp=2` | `/proc/1/status` | **PASS** |
| **Resource Limits** | Limit memory `256m`, swap `256m`, CPU `0.50`, PID `100` | `docker inspect` | **PASS** |
| **Docker Secret** | Secret tersedia di `/run/secrets/app_secret`, tidak di `env`/image | `verify-hardening.sh` & `verify-secret-absence.sh` | **PASS** |
| **Trivy Security Gate** | `0` vuln `HIGH/CRITICAL`, `0` misconfig Dockerfile, SBOM valid | `reports/gate-status.txt` & `SHA256SUMS` | **PASS** |
| **Private Registry TLS & Auth** | Akses anonim ditolak `401`; klien tanpa CA ditolak (`exit 60`); digest cocok | `push-registry.sh` & `reports/registry-*.json` | **PASS** |

---

## Analisis Keamanan

1. **Mengapa `pip`/`setuptools`/`wheel` dihapus pada image runtime?** Mengurangi *attack surface* dan menghilangkan utilitas yang dapat dimanfaatkan penyerang untuk mengunduh atau mengeksekusi paket Python tambahan bila terjadi kompromi aplikasi.
2. **Mengapa secret tidak ditaruh di `ENV` atau `ARG`?** Nilai `ARG` terekam permanen di `docker history`, sedangkan `ENV` mudah bocor melalui `docker inspect`, crash dump, atau endpoint debug. Mounting file read-only ke `/run/secrets/app_secret` membatasi paparan hanya ke proses dengan UID yang berhak.
3. **Mengapa push registry memverifikasi `scanned-image-id.txt`?** Mencegah *TOCTOU (Time-of-Check to Time-of-Use)* di mana image lokal dibangun ulang setelah proses scan namun dipush seolah-olah telah lulus security gate.
4. **Keterbatasan Lab:** Registry lokal menggunakan sertifikat self-signed untuk `localhost` (`127.0.0.1`). Pada lingkungan produksi diperlukan CA terpercaya (mis. internal PKI / Let's Encrypt), scanning berkelanjutan pada registry, serta rotasi secret otomatis.

---

## Cleanup

Menghentikan dan menghapus container serta network tanpa menghapus volume registry & cache Trivy:

```bash
docker compose down --remove-orphans
```
