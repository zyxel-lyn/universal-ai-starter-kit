---
name: production-operations
version: "1.0.0"
language: "id-ID"
purpose: "Operasional produksi: deployment, jaringan, data, konkurensi, kapasitas, observability, dan kesiapan rilis untuk sistem yang dipakai pengguna nyata."
---

# 08 - Production Operations

Modul ini melengkapi `03_ENGINEERING_STANDARDS.md`. Pembagiannya tegas:

- `03` mengatur **kode dan arsitektur**: struktur, quality, security design, data integrity, integration contract.
- `08` mengatur **operasi sistem di produksi**: bagaimana aplikasi dideploy, dijalankan, diamati, dipulihkan, dan dibuktikan siap.

Jangan menyalin isi `03` ke sini. Jika sebuah topik sudah punya aturan di `03`, modul ini hanya menambah prosedur operasionalnya dan merujuk balik.

Modul ini **tidak** menambah tool. Ia menetapkan keputusan yang harus diambil, aturan yang harus dipegang, dan bukti yang harus ada sebelum sebuah sistem boleh disebut produksi.

Detail per stack (contoh pipeline, ukuran pool, probe Kubernetes, EXPLAIN, deteksi N+1, alert, validasi konfigurasi) ada di `references/PRODUCTION_OPERATIONS_DETAIL.md`. File itu pendamping, bukan pengganti: aturan yang mengikat tetap di modul ini.

## 1. Mandat dan Ruang Lingkup

Gunakan modul ini ketika project akan dipakai orang nyata, dengan data nyata, uang nyata, atau tersedia terus-menerus. Untuk prototipe dan tugas belajar, pakai aturan `03` saja dan nyatakan bahwa kesiapan produksi belum diaudit.

Aturan dasar:

- **Jangan menyatakan sistem "production ready" tanpa bukti runtime.** Build hijau bukan bukti. Halaman terbuka bukan bukti.
- Beban kerja produksi bukan fitur tambahan, melainkan kondisi yang mengubah desain: data besar, permintaan bersamaan, kegagalan jaringan, disk penuh, proses mati di tengah transaksi.
- Setiap keputusan produksi dicatat di `DECISIONS.md` dengan alasan dan konsekuensinya.
- Setiap langkah operasional yang berulang dicatat di `RUNBOOK.md` (artefak project, bukan file repository).
- Jangan menambahkan infrastruktur kompleks sebelum ada kebutuhan yang terbukti. `03` bagian 2.1 tetap berlaku: solusi minimum yang memadai.

## 2. Aturan Produksi yang Selalu Berlaku

Sepuluh aturan ini berlaku di setiap project produksi apa pun stack-nya.

1. **Setiap panggilan jaringan punya timeout.** Tanpa timeout, satu dependency yang menggantung akan menghabiskan worker, pool, atau memori sampai seluruh aplikasi berhenti.
2. **Setiap retry punya idempotency dan backoff.** Retry tanpa batas memperbesar kerusakan; retry tanpa idempotency membuat data ganda.
3. **Setiap proses punya batas sumber daya.** Memori, ukuran upload, panjang pesan, kedalaman rekursi, jumlah koneksi. Tanpa batas, satu input jahat bisa mematikan proses.
4. **Setiap error yang tidak ditangani harus terlihat.** Minimal: error tercatat di log terstruktur dan dilaporkan ke error tracker. Diam bukan kegagalan yang aman.
5. **Setiap keputusan yang menyentuh data nyata butuh persetujuan dan rollback.** Lihat `03` bagian 6.6.
6. **Rahasia tidak pernah masuk source, log, image, atau bundle frontend.** Bila pernah bocor, rotasi wajib; menghapus dari git history saja tidak cukup.
7. **Konfigurasi divalidasi saat startup.** Aplikasi yang berjalan dengan konfigurasi salah lebih berbahaya daripada aplikasi yang gagal start.
8. **Semua klaim operasional berbasis pengukuran.** Angka performa, kapasitas, atau ketahanan yang tidak diukur tidak boleh ditulis.
9. **Satu perubahan besar, satu deployment, satu verifikasi.** Jangan menggabungkan beberapa perubahan berisiko tanpa cara memisahkan penyebab saat gagal.
10. **Selalu ada rencana pulih sebelum tindakan berisiko.** Backup yang belum pernah di-restore belum bisa dianggap backup (lihat `03` bagian 9.2).

## 3. Tier dan Peta Topik

### 3.1 Definisi Tier

| Tier | Arti | Kapan |
|---|---|---|
| `MUST` | Wajib untuk sistem produksi apa pun. Ketiadaannya adalah defect. | Sebelum rilis ke pengguna nyata |
| `SHOULD` | Wajib ketika beban, data, atau risiko sudah membenarkannya. Keputusan menunda harus dicatat. | Skala atau risiko meningkat |
| `NOTED` | Hanya relevan bila komponennya memang ada di stack. Bukan kewajiban membuat komponen itu. | Bila dipakai |

`NOTED` bukan pengecualian diam-diam. Jika Anda memakai Kubernetes, gRPC, atau WebSocket, aturannya berlaku penuh. Jika tidak memakainya, jangan membangunnya hanya demi checklist.

### 3.2 Peta Topik

Tabel ini adalah indeks tunggal. Detail prosedur ada di bagian 4 sampai 10.

