# Production Operations - Detail Rujukan

> Pendamping `08_PRODUCTION_OPERATIONS.md`. Modul 08 memuat aturan dan keputusan; file ini memuat detail per bagian yang terlalu panjang untuk sesi awal.
>
> Baca hanya bagian yang dibutuhkan. Nomor di judul menunjuk bagian modul 08 yang dilengkapi.
> Konvensi pack tetap berlaku: dokumen ini CRLF, konfigurasi yang dieksekusi LF.

---

## A. Deployment dan Runtime (§4)

### A.1 Contoh langkah pipeline per ekosistem (§4.1)

Perintah di bawah adalah bentuk umum, bukan hasil ukur project Anda. Ganti sesuai stack dan pastikan setiap perintah benar-benar ada sebelum diletakkan di pipeline.

```yaml
# Node / TypeScript
- npm ci
- npx tsc --noEmit
- npx eslint .
- npm test -- --ci
- npm run build
- docker build --tag app:$GITHUB_SHA .
- docker save app:$GITHUB_SHA | gzip > image.tar.gz
```

```yaml
# PHP / Laravel
- composer install --no-interaction --prefer-dist
- vendor/bin/pint --test
- php artisan test
- npm ci && npm run build
- docker build --tag app:$GITHUB_SHA .
```

```yaml
# PHP / CodeIgniter 3 di Windows atau Linux (tanpa composer)
- php -l application/**/*.php        # sintaks per file
- php index.php --test               # hanya bila project punya test runner sendiri
```

Aturan umum yang tetap berlaku di semua stack:

- Setiap langkah gagal menutup pipeline. Jangan menulis `|| true` kecuali memang disengaja dan dijelaskan.
- Artefak yang dihasilkan langkah build diunggah, bukan dibangun ulang saat deploy.
- Test yang memerlukan database memakai service container, bukan database produksi.

### A.2 Contoh ukuran pool per skenario (§6.4)

Ukuran pool bukan angka sakti, tapi ada batas atas yang bisa dihitung.

```text
batas koneksi database (misal MySQL max_connections) = 150
jumlah instance aplikasi                              = 3
koneksi tersisa untuk admin/backup/job                = 20

pool maksimum per instance <= (150 - 20) / 3 = 43
```

Pilih angka yang lebih kecil (misalnya 30) dan pantau `wait_count`. Pool yang besar tidak membuat database lebih cepat; ia hanya memindahkan antrean dari aplikasi ke database.

### A.3 Contoh probe Kubernetes (§4.3)

```yaml
startupProbe:
  httpGet: { path: /health/live, port: 3000 }
  periodSeconds: 5
  failureThreshold: 30
readinessProbe:
  httpGet: { path: /health/ready, port: 3000 }
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 2
livenessProbe:
  httpGet: { path: /health/live, port: 3000 }
  periodSeconds: 20
  timeoutSeconds: 2
  failureThreshold: 3
resources:
  requests: { cpu: 100m, memory: 128Mi }
  limits:   { memory: 256Mi }
```

Perhatikan: `livenessProbe` memakai endpoint yang sama dengan startup, dan tidak memeriksa database. Itu disengaja (lihat §4.3 modul 08).

---

## B. Jaringan, API, dan Keamanan Transport (§5)

### B.1 Contoh hierarki timeout (§5.1)

```text
query database       30s
transaksi aplikasi   25s
handler HTTP         20s
reverse proxy        25s   (sedikit di atas handler agar respons error aplikasi sampai)
client browser       30s
```

Angka di atas contoh. Yang penting bukan nilainya, melainkan urutannya: lapisan dalam gagal lebih dulu, sehingga error yang jelas muncul sebelum proxy memutus paksa.

### B.2 Contoh konfigurasi timeout database

```sql
-- PostgreSQL: per role atau per statement
ALTER ROLE app_user SET statement_timeout = '30s';
ALTER ROLE app_user SET lock_timeout = '5s';
ALTER ROLE app_user SET idle_in_transaction_session_timeout = '60s';

-- MySQL: dibaca dari konfigurasi aplikasi/pool, bukan dari server
-- (JDBC: socketTimeout, connectTimeout; PDO: PDO::ATTR_TIMEOUT)
```

### B.3 Contoh backoff dengan jitter (pseudocode)

```text
attempt = 0
while attempt < max_attempts:
    result = call()
    if result.ok or not is_transient(result): return result
    cap   = min(max_backoff, base * 2 ** attempt)
    sleep = random_uniform(0, cap)          # full jitter
    wait_until(now + sleep + retry_after)   # hormati Retry-After
    attempt += 1
raise LastError(result)
```

