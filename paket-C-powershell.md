# Paket C — Naskah Demo + Evidence (Versi PowerShell 5.1)

*Soal 3, 8, 14, 18, 23 • disesuaikan untuk Windows PowerShell 5.1*

**Cara pakai.** Tiap soal: **A. Tunjukkan** (jalankan perintah), **B. Jelaskan**, **C. Jawab lanjutan**.  
Karena memakai **Windows PowerShell 5.1**:
- Operator `&&` belum didukung, jadi perintah dijalankan baris per baris.
- Variabel `.env` perlu dimuat ke `$env:` di sesi PowerShell.
- Pembuatan file konfigurasi (`redact.lua`, `fluent-bit.conf`) memakai `WriteAllText` tanpa BOM agar tidak gagal dibaca oleh container Linux.
- Skrip `.sh` dijalankan melalui Git Bash (`& "C:\Program Files\Git\bin\bash.exe"`).

| Soal | Lab / tab | Status | Satu kalimat inti |
|---|---|---|---|
| 3 | Bab 6 (Tab 2) | sudah | Output cuma tulis `Table fluentbit`; schema `logs` dari `search_path` role. |
| 8 | Bab 6 (Tab 2) | sudah | Canary bocor dulu → pasang filter Lua → canary baru tidak sampai. |
| 14 | Bab 7 (Tab 1) | sudah | Counter selalu naik; `rate()` = laju per detik; butuh ≥ 2 sampel. |
| 18 | Bab 7 (Tab 1) | sudah | Datasource & dashboard dari file; `allowUiUpdates` false = UI tak bisa simpan. |
| 23 | PMB (Tab 3) | sudah | Transaksi baru `VERIFIED`, yang insiden tetap `FAILED`; usul DLQ/retry terkontrol. |

> ⚠️ Bab 6 dan PMB **tidak bisa hidup bersamaan** (port `24224` dan `2020` sama). Kerjakan soal Bab 6 dulu, lalu `docker compose down` di Bab 6, baru `docker compose up -d` di PMB. Bab 7 boleh hidup terus.

---

## Persiapan Awal di Setiap Folder Lab (PowerShell 5.1)

Jalankan blok ini sekali setiap kali berpindah ke folder `lab-6` atau `pmb-devsecops-lab` agar variabel dari `.env` terbaca sebagai `$env:...`:

```powershell
Get-Content .env | Where-Object { $_ -and $_ -notmatch '^\s*#' } | ForEach-Object {
  $k, $v = $_ -split '=', 2
  [Environment]::SetEnvironmentVariable($k.Trim(), $v.Trim(), 'Process')
}
```

---

## Soal 3 — Konfigurasi output PostgreSQL

> 💡 **Demonstrasi:** Tunjukkan `fluent-bit/fluent-bit.conf` dan hasil `SHOW search_path` sebagai `fluentbit_user`. Jelaskan bagaimana Fluent Bit tahu record harus ditulis ke schema `logs`.  
> **Pertanyaan lanjutan:** Muncul galat `relation fluentbit does not exist`. Apa saja yang Anda periksa?

#### A. Tunjukkan

```powershell
Get-Content fluent-bit/fluent-bit.conf
docker compose exec -T postgres-db psql --username "$env:FLUENTBIT_DB_USER" --dbname "$env:POSTGRES_DB" --command 'SHOW search_path;'
```

> 📘 **Sumber perintah:** Isi file: cheatsheet Bab 6, **Kotak Script 5 — fluent-bit/fluent-bit.conf**. Asal `search_path`: **Kotak Script 4 — init/01-init-logging.sh** (baris `ALTER ROLE ... SET search_path TO logs, public`).

#### B. Jelaskan

![c3a.png](uploads/paket-C/c3a.png)

<sub>Terminal kamu (24 Nov): cat fluent-bit.conf, bagian [OUTPUT] pgsql</sub>

- **[1]** Output `pgsql`: kirim log ke PostgreSQL.
- **[2]** `Host postgres-db`: nama service, karena Fluent Bit dan PostgreSQL ada di network Compose yang sama.
- **[3]** Login sebagai `${FLUENTBIT_DB_USER}` = `fluentbit_user` (dari `.env`).
- **[4]** `Table fluentbit`, tanpa menyebut schema `logs`.

