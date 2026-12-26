# Modern Web Guidance

Referensi untuk alat **on-demand** yang menyediakan panduan web platform modern. File ini adalah
bagian rujukan dari `06_AUTO_SETUP_TOOLS.md`, dipisahkan agar modul setup tetap ringkas.

**Kapan membaca file ini:** saat pekerjaan menyentuh CSS, HTML, JavaScript sisi klien, performa,
aksesibilitas, atau keamanan web — dan Anda butuh panduan platform yang terkini.

**Bukan wajib untuk semua pekerjaan.** Alat ini dipanggil saat dibutuhkan, bukan dibaca di awal sesi.

---

## 1. Apa ini

`modern-web-guidance` adalah CLI dari GoogleChrome yang menyimpan **217 panduan** web platform
modern dalam 17 kategori, dapat dicari dan diambil sesuai kebutuhan.

| Atribut | Nilai |
|---|---|
| Paket npm | `modern-web-guidance` |
| Versi diuji | 1.0.5 |
| Lisensi | Apache-2.0 |
| Penerbit | GoogleChrome |
| Sumber | https://developer.chrome.com/docs/modern-web-guidance |
| Repositori | https://github.com/GoogleChrome/modern-web-guidance-src |
| Prasyarat | Node.js >= 22 |

Kategori panduan: `accessibility`, `built-in-ai`, `css`, `forms`, `html`, `js`, `performance`,
`privacy`, `pwa`, `security`, `ui-atoms`, `ui-behaviors`, `ui-components`, `user-experience`,
`visual-design`, `wasm`, `webmcp`.

---

## 2. Mengapa starterkit membutuhkannya

Starter Pack sudah menetapkan target aksesibilitas (WCAG 2.2 AA di `02` §4.2) dan mewajibkan bukti
runtime (`04`). Yang belum tercakup sebelum alat ini ditambahkan:

- **Core Web Vitals** — LCP, INP, CLS sebagai angka terukur
- **Baseline browser support** — fitur mana aman dipakai
- **Pola platform modern** — `<dialog>`, Popover API, CSS Anchor Positioning, container queries,
  view transitions, scroll-driven animation
- **Keamanan web spesifik** — Content Security Policy, sanitasi HTML, passkey/WebAuthn

Tanpa panduan ini, AI cenderung menulis pola lama dari data latih dan menambah dependency padahal
platform sudah menyediakannya secara native.

---

## 3. Cara pakai

Dua langkah. Jangan lewati langkah pertama.

### 3.1 Cari

Query 2-5 kata dalam bahasa Inggris, berorientasi aksi, satu kapabilitas per pencarian.

```bash
npx -y modern-web-guidance@latest search "<query>"
```

Aturan query:

- Sebut **kapabilitas yang terlihat pengguna**, bukan nama framework atau nama file project.
- Kalau maksud pengguna tidak menyebut komponen UI, terjemahkan ke primitif platformnya.
  "minta konfirmasi dulu" → `confirmation modal dialog`, bukan `confirm destructive action`.
- Pisahkan tugas multi-fitur menjadi beberapa pencarian.

Contoh benar dan salah:

| Benar | Salah | Alasan |
|---|---|---|
| `light dismiss dialog` | `dialog` | Terlalu pendek |
| `responsive data table` | `responsive table dark mode` | Dua topik, pisahkan |
| `confirmation modal dialog` | `close React settings modal on outside click` | Noise framework dan nama aplikasi |

Keluaran: daftar `{id, description}`. Nilai dari field `description`.

- Cocok → lanjut ke `retrieve`, jangan jalankan `list`.
- Lemah atau kosong → ulangi pencarian **sekali** dengan sinonim yang lebih konkret.
- Tetap tidak ada → lanjutkan tanpa panduan. Jangan ambil panduan yang tidak relevan.

### 3.2 Ambil

```bash
npx -y modern-web-guidance@latest retrieve "<id>"
```

Bisa beberapa id sekaligus, dipisah koma. Ambil juga panduan disiplin yang lebih luas bila berlaku
(`html`, `css`, `js`, `forms`, `accessibility`, `performance`, `security`).