| Topik | Tier | Detail |
|---|---|---|
| CI/CD | MUST | §4.1 |
| Docker | MUST | §4.2 |
| Kubernetes | NOTED | §4.3 |
| Reverse proxy | MUST | §4.4 |
| Load balancing | SHOULD | §4.4 |
| API gateway | NOTED | §4.5 |
| Health check | MUST | §4.6 |
| Timeout | MUST | §5.1 |
| Exponential backoff | MUST | §5.2 |
| Throttling | MUST | §5.3 |
| DDoS mitigation | SHOULD | §5.4 |
| SSL/TLS | MUST | §5.5 |
| JWT | MUST | §5.6 |
| CORS/CSP | MUST | §5.7 |
| gRPC | NOTED | §5.8 |
| WebSocket | NOTED | §5.9 |
| JSON | MUST | §5.10 |
| Payload | MUST | §5.10 |
| SQL injection | MUST | §6.1 |
| Query builder | MUST | §6.1 |
| N+1 query | SHOULD | §6.2 |
| Missing database index | SHOULD | §6.3 |
| Index fragmentation | SHOULD | §6.3 |
| Connection pool exhaustion | MUST | §6.4 |
| Leaked database connections | MUST | §6.4 |
| Database deadlock storm | SHOULD | §6.5 |
| Distributed transaction | NOTED | §6.6 |
| Database seeder | SHOULD | §6.7 |
| Deadlock dan race condition | MUST | §7.1 |
| Concurrent map writes | NOTED | §7.2 |
| Unchecked type assertions | SHOULD | §7.3 |
| Memory leak | SHOULD | §8.1 |
| OOM | SHOULD | §8.1 |
| Disk I/O bottleneck | SHOULD | §8.2 |
| Disk write latency spikes | SHOULD | §8.2 |
| TCP port exhaustion | SHOULD | §8.3 |
| Idempotency | MUST | §8.4 |
| Log aggregation dan monitoring | MUST | §9.1 |
| Caching | SHOULD | §9.2 |
| Message queue | NOTED | §9.3 |
| Queue dan job queue | NOTED | §9.3 |
| Hardcoded credentials dan environment | MUST | §10 |
| Variabel konfigurasi | MUST | §10 |

Topik yang disebut pengguna tetapi hanya punya satu aturan pendek tetap tercantum di atas supaya tidak ada yang terlewat. Topik yang tidak relevan untuk stack tertentu tetap harus **dinyatakan** tidak relevan, bukan diabaikan dalam diam.

## 4. Deployment dan Runtime

### 4.1 CI/CD

Pipeline adalah satu-satunya jalan membangun artefak produksi. Build manual dari laptop bisa dipertahankan untuk prototipe, bukan untuk produksi.

Urutan minimum:

1. **Validasi statis**: lint, typecheck, format check.
2. **Test cepat**: unit test, lalu integration test bila ada.
3. **Build artefak**: hasil build disimpan sebagai artefak immutable (image container atau arsip rilis) dengan digest/hash.
4. **Deploy ke staging**: konfigurasi sama dengan produksi, data sintetis.
5. **Smoke test di staging**: alur kritis end-to-end.
6. **Deploy ke produksi dengan approval manusia**: bukan otomatis untuk sistem yang menyimpan data nyata.
7. **Smoke test produksi**: alur kritis, read-only bila mungkin.
8. **Verifikasi dan catat**: versi yang dirilis, waktu, pelakunya.

Aturan:

- **Deploy artefak, jangan `git pull` di server produksi.** Server produksi tidak seharusnya memerlukan compiler atau package manager.
- **Rollback = deploy artefak sebelumnya**, bukan revert commit lalu build ulang. Konsekuensinya: artefak lama harus disimpan dan masih bisa dijalankan.
- **Rahasia disimpan di secret store CI**, bukan di file pipeline yang ter-commit.
- **Migration dijalankan sebagai langkah sadar** dengan backup dan rencana rollback, bukan efek samping startup aplikasi secara buta.
- **Pipeline yang merah tidak boleh di-merge.** Bila pipeline diabaikan, pipeline itu tidak memberi jaminan apa pun.

Bukti: log run pipeline, digest artefak, log deployment, hasil smoke test.

### 4.2 Docker

Gunakan container sebagai cara menghasilkan artefak yang dapat diulang, bukan sebagai tujuan.

Aturan minimum:

- **Multi-stage build**: tool build tidak ikut ke image akhir.
- **Base image di-pin** ke versi/tag spesifik (idealnya digest), bukan `latest`.
- **Jalankan sebagai user non-root.** Direktori kerja dimiliki user itu.
- **`.dockerignore` wajib.** `.env`, `node_modules`, `.git`, dan data lokal tidak boleh masuk konteks build.
- **Tidak ada rahasia di layer image.** `COPY .env` lalu `rm` di layer berikutnya tetap membocorkan isi file, karena layer lama tetap tersimpan.
- **Entrypoint exec form** (`ENTRYPOINT ["..."]`) agar sinyal `SIGTERM` sampai ke proses dan graceful shutdown bekerja.
- **Healthcheck** dan **resource limit** bila dijalankan di orchestrator.
- **Tag image dengan versi/commit**, bukan hanya `latest`.
- **Scan image** untuk vulnerability dependency.

Konfigurasi produksi dilewatkan saat runtime (environment/secret), bukan dibakar ke image.

### 4.3 Kubernetes

Tier `NOTED`. Jangan memasang Kubernetes untuk satu aplikasi di satu server; Docker Compose atau systemd lebih tepat, dan itu adalah rekomendasi jujur yang sejalan dengan `03` bagian 2.1.

Bila memang dipakai, aturan yang sering dilupakan:

- **`requests` dan `limits` untuk CPU dan memori pada setiap container.** Tanpa limit memori, satu pod dapat menyebabkan OOM kill di node dan menjatuhkan pod lain.
- **Tiga probe berbeda**: `startupProbe` (proses lambat start), `readinessProbe` (siap menerima trafik, diperiksa dependency), `livenessProbe` (proses hidup, jangan memeriksa dependency lain).
- **Probe yang memanggil database berat adalah sumber insiden.** Liveness yang gagal karena DB lambat akan me-restart aplikasi yang sebenarnya sehat.
- **`strategy: RollingUpdate`** dengan `maxUnavailable` yang jelas, dan `PodDisruptionBudget` bila ada lebih dari satu replika.
- **Secrets lewat Secret/External Secrets**, bukan environment di manifest yang ter-commit.
- **`terminationGracePeriodSeconds` lebih besar dari waktu shutdown aplikasi.**
- **NetworkPolicy** bila ada multi-tenant atau namespace bersama.
- **ResourceQuota** agar satu namespace tidak menghabiskan cluster.

### 4.4 Reverse Proxy dan Load Balancing

Reverse proxy adalah batas publik aplikasi. Port aplikasi tidak diekspos langsung ke internet.

Reverse proxy bertanggung jawab atas:

- terminasi TLS dan redirect HTTP ke HTTPS,
- header keamanan dasar (lihat §5.7),
- kompresi respons,
- batas ukuran body (`client_max_body_size`),
- timeout yang eksplisit (`proxy_read_timeout`, `proxy_connect_timeout`),
- rate limit kasar di edge,
- cache aset statis dengan `Cache-Control` dan validator,
- menyembunyikan versi/service header yang tidak perlu.

Aturan:

- **Timeout proxy harus sejajar dengan timeout aplikasi.** Proxy menunggu lebih lama dari aplikasi berarti request menggantung; aplikasi menunggu lebih lama dari proxy berarti respons terpotong dan dianggap error padahal pekerjaan selesai.
- **Header `X-Forwarded-*` hanya dipercaya dari proxy milik sendiri.** Membaca `X-Forwarded-For` langsung dari klien memungkinkan spoofing IP, yang merusak rate limit dan audit log.
- **Load balancing** (bila lebih dari satu instance):
  - aplikasi harus **stateless**; session disimpan di DB/Redis, bukan di memori proses,
  - health check menentukan instance mana yang menerima trafik,
  - **connection draining** saat deploy: instance berhenti menerima request baru, menyelesaikan yang berjalan, lalu mati,
  - sticky session hanya bila ada alasan kuat, dan alasannya dicatat.

### 4.5 API Gateway

Tier `NOTED`. Gateway dibenarkan ketika ada banyak service, kebutuhan autentikasi terpusat, atau kuota per consumer. Untuk satu aplikasi monolit, reverse proxy ditambah middleware aplikasi sudah cukup.

Bila dipakai: routing eksplisit, validasi ukuran request, auth dan rate limit di satu tempat, timeout per upstream, observability (trace/request ID), dan kebijakan fallback yang jelas saat upstream mati.

### 4.6 Health Check

Bedakan dengan tegas:

| Endpoint | Pertanyaan | Boleh memeriksa dependency? | Dipakai oleh |
|---|---|---|---|
| `/health/live` | Proses masih berjalan? | Tidak | Orchestrator (liveness) |
| `/health/ready` | Siap menerima trafik? | Ya, ringan (koneksi DB, migration selesai) | Load balancer (readiness) |
| `/health/deep` | Detail kondisi dependency | Ya, lengkap | Manusia dan monitoring, dilindungi auth |

Aturan:

- Respons cepat (target di bawah satu detik), tanpa query berat dan tanpa otorisasi untuk liveness/readiness.
- Jangan melakukan operasi tulis di health check.
- Health check yang selalu `200` adalah hiasan, bukan pemeriksaan.
- Health check yang memeriksa semua dependency sekaligus akan merestart aplikasi karena masalah pihak ketiga.

## 5. Jaringan, API, dan Keamanan Transport

### 5.1 Timeout

Setiap panggilan jaringan harus punya tiga hal: **connect timeout**, **read/write timeout**, dan **total deadline**.

- Terapkan pada HTTP client, database statement, lock, transaksi, cache, queue, dan upload.
- **Susun hierarki yang konsisten**, dari dalam ke luar: query database < handler aplikasi < reverse proxy < client. Bila tidak konsisten, request bisa diteruskan sebagai gagal padahal masih diproses.
- **Database**: `statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout`. Transaksi yang menggantung menahan lock dan koneksi.
- **Idle timeout** untuk koneksi keep-alive agar koneksi mati tidak menumpuk.
- Nilai timeout adalah keputusan yang dicatat, bukan angka default framework yang tidak diketahui.

Bukti: daftar timeout per dependency, dan satu test yang menunjukkan request lambat gagal dengan pesan yang benar, bukan menggantung.

### 5.2 Retry dan Exponential Backoff

Retry hanya untuk kegagalan **transient**: timeout, koneksi putus, HTTP 429, 5xx, error deadlock. Jangan pernah me-retry 400, 401, 403, 404, 422.

Aturan:

- **Operasi harus idempoten** sebelum di-retry (lihat §8.4).
- **Backoff eksponensial dengan jitter**: `sleep = random(0, min(cap, base * 2^attempt))`. Tanpa jitter, semua client mencoba lagi bersamaan dan memperparah kegagalan.
- **Batasi jumlah percobaan dan total waktu**, bukan hanya jumlah percobaan.
- **Hormati `Retry-After`** bila server mengirimkannya.
- **Circuit breaker** menghentikan retry saat dependency jelas mati; retry yang gigih menambah beban saat sistem sedang pulih.
- Jangan menumpuk retry di beberapa lapis (client + gateway + service). Pilih satu lapis yang bertanggung jawab.
- Retry pada pipeline queue harus menggabungkan backoff dengan dead-letter queue.

### 5.3 Throttling

Rate limit adalah kontrol keamanan dan kapasitas, bukan kosmetik.

- Batasi per **principal** (IP untuk endpoint publik, user/API key untuk endpoint terautentikasi), bukan hanya per IP global.
- Endpoint yang wajib dibatasi: login, register, reset password, verifikasi OTP/email, kirim ulang email, pencarian, export, upload, endpoint mahal apa pun.
- Kembalikan `429` dengan `Retry-After` dan header kuota yang jelas.
- Login juga butuh perlambatan progresif dan lockout, dengan pesan yang tidak membocorkan apakah akun ada (user enumeration).
- Rate limit terdistribusi butuh penyimpanan bersama (Redis) dengan operasi atomik. Menghitung di memori proses hanya benar bila satu instance.
- Bedakan **throttling** (melindungi sistem) dari **quota produk** (batas paket langganan). Keduanya punya data dan pesan error berbeda.

### 5.4 DDoS Mitigation

Tier `SHOULD`, tapi `MUST` bila aplikasi terbuka di internet publik. Mitigasi yang benar bertingkat:

1. **Edge**: CDN/WAF, rate limit per IP, batas koneksi bersamaan, timeout header yang ketat (slowloris), cache konten statis.
2. **Reverse proxy**: batas ukuran request, batas request per detik, drop request yang jelas salah bentuk sebelum diproses.
3. **Aplikasi**: tolak secepat mungkin sebelum pekerjaan mahal. Jangan query database atau verifikasi password untuk request yang belum lolos batas.
4. **Antrian**: batas kedalaman queue dan backpressure, agar beban tidak berpindah menjadi OOM.
5. **Logging**: jangan mencatat setiap request yang ditolak ke disk dengan detail penuh; dibanjiri request, log itu sendiri yang akan memenuhi disk.