![c3b.png](uploads/paket-C/c3b.png)

<sub>Terminal kamu (24 Nov): SHOW search_path sebagai fluentbit_user</sub>

- **[5]** `search_path` untuk `fluentbit_user` = `logs, public`. Jadi waktu Fluent Bit menulis ke tabel bernama `fluentbit`, PostgreSQL mencarinya **di schema `logs` dulu**.

> 🔑 **Kata kunci:** `Table fluentbit` (tanpa schema) → login `fluentbit_user` → `search_path logs, public` (dari init script) → masuk `logs.fluentbit`

> 🗣️ **Contoh penjelasan:** Konfigurasi output cuma menyebut tabel `fluentbit`. Fluent Bit tahu harus menulis ke schema `logs` karena role `fluentbit_user` diberi `search_path logs, public` oleh init script. Jadi saat login sebagai `fluentbit_user`, nama `fluentbit` otomatis dicari di schema `logs` dulu.

> 💡 Analogi: `search_path` = **urutan laci** yang dibuka saat mencari berkas bernama `fluentbit`. Laci pertama: `logs`.

#### C. Pertanyaan lanjutan: `relation fluentbit does not exist`?

- `SHOW search_path` sebagai `fluentbit_user`: harus `logs, public`.
- `\dt logs.*`: tabelnya ada atau tidak.
- Nama database dan user di `fluent-bit.conf` dan `.env` cocok atau tidak.
- Hak schema: `\dn+ logs` (`fluentbit_user` harus punya `USAGE`).
- Init script hanya jalan saat **volume database masih kosong**. Volume lama bisa jadi penyebab. Reset volume hanya kalau datanya boleh hilang.

---

## Soal 8 — Redaction dengan nilai canary

> 💡 **Demonstrasi:** Tambahkan token sintetis (canary) ke salah satu generator, pasang filter redaction, lalu buktikan dengan query `ILIKE` bahwa nilai itu tidak sampai ke PostgreSQL.  
> **Pertanyaan lanjutan:** Selain PostgreSQL, ke mana lagi canary itu bisa bocor?

**Canary** = nilai palsu yang mirip token rahasia. Kalau nilai itu muncul di database, berarti redaction gagal. Analogi: uang bertanda untuk menangkap pencuri.

#### Langkah 1: bukti bocor SEBELUM ada filter

*(Pada PowerShell 5.1, tanda kutip ganda di dalam argumen JSON di-escape dengan `\"` agar tidak hilang saat diteruskan ke `docker.exe`.)*

```powershell
docker run --rm --log-driver fluentd --log-opt fluentd-address=127.0.0.1:24224 --log-opt tag=docker.canary-generator alpine:3.20 echo '{\"service\":\"auth\",\"token\":\"CANARY-BEFORE-111\"}'
Start-Sleep -Seconds 5
docker compose exec -T postgres-db psql --username "$env:POSTGRES_USER" --dbname "$env:POSTGRES_DB" --command "SELECT count(*) FROM logs.fluentbit WHERE data::text ILIKE '%CANARY-BEFORE%';"
```

![c8a.png](uploads/paket-C/c8a.png)

<sub>Terminal kamu (24 Nov): canary BEFORE</sub>

- **[1]** Hasilnya **1**: token sampai ke PostgreSQL (bocor).

#### Langkah 2: pasang filter redaction (Lua)

```powershell
$lua = @'
function redact(tag, timestamp, record)
    local log = record["log"]
    if log == nil then
        return 0, timestamp, record
    end
    local clean, n = string.gsub(log, "CANARY%-[%w%-]+", "[REDACTED]")
    if n == 0 then
        return 0, timestamp, record
    end
    record["log"] = clean
    return 2, timestamp, record
end
'@ -replace "`r`n", "`n"
[System.IO.File]::WriteAllText("$PWD\fluent-bit\redact.lua", "$lua`n", (New-Object System.Text.UTF8Encoding $false))

$filter = @'

[FILTER]
    Name    lua
    Match   *
    script  /fluent-bit/etc/redact.lua
    call    redact
