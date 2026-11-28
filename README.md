# Portal Belajar AI — AI Creator Labs

Landing page statis satu file (`index.html`). Tanpa build, tanpa dependensi.

## Deploy ke Vercel

**Lewat GitHub (disarankan)**
1. Buat repository baru, unggah `index.html`, `vercel.json`, dan `README.md`.
2. Di Vercel: Add New > Project > pilih repository tersebut.
3. Framework Preset: **Other**. Kosongkan Build Command dan Output Directory.
4. Klik Deploy.

**Lewat Vercel CLI**
```
npm i -g vercel
vercel --prod
```
Jalankan dari folder ini. Jika ditanya framework, pilih Other.

## Mengisi materi

Buka `index.html`, cari komentar `ISI MATERI` di bagian `<script>`. Ada tiga daftar:

- `R` = resource: `[judul, deskripsi, kategori, link]`
- `V` = video: `[judul, durasi, topik, warna thumbnail, link]`
- `A` = artikel: `[tag, judul, deskripsi, waktu baca, link]`

Link bersifat opsional: tombolnya hanya muncul jika diisi. Kategori, topik, dan tag baru muncul otomatis sebagai filter dan kartu.

## Catatan
- Font (Cormorant Garamond dan Instrument Sans) dimuat dari Google Fonts, berlisensi terbuka (SIL OFL).
- Logo ditanam langsung di `index.html`, jadi tidak ada file gambar terpisah.
- Navigasi memakai hash (`#resources`, `#knowledges`, `#articles`), jadi tidak perlu pengaturan rewrite.