### B.4 Contoh pemeriksaan sertifikat dan header (§5.5, §5.7)

```bash
# Masa berlaku dan chain
openssl s_client -connect contoh.com:443 -servername contoh.com </dev/null 2>/dev/null \
  | openssl x509 -noout -dates -issuer -subject

# Header keamanan yang dikirim server
curl -sI https://contoh.com | grep -iE "strict-transport-security|content-security-policy|x-content-type-options|referrer-policy"
```

### B.5 Contoh CORS yang benar (§5.7)

```text
# Salah: origin " * " dengan credentials
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true

# Benar: allowlist eksplisit
Access-Control-Allow-Origin: https://app.contoh.com
Access-Control-Allow-Credentials: true
Vary: Origin
```

### B.6 Perbedaan Webhook dan WebSocket (§5.9)

Webhook adalah HTTP request satu arah dari server ke server, biasanya untuk notifikasi event. WebSocket adalah koneksi dua arah yang persisten. Keduanya sering tertukar dalam daftar kebutuhan. Webhook memerlukan verifikasi signature dan idempotency (§6.6, §8.4); WebSocket memerlukan heartbeat, reconnect, dan batas koneksi.

---

## C. Database dan Data (§6)

### C.1 Contoh pencarian kandidat raw SQL (§6.1)

```bash
# Laravel
grep -rnE "whereRaw|DB::raw|DB::select|->raw\(" app/ database/

# CodeIgniter 3
grep -rnE "->query\(\s*[\"']|escape\(\s*(FALSE|false)|order_by\(.*\\\$" application/

# Node / Sequelize / Knex
grep -rnE "sequelize\.query|knex\.raw|\.raw\(" src/
```

Setiap hasil harus dibaca manual: banyak hasil aman (tidak ada variabel), sebagian berbahaya (string dirakit dari input). Hitungan mentah bukan bukti.

### C.2 Contoh EXPLAIN dan penilaian index (§6.3)

```sql
EXPLAIN ANALYZE
SELECT id, total FROM orders
WHERE tenant_id = 42 AND status = 'paid'
ORDER BY created_at DESC
LIMIT 20;
```

Yang dibaca:

- `Seq Scan` pada tabel besar dengan filter selektif berarti kandidat index.
- Index yang cocok untuk query di atas: `(tenant_id, status, created_at)`.
- Urutan kolom matters: kolom kesetaraan dulu, kolom rentang di tengah, kolom sort terakhir.
- Bila planner tetap memilih `Seq Scan` untuk tabel kecil, itu bukan masalah.

### C.3 Contoh pemeriksaan koneksi bocor (§6.4)

```sql
-- PostgreSQL: sesi idle in transaction > 5 menit
SELECT pid, usename, application_name, state,
       now() - state_change AS idle_for, left(query, 80) AS query
FROM pg_stat_activity
WHERE state LIKE 'idle in transaction%'
ORDER BY idle_for DESC;

-- PostgreSQL: pembunuhan aman satu sesi
SELECT pg_terminate_backend(<pid>);

-- MySQL: proses yang tidur terlalu lama
SELECT id, user, db, command, time, state, left(info, 80)
FROM information_schema.processlist
WHERE command = 'Sleep' AND time > 300;
```

### C.4 Contoh deteksi N+1 lewat test (§6.2)

```php
// Laravel: hitung query per request
DB::enableQueryLog();
$this->get('/orders');
$count = count(DB::getQueryLog());
$this->assertLessThan(10, $count, "N+1 terdeteksi: $count query");
```

```js
// Node: hitung query lewat logger pool
let n = 0;
pool.on('query', () => n++);
await request(app).get('/orders');
assert(n < 10, `N+1 terdeteksi: ${n} query`);
```

Angka batas dipilih dari hasil ukur endpoint yang sudah diperbaiki, bukan ditebak.

---

## D. Konkurensi (§7)

### D.1 Contoh lost update dan perbaikannya (§7.1)

```sql
-- Salah: check-then-act
SELECT stok FROM produk WHERE id = 1;         -- 1
-- aplikasi: if stok > 0
UPDATE produk SET stok = 0 WHERE id = 1;       -- dua request lolos cek

-- Benar 1: operasi atomik dengan syarat
UPDATE produk SET stok = stok - 1 WHERE id = 1 AND stok > 0;

-- Benar 2: optimistic locking
UPDATE produk SET stok = stok - 1, versi = versi + 1
WHERE id = 1 AND versi = 7 AND stok > 0;

-- Benar 3: pessimistic locking di transaksi pendek
BEGIN;
SELECT stok FROM produk WHERE id = 1 FOR UPDATE;
UPDATE produk SET stok = stok - 1 WHERE id = 1;
COMMIT;
```