'@ -replace "`r`n", "`n"
[System.IO.File]::AppendAllText("$PWD\fluent-bit\fluent-bit.conf", "$filter`n", (New-Object System.Text.UTF8Encoding $false))

(Get-Content compose.yaml) -replace '(\./fluent-bit/fluent-bit\.conf:/fluent-bit/etc/fluent-bit\.conf:ro)', "`$1`n      - ./fluent-bit/redact.lua:/fluent-bit/etc/redact.lua:ro" | Set-Content compose.yaml -Encoding Ascii
Select-String -Path compose.yaml -Pattern "redact\.lua"
docker compose config --quiet
if ($LASTEXITCODE -eq 0) { docker compose up -d --force-recreate fluent-bit }
docker compose logs --tail 20 fluent-bit
```

![c8b.png](uploads/paket-C/c8b.png)

<sub>Terminal kamu (24 Nov): [FILTER] lua di akhir fluent-bit.conf</sub>

![c8c.png](uploads/paket-C/c8c.png)

<sub>Terminal kamu (24 Nov): volume redact.lua di compose.yaml (1 baris)</sub>

![c8d.png](uploads/paket-C/c8d.png)

<sub>Terminal kamu (24 Nov): Fluent Bit dibuat ulang, tidak ada error lua</sub>

- **[2]** Filter Lua mengganti pola `CANARY-...` menjadi `[REDACTED]` **sebelum** data diteruskan ke output. File Lua dipasang lewat volume, lalu Fluent Bit dibuat ulang tanpa error, koneksi `pgsql` OK.

> ⚠️ Jalankan blok penggantian `compose.yaml` **sekali saja**. `Select-String` harus menampilkan satu baris volume baru. Log Fluent Bit tidak boleh berisi error lua.

#### Langkah 3: bukti TIDAK bocor sesudah filter

```powershell
docker run --rm --log-driver fluentd --log-opt fluentd-address=127.0.0.1:24224 --log-opt tag=docker.canary-generator alpine:3.20 echo '{\"service\":\"auth\",\"token\":\"CANARY-AFTER-222\"}'
Start-Sleep -Seconds 5
docker compose exec -T postgres-db psql --username "$env:POSTGRES_USER" --dbname "$env:POSTGRES_DB" --command "SELECT count(*) FROM logs.fluentbit WHERE data::text ILIKE '%CANARY-AFTER%';"
docker compose exec -T postgres-db psql --username "$env:POSTGRES_USER" --dbname "$env:POSTGRES_DB" --command "SELECT time, data->>'log' FROM logs.fluentbit WHERE tag='docker.canary-generator' ORDER BY time;"
```

![c8e.png](uploads/paket-C/c8e.png)

<sub>Terminal kamu (24 Nov): canary AFTER</sub>

- **[3]** `CANARY-AFTER` hasilnya **0**, dan baris terbaru berisi `[REDACTED]`. Nilai sebelum dan sesudah sengaja dibedakan supaya tidak tertukar dengan data lama.

> 🔑 **Kata kunci:** canary BEFORE → `ILIKE` = 1 (bocor) → pasang filter Lua → canary AFTER → `ILIKE` = 0 + `[REDACTED]`

#### Kembalikan setelah selesai (opsional)

```powershell
(Get-Content compose.yaml) | Where-Object { $_ -notmatch 'redact\.lua' } | Set-Content compose.yaml -Encoding Ascii
$conf = Get-Content fluent-bit/fluent-bit.conf -Raw
$cleanConf = ($conf -split '(?m)^\[FILTER\]')[0].TrimEnd() + "`n"
[System.IO.File]::WriteAllText("$PWD\fluent-bit\fluent-bit.conf", ($cleanConf -replace "`r`n", "`n"), (New-Object System.Text.UTF8Encoding $false))
Remove-Item fluent-bit/redact.lua
docker compose up -d --force-recreate fluent-bit
(Select-String -Path compose.yaml, fluent-bit/fluent-bit.conf -Pattern "redact").Count
```

![c8f.png](uploads/paket-C/c8f.png)

<sub>Terminal kamu (24 Nov): lab dikembalikan, redact = 0</sub>

- **[4]** Lab dikembalikan seperti semula: tidak ada lagi `redact` di kedua file (`Count` = 0).

#### C. Pertanyaan lanjutan: ke mana lagi canary bisa bocor?

- **Cache log Docker** (`docker logs`): belum melewati filter Fluent Bit.
- **Output stdout** Fluent Bit / log internal container.
- **Sumbernya**: kode, `compose.yaml`, `.env`, riwayat terminal.
- **Turunan data**: ekspor, laporan, screenshot, backup database, hasil query Grafana.
- Jadi redaction terbaik **sedekat mungkin dengan sumber** (seperti fungsi redact di aplikasi PMB), lalu dicek lagi di collector.

---

## Soal 14 — Counter dan rate()

> 💡 **Demonstrasi:** Di Prometheus Graph, jalankan `node_cpu_seconds_total{mode="idle"}` mentah, lalu `rate(node_cpu_seconds_total{mode="idle"}[5m])`. Jelaskan perbedaan kedua grafik.  
> **Pertanyaan lanjutan:** Sesaat setelah stack dinyalakan, query `rate(...[5m])` kosong. Mengapa?

#### A. Tunjukkan (Prometheus → Query → tab Graph)

```promql
node_cpu_seconds_total{mode="idle"}
rate(node_cpu_seconds_total{mode="idle"}[5m])
```

> 📘 **Sumber perintah:** cheatsheet Bab 7, **Kotak Perintah D — Query PromQL Dasar**. Rumus rule-nya di **Kotak Script 5 — recording-rules.yml**.

#### B. Yang terlihat dan cara menjelaskannya

![c14a.png](uploads/paket-C/c14a.png)

<sub>Prometheus kamu (24 Nov): node_cpu_seconds_total{mode="idle"}, tab Graph, 1 jam</sub>

![c14b.png](uploads/paket-C/c14b.png)

<sub>Prometheus kamu (24 Nov): rate(...[5m]), tab Graph, 1 jam</sub>

| Grafik | Bentuk | Arti |
|---|---|---|
| `[1] node_cpu_seconds_total` | garis **selalu naik** (tangga/miring) | **counter**: total detik CPU idle sejak laptop menyala. Seperti **odometer** mobil |
| `[2] rate(...[5m])` | garis **datar** di sekitar 0,9–1 | **laju** kenaikan per detik, rata-rata 5 menit. Seperti **speedometer** |

- **[1]** Grafik pertama **selalu naik**: total detik CPU idle per core. Itu **counter**, angka mentahnya tidak langsung berguna. Tiap garis mewakili masing-masing core.
- **[2]** Grafik kedua **datar** di sekitar **0,98–0,99**: laju per detik. Artinya tiap core sekitar 99% menganggur. Sumbu Y-nya sempit, jadi garisnya terlihat bergelombang, padahal perubahannya sangat kecil.

> 🔑 **Kata kunci:** counter selalu naik (odometer) → `rate()` = laju per detik (speedometer) → `0..1` per core = porsi idle

> 🗣️ **Contoh penjelasan:** Grafik pertama selalu naik karena counter, yaitu total detik CPU idle sejak komputer menyala. Grafik kedua adalah laju kenaikannya per detik selama 5 menit, nilainya 0 sampai 1 per core. Itulah porsi waktu CPU yang idle, dan dari situ kita bisa menghitung utilisasi CPU.

#### C. Pertanyaan lanjutan: `rate(...[5m])` kosong setelah stack menyala?

"`rate()` butuh **minimal dua sampel** di dalam jendela. Scrape-nya tiap 15 detik, jadi sampel kedua baru ada setelah sekitar 15 detik. Selama jendela 5 menit belum terisi, nilainya juga belum stabil."

---

## Soal 18 — Provisioning dan akses Grafana

> 💡 **Demonstrasi:** Tunjukkan `grafana/provisioning/datasources/datasources.yml` dan `provider.yml`, lalu coba edit sebuah panel lewat UI. Jelaskan hasilnya dan pengaturan akses Grafana.  
> **Pertanyaan lanjutan:** Panel menampilkan `No data` padahal query yang sama jalan di Prometheus. Apa urutan diagnosis Anda?

#### A. Tunjukkan

```powershell
Get-Content grafana/provisioning/datasources/datasources.yml
Get-Content grafana/provisioning/dashboards/provider.yml
```

> 📘 **Sumber perintah:** cheatsheet Bab 7, **Kotak Script 8** (`datasources.yml`) dan **Kotak Script 9** (`provider.yml`). Akses Grafana: **Kotak Script 3 — compose.yaml** (environment `GF_...`).

#### B. Jelaskan

![c18a.png](uploads/paket-C/c18a.png)

<sub>Isi file dari cheatsheet: datasources.yml (bagian Prometheus)</sub>

- **[1]** Datasource **Prometheus Bab 7** dibuat otomatis dari file, dengan **uid tetap `prometheus-bab7`**. Panel dashboard merujuk ke uid ini.
- **[2]** URL `http://prometheus:9090`: Grafana memanggil Prometheus lewat nama service di network internal.
- **[3]** `editable: false`: datasource tidak bisa diubah lewat UI.

