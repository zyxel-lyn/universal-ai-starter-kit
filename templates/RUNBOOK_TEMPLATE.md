# RUNBOOK - [NAMA SISTEM]

> Template. Salin ke `RUNBOOK.md` di folder project, lalu ganti setiap `[ISI: ...]`.
> Baris yang masih memuat `[ISI:` berarti belum diisi; runbook itu belum siap.
> Aturan dan alasan: `08_PRODUCTION_OPERATIONS.md` bagian 9 dan 11.

## 1. Identitas

| Atribut | Nilai |
|---|---|
| Nama sistem | [ISI] |
| Repository | [ISI: URL, bukan path lokal] |
| Environment | [ISI: staging / produksi] |
| URL publik | [ISI] |
| Pemilik teknis | [ISI: nama atau role, bukan hanya "admin"] |
| Versi terakhir yang dirilis | [ISI: tag atau digest artefak dan tanggal] |

## 2. Kontak dan Eskalasi

| Situasi | Hubungi | Cara |
|---|---|---|
| Layanan mati (insiden) | [ISI] | [ISI] |
| Data hilang atau rusak | [ISI] | [ISI] |
| Dugaan kebocoran keamanan | [ISI] | [ISI] |
| Di luar jam kerja | [ISI] | [ISI] |

## 3. Akses dan Rahasia

- Rahasia disimpan di: [ISI: nama secret manager atau environment CI]. **Jangan tulis nilainya di sini.**
- Yang punya akses: [ISI]
- Cara memutar rahasia: [ISI]
- Cara masuk server: [ISI: akun dan metode] 

## 4. Arsitektur Runtime

```text
[klien] -> [reverse proxy / TLS] -> [aplikasi] -> [database]
                                        \-> [cache] / [queue]
```

| Komponen | Lokasi | Port | Catatan |
|---|---|---|---|
| [ISI] | [ISI] | [ISI] | [ISI] |

## 5. Deploy

Prasyarat: [ISI]

1. [ISI: cara memicu deploy, misalnya pipeline atau perintah]
2. [ISI: urutan migration dan siapa yang berwenang]
3. [ISI: verifikasi pasca-deploy]

Verifikasi pasca-deploy: [ISI: endpoint health, alur kritis, log awal]

## 6. Rollback

- Kapan rollback: [ISI: kriteria pemicu]
- Cara rollback: [ISI: deploy artefak sebelumnya, bukan revert commit lalu build ulang]
- Yang **tidak** ikut kembali: [ISI: migration data, perubahan schema, efek samping eksternal]
- Setelah rollback: [ISI: verifikasi dan komunikasi]

## 7. Health dan Monitoring

| Apa | Di mana | Arti normal | Arti buruk |
|---|---|---|---|
| Health endpoint | [ISI: /health/live, /health/ready] | [ISI] | [ISI] |
| Dashboard | [ISI] | | |
| Error tracker | [ISI] | | |
| Alert | [ISI] | [ISI: ambang] | [ISI: tindakan pertama] |

## 8. Insiden Umum

Isi minimal lima baris. Setiap baris harus bisa diikuti orang lain tanpa Anda.

| Gejala | Cek pertama | Tindakan aman | Eskalasi bila |
|---|---|---|---|
| Aplikasi 502/504 | [ISI: status proses, log proxy, port] | [ISI] | [ISI] |
| Lambat lalu mati | [ISI: koneksi database, pool, memori] | [ISI: restart sementara boleh, tapi dicatat] | [ISI] |
| Disk penuh | [ISI: df, ukuran log, backup] | [ISI: rotasi atau bersihkan yang aman] | [ISI] |
| Queue menumpuk | [ISI: lag, worker mati, error] | [ISI] | [ISI] |
| Error meningkat | [ISI: error tracker, deployment terakhir] | [ISI: rollback bila korelasi jelas] | [ISI] |

## 9. Restore Data

- Backup terakhir yang **terbukti** bisa di-restore: [ISI: tanggal dan hasil uji]
- Lokasi backup: [ISI]
- Prosedur restore: [ISI]
- Setelah restore: [ISI: verifikasi integritas dan komunikasi ke pengguna]

## 10. Maintenance Terjadwal

| Kegiatan | Frekuensi | Dampak downtime | Prosedur |
|---|---|---|---|
| [ISI] | [ISI] | [ISI] | [ISI] |

## 11. Keputusan Terbuka dan Jebakan Diketahui

- [ISI: hal yang belum diputuskan]
- [ISI: jebakan yang pernah menelan waktu]

## 12. Riwayat

| Tanggal | Perubahan | Oleh |
|---|---|---|
| [ISI] | [ISI] | [ISI] |