Jika keluaran lebih dari ~9,5 KB, CLI menulisnya ke file sementara. **Baca file itu sampai habis**
dengan alat pembaca file, bukan `cat` atau `head`.

### 3.3 Jelajah

```bash
npx -y modern-web-guidance@latest list --categories   # daftar kategori
npx -y modern-web-guidance@latest list -c <kategori>  # isi satu kategori
```

Pakai `list` hanya untuk audit luas atau saat `search` benar-benar tidak menemukan apa pun.

---

## 4. Hasil uji nyata

Diuji pada Windows, Node v26.15.1, tanggal 26 Desember 2026 (paket mensyaratkan Node >= 22):

| Uji | Perintah | Hasil |
|---|---|---|
| Cari | `search "light dismiss dialog"` | 10 hasil relevan, id pertama `light-dismiss-a-dialog` |
| Ambil | `retrieve "light-dismiss-a-dialog"` | Panduan lengkap 4.287 byte, memuat atribut `closedby` dan nilainya |

Kedua perintah bekerja tanpa instalasi global; `npx -y` mengunduh sementara setiap panggilan.

---

## 5. Batasan dan aturan pemakaian

### 5.1 Hubungan dengan `DESIGN.md`

Panduan ini memberi **cara membangun**, bukan **arah visual**.

Urutan yang mengikat:

1. `DESIGN.md` lebih dulu menentukan arah (tipografi, spasi, warna, batasan).
2. Modern Web Guidance dipakai untuk implementasi teknis arah tersebut.

Jangan memakai panduan ini untuk memilih arah visual. Kalau `SKILL.md` bawaannya menyatakan
"jalankan pertama untuk semua tugas HTML/CSS", perlakukan itu sebagai saran alur kerja, bukan izin
melompati `DESIGN.md`.

### 5.2 Hubungan dengan Anti Slop

Anti Slop menyaring hasil yang generik. Modern Web Guidance mendorong fitur platform yang lebih baru
dan sering lebih minimal. Keduanya sejalan, tapi ada titik gesek: panduan "modern" bisa mendorong
pola yang sedang tren.

Aturan: **keramahan pengguna dan aksesibilitas menang atas kebaruan.** Kalau fitur baru memperburuk
aksesibilitas atau menambah kompleksitas tanpa manfaat terukur, jangan dipakai, dan sebutkan alasannya.

### 5.3 Yang tidak dibuktikan oleh panduan

Panduan berisi praktik yang disarankan, bukan bukti bahwa kode Anda benar. Tetap berlaku:

- Ukur sendiri LCP/INP/CLS bila mengklaim angka. Jangan mengutip angka tanpa pengukuran.
- Verifikasi perilaku di runtime, bukan hanya dari panduan.
- Panduan berlaku pada versi panduan itu. Sebutkan `--skill-version` bila hasilnya dipakai untuk
  keputusan jangka panjang, agar bisa ditelusuri ulang.

### 5.4 Biaya

Setiap panggilan `npx` mengunduh paket ~9 MB bila belum di-cache. Untuk sesi panjang, panggil
secukupnya: satu pencarian, satu pengambilan, lanjut bekerja.

---

## 6. Integrasi dengan alur starterkit

| Tahap | Peran Modern Web Guidance |
|---|---|
| `02` Gate G — arah visual | **Tidak dipakai.** Arah ditentukan `DESIGN.md` |
| `02` implementasi komponen | Dipakai: cari pola komponen, aksesibilitas, state |
| `03` engineering | Dipakai: struktur HTML, CSS, JS klien, keamanan web |
| `04` QA | Dipakai: panduan pengukuran CWV, audit aksesibilitas |
| `05` WBS | Tidak dipakai langsung; boleh dipakai untuk memperkirakan kompleksitas |

---

## Kembali ke modul

- `06_AUTO_SETUP_TOOLS.md` — status alat, instalasi, dan profil MCP
- `02_UI_UX_SYSTEM.md` §4.2 — target WCAG 2.2 AA
- `03_ENGINEERING_STANDARDS.md` — standar implementasi