![c18b.png](uploads/paket-C/c18b.png)

<sub>Isi file dari cheatsheet: provider.yml</sub>

- **[4]** Dashboard dibaca dari **file** dan masuk folder **DevSecOps Lab**.
- **[5]** `allowUiUpdates: false`: perubahan lewat UI **tidak bisa disimpan**. Perubahan harus lewat file JSON yang ditinjau di version control.

![c18c.png](uploads/paket-C/c18c.png)

<sub>Grafana kamu (Sabtu): dashboard ter-provision di folder DevSecOps Lab</sub>

- **[6]** Hasilnya: dashboard **Bab 7 — Resource Monitoring** sudah ada di folder DevSecOps Lab tanpa dibuat manual.

![c18d.png](uploads/paket-C/c18d.png)

<sub>Grafana kamu (24 Nov): judul panel diubah lewat UI</sub>

- **[7]** Coba ubah judul panel lewat UI (*Edit panel → Title*).

![c18e.png](uploads/paket-C/c18e.png)

<sub>Grafana kamu (24 Nov): hasil klik Save</sub>

- **[8]** Waktu Save, Grafana menolak: *"This dashboard cannot be saved from the Grafana UI because it has been provisioned from another source"*. Perubahan harus lewat file JSON-nya. Lalu klik **Discard**.