Jangan mengklaim tahan DDoS tanpa pengujian (misalnya `ab` atau `siege` dalam skala terkendali) dan tanpa konfigurasi yang bisa ditunjukkan.

### 5.5 SSL/TLS

- HTTPS wajib di semua halaman, termasuk cookie `Secure`.
- TLS 1.2 minimum, TLS 1.3 diutamakan; cipher modern; protokol lama dimatikan.
- **HSTS** dipakai setelah yakin tidak ada subdomain HTTP. `preload` hanya setelah semua subdomain siap.
- Sertifikat diperbarui otomatis (misalnya Let's Encrypt) **dan** masa berlakunya dipantau. Sertifikat kedaluwarsa adalah insiden paling sepele yang paling sering terjadi.
- Redirect HTTP ke HTTPS bersifat permanen dan konsisten.
- Jangan menonaktifkan verifikasi sertifikat pada HTTP client internal. `verify=False` adalah defect, bukan solusi.

Perintah cepat untuk memeriksa masa berlaku:

```bash
openssl s_client -connect contoh.com:443 -servername contoh.com </dev/null 2>/dev/null \
  | openssl x509 -noout -dates -subject
```

### 5.6 JWT

JWT adalah format token, bukan sistem sesi lengkap.

- **Pin algoritma saat verifikasi.** Tolak `none` dan tolak perpindahan algoritma (alg confusion, misalnya HS256 padahal server memakai RS256).
- **Validasi klaim**: `exp`, `nbf`, `iat`, `iss`, `aud`.
- **Access token singkat** (menit, bukan hari), **refresh token diputar** dan dapat dicabut.
- **Simpan token dengan aman**: cookie `HttpOnly`, `Secure`, `SameSite` untuk aplikasi web. `localStorage` membuat token dapat diambil XSS.
- **Jangan taruh data sensitif di payload.** Payload hanya base64, bukan enkripsi.
- **Rotasi kunci** dengan `kid` agar kunci bisa diganti tanpa mengeluarkan semua pengguna.
- **Logout instan** memerlukan denylist/server-side state. Jika tidak ada, nyatakan dengan jujur bahwa token tetap valid sampai kedaluwarsa.
- Log, error message, dan URL tidak boleh memuat token (jangan kirim token lewat query string).

### 5.7 CORS dan CSP

Topik ini ditafsirkan dari daftar pengguna sebagai kebijakan CORS/CSP dan header keamanan.

CORS:

- Origin eksplisit, bukan `*`, untuk endpoint yang memakai kredensial.
- `Access-Control-Allow-Credentials: true` tidak boleh digabung dengan origin `*`; browser akan menolaknya dan konfigurasi seperti itu menandakan kesalahpahaman.
- Jangan memantulkan header `Origin` apa adanya tanpa allowlist.
- Batasi method dan header yang diizinkan, dan cache preflight.

CSP dan header lain:

- `Content-Security-Policy` dengan `default-src 'self'`, tanpa `unsafe-inline`/`unsafe-eval` bila memungkinkan. Mulai dengan `Content-Security-Policy-Report-Only` untuk mengukur dampak.
- `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `frame-ancestors` (pengganti `X-Frame-Options`), `Permissions-Policy`.
- Cookie sesi: `HttpOnly`, `Secure`, `SameSite=Lax` atau `Strict`.

### 5.8 gRPC

Tier `NOTED`. Gunakan bila ada kebutuhan kontrak antar service yang nyata.

- **Deadline wajib diteruskan** dari caller ke callee; tanpa deadline, satu service lambat menahan yang lain.
- Batas ukuran pesan (default dibatasi, jangan dinaikkan tanpa alasan).
- Retry hanya untuk kode status yang idempoten dan aman.
- Backpressure pada streaming: konsumen lambat tidak boleh menumpuk memori.
- Autentikasi lewat metadata dan TLS mutual bila lintas jaringan.
- Reflection dimatikan di produksi.
- Untuk browser, gRPC butuh grpc-web dan proxy. Untuk client browser biasa, REST/JSON sering lebih sederhana dan itu rekomendasi yang jujur.

### 5.9 WebSocket

Tier `NOTED`.

- Autentikasi saat handshake; jangan membawa token di query string (masuk log proxy).
- Heartbeat ping/pong dan deteksi koneksi mati.
- Reconnect di klien dengan backoff.
- Batas ukuran pesan dan batas jumlah koneksi per user.
- Multi-instance: butuh pub/sub atau sticky routing karena koneksi terikat ke satu proses.
- Graceful shutdown: kirim pesan penutup, lalu tutup.
- Slow consumer harus diputus atau dibatasi, bukan menumpuk memori.
- Metrik: jumlah koneksi aktif dan memori per koneksi.

### 5.10 JSON dan Payload

JSON:

- Parse di batas sistem dengan **validasi schema**, bukan `as` atau cast buta.
- Input tidak valid menghasilkan `400` dengan pesan yang berguna, bukan `500`.
- Perhatikan angka besar: di JavaScript, `Number` kehilangan presisi di atas 2^53. Pakai string untuk ID atau nilai uang.
- Batasi ukuran dan kedalaman dokumen.
- Jangan pernah `eval` JSON.
- Kolom JSON di database tetap harus divalidasi; tidak ada tipenya yang otomatis benar.
- Respons API memakai serializer allowlist, bukan dump seluruh objek (bisa membocorkan field internal seperti hash password).

Payload:

- Batas ukuran body di proxy **dan** di aplikasi. Tolak sedini mungkin dengan `413`.
- Upload besar: streaming, batas tipe dan ukuran, simpan di storage terpisah.
- Respons besar: pagination wajib, jangan pernah mengembalikan seluruh tabel.
- Kompresi punya batas: respons yang sangat terkompresi bisa menjadi bom saat di-decompress klien.
- Content-Type diperiksa, tidak dipercaya.
- Jangan mencatat payload penuh yang memuat PII atau rahasia.

## 6. Database dan Data

### 6.1 SQL Injection dan Query Builder

- **Selalu parameterized query.** Tidak ada pengecualian untuk "input yang sudah divalidasi".
- Query builder tetap aman selama binding dipakai. Bahayanya ada di escape hatch: `whereRaw`, `DB::raw`, `$query->where("x = '$y'")`, string interpolation ke SQL.
- **Nama kolom, arah ORDER BY, dan nama tabel tidak bisa diparameterkan.** Gunakan allowlist nilai yang sah.
- `LIKE` dengan input pengguna: escape `%` dan `_`.
- **Privilege minimum**: user database aplikasi tidak boleh punya hak `DROP`, `SUPER`, atau akses lintas schema.
- Validasi input adalah lapisan tambahan, bukan pengganti binding.
- Audit harus mencakup pencarian pola raw SQL lalu pembacaan manual tiap hasilnya.

```bash
# Cari escape hatch yang perlu dibaca manual
grep -rnE "whereRaw|DB::raw|raw\(|->query\(" app/ src/ 2>/dev/null
```

Bukti: hasil pencarian yang sudah diklasifikasikan (aman/kandidat berbahaya) dan satu test yang mengirim tanda kutip pada input lalu tetap berjalan benar.

### 6.2 N+1 Query

Gejala: satu query untuk daftar, lalu satu query per baris. Ugal-ugalan pada halaman list dan API yang mengembalikan relasi.

- Deteksi: query log, hitung jumlah query per request dalam test, atau tool ORM.
- Perbaikan: eager loading/join, pengambilan batch dengan `IN`, atau dataloader.
- Bukti: jumlah query sebelum dan sesudah diukur pada endpoint yang sama, bukan diklaim.
- Batasi juga kolom yang diambil dan jumlah baris (pagination).

### 6.3 Missing Index dan Fragmentasi Index

**Missing index**:

- Sumber daftar: slow query log, `EXPLAIN`, `pg_stat_statements`, atau query log aplikasi. Jangan menebak.
- Index untuk foreign key, kolom `WHERE` yang selektif, kolom `JOIN`, dan kolom `ORDER BY` pada query panas.
- Composite index: urutan kolom mengikuti pola query (kolom kesetaraan dulu, lalu rentang, lalu sort).
- Index berlebihan memperlambat tulis dan menambah biaya penyimpanan, jadi setiap index punya alasan.

```sql
EXPLAIN ANALYZE SELECT ... ;   -- baca apakah memakai index atau sequential scan
```

**Fragmentasi/bloat**:

- PostgreSQL: bloat karena dead tuple; `VACUUM` rutin, `REINDEX` atau `pg_repack` untuk index yang menggelembung.
- MySQL: page split pada tabel yang sering di-update; `OPTIMIZE TABLE` di jadwal maintenance (menahan lock, perlu izin).
- Jangan jalankan maintenance di jam sibuk. Jadwalkan dan catat.
- Ukur dulu: ukuran index/tabel, statistik penggunaan, bukan asumsi.

### 6.4 Connection Pool Exhaustion dan Koneksi Bocor

Pool habis adalah salah satu penyebab outage paling umum, dan gejalanya menipu: aplikasi lambat lalu mati, padahal database sehat.

Penyebab umum:

- koneksi tidak dilepas pada jalur error,
- transaksi panjang atau transaksi yang menunggu input pengguna,
- panggilan HTTP ke layanan eksternal di dalam transaksi,
- batas pool terlalu kecil untuk konkurensi, atau terlalu besar sampai melebihi batas database,
- proses yang menjalankan query berat dan menahan koneksi,
- worker yang menggantung karena tidak ada timeout.

Aturan:

- Setiap acquire punya release di `finally`/`defer`/`using`.
- **Tidak ada panggilan jaringan eksternal di dalam transaksi.**
- Konfigurasi eksplisit: ukuran maksimum, acquire timeout, idle timeout, max lifetime.
- Ukuran pool dikalikan jumlah instance tidak boleh melebihi batas koneksi database.
- Query dan transaksi punya timeout (lihat §5.1), sehingga koneksi tidak tertahan selamanya.
- Pantau jumlah koneksi aktif, wait count, dan error timeout.

Pemeriksaan database:

```sql
-- PostgreSQL: cari transaksi menganggur
SELECT pid, state, wait_event_type, now() - state_change AS durasi, query
FROM pg_stat_activity
WHERE state = 'idle in transaction'
ORDER BY durasi DESC;

-- MySQL
SHOW PROCESSLIST;
```

### 6.5 Database Deadlock Storm

Deadlock sesekali normal; deadlock dalam gelombang terus-menerus adalah defect.

Penyebab:

- urutan lock tidak konsisten antar transaksi,
- transaksi panjang yang memegang banyak baris,
- query tanpa index sehingga memindai dan mengunci banyak baris (gap lock di MySQL),
- hot row yang diperbarui bersamaan (counter, stok, saldo).

Perbaikan:

- Urutan akses data yang konsisten di seluruh kode (misalnya selalu update id terkecil lebih dulu).
- Transaksi pendek, tanpa panggilan eksternal.
- Index yang tepat untuk pola update.
- Retry pada error deadlock (PostgreSQL `40P01`, MySQL `1213`) dengan backoff dan jitter.
- Kurangi konkurensi pada jalur hot, atau pecah baris panas.

Pantau: penghitung deadlock di database dan tingkat error aplikasi.

### 6.6 Distributed Transaction

Tier `NOTED`. Transaksi database tunggal bukan transaksi terdistribusi dan tidak perlu saga.

Bila satu operasi menyentuh beberapa sistem (database plus layanan eksternal, atau dua service):

- Hindari bila mungkin dengan menaruh data milik satu service di satu tempat.
- Gunakan **outbox pattern**: tulis perubahan data dan pesan ke tabel outbox dalam satu transaksi lokal, lalu worker mengirim pesan secara idempoten.
- Konsumen wajib **idempoten** (at-least-once adalah default).
- Bila langkah harus dikompensasi, gunakan saga dengan aksi kompensasi yang jelas dan status yang bisa dilihat.
- Jangan menggunakan two-phase commit di aplikasi web biasa.
- Konsistensi eventual adalah keputusan produk: nyatakan apa yang dilihat pengguna selama jendela tidak konsisten.

### 6.7 Database Seeder

- Pisahkan **seed referensi** (role, kategori, setting, data wajib) dari **data demo** (user palsu, transaksi contoh).
- Seed referensi boleh jalan di produksi: harus **idempoten** (upsert berdasarkan kunci natural), tidak menghapus data pengguna, dan dicatat apa yang berubah.
- Data demo hanya di development/staging. Jangan pernah menyuntikkan akun atau transaksi palsu ke produksi.
- Seed berbeda dari fixture test. Fixture boleh di-reset; seed produksi tidak boleh.
- Jalankan seed produksi sebagai langkah deployment yang disetujui, bukan otomatis saat startup tanpa catatan.

## 7. Konkurensi

### 7.1 Race Condition dan Deadlock

Race condition yang paling umum di aplikasi web bukan benang merah yang rumit, melainkan **check-then-act** dan **lost update**:

```text
if (stok > 0) { stok = stok - 1; }   // dua request bisa lolos cek yang sama
```

Perbaikan, urut dari paling murah:

1. **Batasan database**: unique constraint, foreign key, `CHECK`.
2. **Operasi atomik**: `UPDATE ... SET stok = stok - 1 WHERE id = ? AND stok > 0`.
3. **Optimistic locking**: kolom versi, gagal bila versi berubah.
4. **Pessimistic locking**: `SELECT ... FOR UPDATE` di dalam transaksi pendek.
5. **Lock aplikasi/mutex** bila benar-benar perlu di satu proses.

Aturan:

- Lock selalu dengan urutan konsisten.
- Transaksi sesingkat mungkin.
- Jangan menahan lock saat menunggu pengguna atau jaringan.
- Uji dengan konkurensi nyata bila memungkinkan. Bila tidak, jelaskan skenario yang dipertimbangkan dan batas pengujiannya.

### 7.2 Concurrent Map Writes

Tier `NOTED` (bergantung bahasa).

- Go: `map` tidak aman untuk konkurensi; "concurrent map writes" adalah fatal error yang tidak bisa dipulihkan. Gunakan `sync.Mutex`, `sync.Map` untuk pola yang tepat, atau kepemilikan lewat channel.
- `slice` yang di-append dari beberapa goroutine juga rusak, walau tanpa pesan error.
- Jalankan test dengan race detector (`go test -race`).
- Di bahasa lain yang punya worker/thread (Node worker threads, Java, C#), aturan yang sama: setiap state mutable bersama harus punya mekanisme perlindungan yang tertulis.
- Python dengan GIL bukan jaminan otomatis; operasi baca-ubah-tulis tetap tidak atomik.

Aturan umum: **setiap state mutable yang dibagi antar eksekusi paralel harus mendokumentasikan cara perlindungannya.**

### 7.3 Unchecked Type Assertions

Tier `SHOULD` (bergantung bahasa).

- Go: pakai `v, ok := x.(T)`, bukan `v := x.(T)` yang panic. Waspadai typed nil di interface.
- TypeScript: `as` membungkus kebohongan. Data dari JSON, database, atau environment harus divalidasi dengan schema sebelum dipakai bertipe.
- Java/C#: cast yang mengandalkan asumsi eksternal perlu pemeriksaan.
- Prinsipnya satu: **data yang berasal dari luar proses adalah untrusted**. Validasi di batas, bukan di tengah logika bisnis.

## 8. Kapasitas dan Stabilitas Proses

### 8.1 Memory Leak dan OOM

Gejala leak: RSS naik terus sepanjang waktu dan tidak turun setelah traffic berhenti. Bukan masalah sesaat, melainkan pertumbuhan monoton.

Penyebab umum: cache in-memory tanpa batas, listener/interval yang tidak dilepas, referensi di closure panjang, identity map ORM yang tidak dibersihkan, antrian tak berbatas.

Aturan:

- Setiap cache in-memory punya ukuran maksimum dan kebijakan eviction.
- Setiap resource (file, koneksi, listener, timer) punya pemilik yang jelas dan dilepas.
- Proses berat (export besar, pemrosesan gambar) dibuat streaming, bukan menampung seluruh data di memori.
- Container punya memory limit dan aplikasi punya alert pada RSS.
- Uji dengan beban berulang (soak test) bila klaim "stabil" ingin dibuat.
- OOM yang terjadi harus tercatat sebagai insiden dan dipelajari, bukan di-restart diam-diam lalu dianggap selesai.

### 8.2 Disk I/O Bottleneck dan Latensi Tulis

- Log tanpa rotasi adalah penyebab termudah disk penuh. Wajib: rotasi ukuran dan retensi.
- Backup, reindex, dan job berat dijadwalkan di luar jam sibuk.
- Batch penulisan database; jangan `fsync` per baris bila bisa batch.
- Pisahkan disk database, log, dan upload bila volume tinggi.
- Pantau ruang disk dengan alert jauh sebelum penuh (misalnya 80%). Database yang kehabisan disk bisa rusak.
- Pantau `iowait` dan latensi disk sebelum menyimpulkan aplikasi lambat.
- Hindari swap untuk database produksi.

### 8.3 TCP Port Exhaustion

Gejala: error "cannot assign requested address" atau "connection refused" dari sisi klien, padahal server sehat. Penyebab: banyak koneksi keluar berumur pendek ke host yang sama sehingga port ephemeral habis dan menumpuk di `TIME_WAIT`.

- Pakai ulang HTTP client (keep-alive) dan connection pool; jangan membuat client per request.
- Batasi koneksi ke dependency dengan pool.
- Kurangi request yang tidak perlu ke dependency yang sama.
- Pantau jumlah koneksi keluar dan state `TIME_WAIT`.

### 8.4 Idempotency

Idempotency adalah syarat agar retry, webhook, dan double submit aman.

- Operasi pembayaran, pembuatan order, dan pemrosesan webhook memakai **idempotency key** dari klien, disimpan dengan unique constraint dan respons asli.
- Handler queue harus idempoten: efek yang sama tidak menciptakan data ganda.
- Webhook vendor: verifikasi tanda tangan, simpan identifier event, abaikan duplikat.
- `GET`, `PUT`, `DELETE` bersifat idempoten secara definisi; `POST` tidak dan harus dibuat aman secara eksplisit.
- Bukti: satu test yang mengirim request yang sama dua kali dan memastikan hanya satu record dibuat.

## 9. Observability, Cache, dan Queue

### 9.1 Log Aggregation dan Monitoring

Log:

- Terstruktur (JSON), dengan `timestamp`, level, `request_id`/`correlation_id`, route, durasi, status, dan error code.
- Ditulis ke stdout oleh aplikasi, dikumpulkan oleh sistem (Loki, ELK, CloudWatch), bukan ditulis manual ke file yang tersebar.
- Tidak memuat password, token, cookie, data kartu, atau PII yang tidak perlu.
- Retensi ditentukan dan biayanya disadari.

Metrik minimum:

- Service: rate request, error rate, latency (p50/p95/p99).
- Resource: CPU, memori, disk, koneksi DB, kedalaman queue.
- Database: slow query, jumlah koneksi, deadlock.
- Bisnis: satu atau dua metrik bermakna untuk produk (login gagal, order sukses), bukan hanya metrik teknis.

Alert:

- Setiap alert harus **actionable**: ada pemilik, ambang, dan prosedur di `RUNBOOK.md`.
- Alert pada gejala yang dirasakan pengguna (error rate, latensi, uptime), bukan pada penyebab yang belum tentu bermakna.
- Alert yang selalu berbunyi akan diabaikan. Hapus atau perbaiki.

Error tracking (misalnya Sentry) dianggap bagian minimum, bukan kemewahan: tanpa itu, error di produksi hanya diketahui pengguna.

Uptime check dari luar wajib: memeriksa aplikasi dari internet, bukan dari dalam server yang sama.

### 9.2 Caching

Setiap cache wajib menjawab lima pertanyaan berikut sebelum ditambahkan:

1. Apa kunci cache-nya, dan apakah kunci itu cukup membedakan konteks (user, tenant, bahasa, permission)?
2. Berapa TTL-nya, dan apa dampak basi selama TTL itu?
3. Bagaimana invalidasi-nya ketika data berubah?
4. Apa yang terjadi bila cache mati atau kosong? (Harus tetap benar, hanya lebih lambat.)
5. Bagaimana mencegah cache stampede saat banyak request memuat kunci yang sama?

Aturan:

- Lapisan berbeda punya kebijakan berbeda: browser (`Cache-Control`, `ETag`), CDN, reverse proxy, aplikasi (Redis), query cache.
- Jangan meng-cache data milik user dengan kunci bersama.
- Jangan meng-cache tanpa strategi invalidasi. `03` bagian 7.2 sudah melarang ini.
- Cache dianggap optimisasi: aplikasi harus benar tanpanya.
- Ukur dampaknya (latensi, beban DB) sebelum dan sesudah, jangan diklaim.

### 9.3 Message Queue dan Job Queue

Aturan dasar:

- Delivery default adalah **at-least-once**. Konsumen wajib idempoten.
- Ack setelah pekerjaan berhasil, bukan sebelumnya.
- Visibility timeout lebih panjang dari durasi maksimum pemrosesan, atau pesan diproses ulang saat masih berjalan.
- Retry dengan backoff, lalu **dead letter queue**. Pesan yang gagal terus tidak boleh berputar selamanya.
- Worker punya timeout per job dan batas konkurensi.
- Graceful shutdown: selesaikan job yang berjalan atau kembalikan ke antrian.
- Urutan hanya dijamin bila memang dirancang untuk itu (partition key), dan jangan mengasumsikan urutan tanpa bukti.
- Pantau **lag antrian**, bukan hanya jumlah pesan.
- Backpressure: bila konsumen lebih lambat dari produsen, antrian tumbuh tanpa batas dan menjadi OOM.

Untuk project kecil, tabel job di database adalah pilihan sah dan sering lebih tepat daripada memasang broker. Nyatakan pilihan itu di `DECISIONS.md`.

## 10. Konfigurasi dan Rahasia

- Konfigurasi dibaca dari environment atau mekanisme resmi framework, tidak ditanam di kode.
- `.env` tidak di-commit; `.env.example` di-commit tanpa nilai rahasia.
- **Validasi konfigurasi saat startup**: variable wajib, tipe, dan nilai yang diizinkan. Gagal cepat dengan pesan jelas.
- Akses konfigurasi lewat satu objek konfigurasi bertipe, bukan `process.env.X` yang tersebar di logika bisnis.
- Nilai per environment (dev, staging, prod) terpisah dan terdokumentasi.
- Rahasia tidak pernah masuk: source code, log, image container, bundle frontend, query string, atau pesan error ke pengguna.
- Scan sebelum commit (`gitleaks`, `trufflehog`, atau setara) dan pastikan `.env` tidak terlacak git.
- Rahasia yang pernah bocor dianggap compromised: **rotasi wajib**. Menulis ulang git history tidak cukup karena salinan mungkin sudah ada.
- Prinsip privilege minimum untuk setiap kredensial: user DB aplikasi, API key, dan token service hanya punya hak yang dibutuhkan.
- Perubahan konfigurasi adalah perubahan sistem: catat, uji, dan punya cara kembali.

## 11. Template Siap Pakai

Folder `templates/` berisi contoh yang mengikuti aturan modul ini. Semuanya contoh kerja, bukan hasil ukur project Anda: sesuaikan sebelum dipakai, dan jangan klaim sudah jalan tanpa menjalankannya.

| Template | Untuk | Bagian acuan | Status verifikasi |
|---|---|---|---|
| `templates/Dockerfile` | Image produksi multi-stage, non-root, exec entrypoint | §4.2 | Belum dibangun (Docker tidak tersedia di mesin saat ditulis) |
| `templates/.dockerignore` | Konteks build tanpa rahasia dan artefak | §4.2 | Ditinjau manual |
| `templates/ci.yml` | Pipeline GitHub Actions: kualitas, build image, scan, artefak | §4.1 | YAML valid (di-parse); job belum dijalankan |
| `templates/nginx.conf` | Reverse proxy, TLS, header keamanan, rate limit, timeout | §4.4, §5.5, §5.7 | `nginx -t` berhasil pada nginx 1.22.0 |
| `templates/RUNBOOK_TEMPLATE.md` | Prosedur operasional per project | §9.1, §11 | Ditinjau manual |
| `templates/Dockerfile.laravel` | Image Laravel: vendor, aset Vite, php-fpm Alpine, config cache saat build | §4.2 | `php -l` bersih; belum dibangun |
| `templates/Dockerfile.php-apache` | Image CodeIgniter 3 / PHP murni di atas Apache | §4.2 | `php -l` bersih; belum dibangun |
| `templates/.env.example` | Daftar variabel konfigurasi wajib: 48 kunci, tanpa duplikat | §10 | Duplikat diperiksa otomatis |
| `templates/docker/php-production.ini` | Batas upload, timeout, OPcache, cookie aman | §5.10, §9 | `parse_ini_file` OK, 23 kunci |
| `templates/docker/apache-deny.conf` | Blokir akses file internal bila DocumentRoot meleset | §4.4 | Ditinjau manual |

Aturan pemakaian:

- Salin ke project, lalu ganti setiap placeholder. Jangan menautkan template langsung dari Starter Pack sebagai konfigurasi project.
- Template yang belum diuji pada mesin Anda tetap berstatus belum terverifikasi, apa pun isi tabel di atas.
- File konfigurasi yang dieksekusi (Dockerfile, CI, nginx) disimpan dengan line ending LF. Dokumen Markdown mengikuti konvensi pack (CRLF).
- Jangan menyalin template lalu melaporkan "sudah siap produksi". Bukti tetap diperlukan sesuai checklist di §12.

## 12. Production Readiness Checklist

Isi dengan bukti, bukan centang. Setiap baris yang `PASS` harus menyebut bagaimana dibuktikan.

### Critical (MUST)

- [ ] Pipeline build dan deploy berjalan, artefak punya digest.
- [ ] Rollback pernah dicoba atau setidaknya prosedurnya jelas dan artefak lama tersedia.
- [ ] Backup ada, dan restore pernah diuji di lingkungan aman.
- [ ] HTTPS aktif, sertifikat auto-renew, masa berlaku dipantau.
- [ ] Timeout terpasang pada setiap dependency, nilainya terdokumentasi.
- [ ] Retry hanya pada operasi idempoten dan punya backoff.
- [ ] Semua query memakai parameter binding; pencarian raw SQL sudah ditinjau.
- [ ] Rate limit aktif pada login, reset password, dan endpoint mahal.
- [ ] Connection pool dikonfigurasi dan tidak ada panggilan eksternal di dalam transaksi.
- [ ] Rahasia tidak ada di source, log, atau image; scan bersih.
- [ ] Error tracking dan log terpusat aktif.
- [ ] Health check live/ready terpisah dan cepat.
- [ ] Konfigurasi divalidasi saat startup.
- [ ] Smoke test pasca-deploy didefinisikan.

### Important (SHOULD)

- [ ] Index untuk query panas ditambahkan berdasarkan bukti.
- [ ] N+1 pada endpoint utama diukur dan diperbaiki.
- [ ] Cache punya TTL, invalidasi, dan perilaku saat cache mati.
- [ ] Queue punya retry, DLQ, dan pemantauan lag.
- [ ] Antrian dan cache punya batas memori.
- [ ] Log rotasi dan retensi dikonfigurasi.
- [ ] Alert punya pemilik dan prosedur.
- [ ] Uji beban ringan dilakukan dan hasilnya dicatat.
- [ ] `RUNBOOK.md` berisi prosedur untuk insiden yang paling mungkin.

### Product-dependent (NOTED)

- [ ] Kubernetes: requests/limits/probes/PDB diatur.
- [ ] gRPC: deadline diteruskan, reflection mati.
- [ ] WebSocket: heartbeat, reconnect, batas koneksi.
- [ ] Multi-service: outbox pattern dan konsumen idempoten ada.

Setiap kotak yang tidak dicentang harus punya alasan tertulis: bukan masalah untuk project ini, atau risiko yang diterima dengan sadar.

## 13. Anti-Patterns

Jangan:

- menyebut sistem produksi karena build hijau atau halaman terbuka,
- men-deploy dengan `git pull` di server produksi,
- menyalakan retry di semua lapisan sekaligus,
- menganggap `*` pada CORS sebagai "sementara" yang dibiarkan permanen,
- menyimpan token JWT di `localStorage` untuk aplikasi sensitif,
- menjalankan migration destruktif tanpa backup dan persetujuan,
- membiarkan health check selalu `200`,
- meng-cache tanpa invalidasi,
- menahan koneksi database selama panggilan HTTP,
- mengabaikan timeout karena "jaringan lokal cepat",
- menutup kebocoran memori dengan restart terjadwal tanpa memeriksa penyebabnya,
- mengklaim tahan DDoS tanpa konfigurasi dan uji,
- menyalin daftar topik ini sebagai "sudah dikerjakan" tanpa satu pun baris bukti,
- memasang Kubernetes, gRPC, atau broker pesan hanya karena tercantum dalam checklist.

## 14. Compact Production Instruction

> Bangun sistem yang bisa dijalankan, diamati, dan dipulihkan. Setiap panggilan jaringan punya timeout, setiap retry idempoten dan berbackoff, setiap proses punya batas sumber daya, dan setiap error terlihat. Jaga rahasia di luar source dan log. Konfigurasi divalidasi saat startup. Ukur sebelum mengklaim: latensi, query, memori, disk, dan koneksi dibuktikan dengan angka nyata, bukan perasaan. Untuk sistem yang menyimpan data nyata: backup yang pernah di-restore, rollback yang pernah diuji, monitoring yang punya pemilik, dan runbook yang bisa dibaca orang lain. Nyatakan apa yang belum diverifikasi sebelum menyebut sesuatu siap produksi.