### D.2 Contoh race detector (§7.2)

```bash
go test -race ./...
```

Untuk Node worker threads, race condition tidak terdeteksi otomatis; perlindungan harus didesain (misalnya tidak membagi objek mutable antar worker, atau memakai `Atomics`/`SharedArrayBuffer` dengan aturan yang jelas).

---

## E. Kapasitas dan Stabilitas (§8)

### E.1 Perintah diagnosis memori dan disk (§8.1, §8.2)

```bash
# Memori proses (Windows: Task Manager atau Get-Process)
ps -o pid,rss,vsz,comm -p <pid>

# Pertumbuhan memori sepanjang waktu (catat berkala)
while true; do date; ps -o rss= -p <pid>; sleep 60; done

# Disk dan I/O
df -h
iostat -xz 1        # lihat %util dan await
```

### E.2 Contoh konfigurasi log rotasi (§8.2)

```text
# /etc/logrotate.d/app
/var/log/app/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
```

### E.3 Contoh idempotency key di database (§8.4)

```sql
CREATE TABLE idempotency_keys (
    key         VARCHAR(64) PRIMARY KEY,
    user_id     BIGINT NOT NULL,
    endpoint    VARCHAR(120) NOT NULL,
    request_hash CHAR(64) NOT NULL,
    status_code INT,
    response    JSON,
    created_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Alur: INSERT key (unique) -> proses -> UPDATE response.
-- Bila INSERT gagal karena duplikat, kembalikan response tersimpan.
-- Bila request_hash berbeda untuk key yang sama, tolak sebagai konflik.
```

---

## F. Observability (§9)

### F.1 Contoh log terstruktur (§9.1)

```json
{"ts":"2026-12-18T02:31:05+07:00","level":"error","request_id":"3f9a2c","route":"POST /api/orders","status":500,"duration_ms":412,"error":"deadlock detected","code":"40P01"}
```

Field yang wajib ada: waktu, level, request/correlation id, route, durasi, status, error code. Field yang dilarang: password, token, cookie, body mentah dengan PII.

### F.2 Contoh alert yang actionable (§9.1)

| Alert | Ambang | Tindakan pertama |
|---|---|---|
| Error rate tinggi | > 5% selama 5 menit | Cek deployment terakhir, rollback bila berkorelasi |
| Latensi p95 tinggi | > 2s selama 10 menit | Cek query lambat dan pool DB |
| Uptime turun | > 1 menit gagal | Cek proses dan reverse proxy |
| Disk hampir penuh | > 85% | Rotasi log, cek backup |
| Queue lag tinggi | > 5 menit | Cek worker, error, dan konsumen |

Setiap baris harus punya pemilik. Alert tanpa pemilik dihapus, bukan dibiarkan.

---

## G. Konfigurasi dan Rahasia (§10)

### G.1 Contoh validasi konfigurasi saat startup

```js
const required = ['DATABASE_URL', 'JWT_SECRET', 'APP_URL'];
const missing = required.filter(k => !process.env[k]);
if (missing.length) {
  console.error(`Konfigurasi hilang: ${missing.join(', ')}`);
  process.exit(1);
}
const port = Number(process.env.PORT ?? 3000);
if (!Number.isInteger(port) || port < 1 || port > 65535) {
  console.error(`PORT tidak valid: ${process.env.PORT}`);
  process.exit(1);
}
```

```php
// Laravel: config('...') dengan default wajib + gagal di boot
foreach (['DB_HOST', 'DB_DATABASE', 'APP_KEY'] as $k) {
    if (blank(env($k))) {
        throw new RuntimeException("Konfigurasi hilang: {$k}");
    }
}
```

```php
// CodeIgniter 3: database.php membaca environment, bukan nilai literal
'hostname' => getenv('DB_HOST') ?: '127.0.0.1',
'username' => getenv('DB_USER'),
'password' => getenv('DB_PASS'),
```

### G.2 Contoh secret scanning sebelum commit

```bash
gitleaks detect --no-banner --redact          # seluruh history
gitleaks protect --staged --redact            # hanya yang di-stage
git ls-files | grep -E "(^|/)\.env$"           # harus kosong
```

---

## H. Batas file ini

- Semua perintah di atas adalah bentuk umum. Tidak satu pun dijalankan pada project Anda saat ditulis, dan tidak ada angka performa yang diklaim.
- Contoh kode di sini ilustrasi aturan, bukan kode siap deploy. Uji di project Anda sebelum dipakai.
- Bila modul 08 dan file ini berbeda, modul 08 yang menang, karena ia memuat aturan yang mengikat.