**Pengaturan akses Grafana**: login admin dari `.env` (`GRAFANA_ADMIN_USER`/`PASSWORD`), akses anonim dimatikan (`GF_AUTH_ANONYMOUS_ENABLED: "false"`), port hanya `127.0.0.1:3000`.

> 🔑 **Kata kunci:** datasource & dashboard dari file (provisioning) → uid `prometheus-bab7` → `allowUiUpdates false` = UI tidak bisa simpan → ubah lewat file

#### C. Pertanyaan lanjutan: `No data` padahal query jalan di Prometheus?

1. Cek **rentang waktu** dashboard (kanan atas).
2. Jalankan query yang sama di **Grafana Explore** dengan datasource yang sama.
3. Cek **datasource**: uid panel harus `prometheus-bab7`; tes koneksinya di Connections.
4. Kalau panel pakai recording rule: cek **Status > Rules** di Prometheus.
5. Cek label/selector, lalu `docker compose logs grafana`.

---

## Soal 23 — Tahap C — Recovery dan transaksi yang gagal

> 💡 **Demonstrasi:** Kembalikan mode ke `none` dan kirim transaksi baru. Tunjukkan bahwa transaksi baru menjadi `VERIFIED`, sementara transaksi insiden tetap `FAILED`. Jelaskan mengapa, lalu usulkan strategi retry terkontrol atau dead-letter queue.  
> **Pertanyaan lanjutan:** Apa risikonya jika transaksi `FAILED` diproses ulang otomatis tanpa idempotensi?

#### A. Tunjukkan

*(Pastikan sudah menjalankan blok Persiapan Awal untuk memuat `.env` di folder `pmb-devsecops-lab`.)*

```powershell
& "C:\Program Files\Git\bin\bash.exe" ./scripts/set-incident.sh none
& "C:\Program Files\Git\bin\bash.exe" ./scripts/demo-normal.sh
docker compose exec -T app-db psql -U "$env:APP_DB_ADMIN_USER" -d "$env:APP_DB_NAME" -c 'SELECT public_id, status, attempt, failure_code, request_id FROM registrations ORDER BY submitted_at DESC;'
```

> 📘 **Sumber perintah:** PMB `README.md`: bagian **Skenario 2** dan **Menelusuri request ID** (query `app-db`).

#### B. Jelaskan

![c23a.png](uploads/paket-C/c23a.png)

<sub>Terminal kamu (Jumat): transaksi insiden FAILED lalu mode none</sub>

- **[1]** Transaksi insiden: `FAILED`, `VERIFY-TIMEOUT`.
- **[2]** Mode dikembalikan ke `none`.

![c23b.png](uploads/paket-C/c23b.png)

<sub>Terminal kamu (Jumat): transaksi baru VERIFIED</sub>

- **[3]** Transaksi **baru**: `VERIFIED`. Sistem sudah pulih.

![c23c.png](uploads/paket-C/c23c.png)

<sub>Terminal kamu (24 Nov): demo-incident → none → demo-normal → query app-db</sub>

- **[5]** Transaksi **terbaru** setelah mode `none`: `VERIFIED`.
- **[6]** Transaksi insiden tepat di bawahnya **tetap `FAILED`**, `attempt 3`, `VERIFY-TIMEOUT`. Tidak berubah sendiri walaupun sistem sudah pulih.
- **[4]** Kenapa yang `FAILED` tetap `FAILED`? Worker hanya memproses pendaftaran **baru**. `FAILED` adalah status akhir, **sengaja** tidak diproses ulang otomatis supaya tidak ada pemrosesan ulang tanpa kendali.

**Usulan:**
- **Retry terkontrol**: batas jumlah percobaan, jeda yang makin panjang (*backoff*), dan **kunci idempotensi**.
- **Dead-letter queue (DLQ)**: transaksi gagal dipindah ke antrean khusus, ditinjau manusia, lalu dikirim ulang dengan sengaja setelah penyebabnya diperbaiki. Analogi: **kotak surat retur** di kantor pos.

> 🔑 **Kata kunci:** `none` → transaksi baru `VERIFIED` → insiden tetap `FAILED` (status akhir, sengaja) → usul retry terkontrol / DLQ

#### C. Pertanyaan lanjutan: risiko proses ulang otomatis tanpa idempotensi?

"Transaksi yang sama bisa diproses **dua kali**: verifikasi ganda, efek samping ganda (misalnya email atau tagihan terkirim dua kali), status tidak konsisten. Retry massal juga bisa membebani dependency yang sedang bermasalah (**retry storm**)."

> 💡 **Idempotensi** = diproses berkali-kali hasilnya tetap sama. Analogi: tombol lift ditekan 5 kali, lift tetap datang sekali.

---

## Ringkasan 1 halaman — baca sebelum masuk

| Soal | Kata kunci (ucapkan berurutan) |
|---|---|
| 3 | `Table fluentbit` tanpa schema → login `fluentbit_user` → `search_path logs, public` (init script) → `logs.fluentbit` |
| 3 lanjutan | `SHOW search_path` → `\dt logs.*` → nama DB/user → `\dn+ logs` → init hanya saat volume kosong |
| 8 | BEFORE: `ILIKE` 1 (bocor) → filter Lua → AFTER: `ILIKE` 0 + `[REDACTED]` |
| 8 lanjutan | `docker logs` cache, stdout, sumber (`.env`/kode), ekspor/backup/screenshot → redaksi dekat sumber |
| 14 | counter selalu naik (odometer) → `rate()` laju per detik (speedometer) → `0..1` per core |
| 14 lanjutan | `rate` butuh ≥ 2 sampel; scrape 15 s; jendela 5m belum terisi |
| 18 | provisioning dari file → uid `prometheus-bab7` → `allowUiUpdates false` → UI tak bisa simpan |
| 18 lanjutan | rentang waktu → Explore → datasource uid → Rules → label → logs grafana |
| 23 | `none` → baru `VERIFIED` → insiden tetap `FAILED` (sengaja) → DLQ / retry terkontrol |
| 23 lanjutan | tanpa idempotensi: diproses dua kali, efek ganda, retry storm |
