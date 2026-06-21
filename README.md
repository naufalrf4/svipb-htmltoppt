<div align="center">

# Template Slide Sekolah Vokasi IPB University

<img src="./assets/banner.svg" alt="Template Slide Sekolah Vokasi IPB" width="100%" />

<p>
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind-v4-38BDF8?logo=tailwindcss&logoColor=white" alt="Tailwind">
  <img src="https://img.shields.io/badge/PDF-16%3A9-003087" alt="PDF 16:9">
  <img src="https://img.shields.io/badge/License-MIT-CC006E" alt="MIT">
</p>

<h3>Tulis slide sebagai HTML. Presentasikan. Ekspor satu halaman per slide.</h3>

<p>Template deck modular bergaya resmi Sekolah Vokasi IPB University. Setiap slide adalah fragmen HTML kecil, desain hidup di token CSS, dan satu manifest mengatur urutan slide.</p>

</div>

---

## Tentang template ini

Template ini mengikuti panduan visual PowerPoint Sekolah Vokasi IPB University: font Arial, palet warna resmi (hitam, biru tua `#003087`, magenta `#CC006E`), footer strip gradien khas IPB, cover berfoto kampus, dan halaman penutup navy penuh. Dibuat untuk sidang, seminar, dan presentasi akademik yang butuh tampilan konsisten dengan identitas institusi.

Slide ditulis sebagai HTML biasa yang bisa di-diff di git, sistem desainnya hanya sekumpulan variabel CSS, dan untuk presentasi atau ekspor PDF tidak butuh tooling tambahan.

## Yang kamu dapat

- **Slide berbasis data.** Satu fragmen per slide di `public/slides`, diurutkan oleh `public/manifest.json`. Ubah urutan deck cukup dengan mengedit satu array.
- **Branding IPB siap pakai.** Logo Sekolah Vokasi, foto kampus cover, dan enam variasi footer strip resmi sudah terpasang.
- **Mode presentasi.** Fullscreen, scroll terkunci, navigasi panah, animasi reveal per slide yang memutar ulang tiap kunjungan.
- **Ekspor PDF 16:9.** `Ctrl+P` menghasilkan satu halaman per slide dalam rasio 16:9. Tanpa screenshot, tanpa jahit manual.
- **Theme dalam hitungan detik.** Theme `ipb` siap pakai di `tokens.css`. Ganti satu kata di manifest atau tambah palet sendiri.
- **Tailwind v4.** Komponen didefinisikan dengan `@apply` terhadap token desain, jadi utilitas dan sistem desain selalu sinkron.

## Mulai cepat

```bash
git clone https://github.com/naufalrf4/svipb-htmltoppt.git
cd svipb-htmltoppt
npm install
npm run dev
```

Buka URL yang dicetak Vite (default `http://localhost:5173`). Edit file mana pun di `public/slides` dan halaman langsung reload.

```bash
npm run build     # bundle ke dist/
npm run preview   # serve hasil build secara lokal
```

## Struktur proyek

```
svipb-htmltoppt/
├─ index.html              shell entry, memuat engine
├─ vite.config.js          Vite + plugin Tailwind
├─ public/
│  ├─ manifest.json        judul deck, theme, urutan slide
│  ├─ icons.svg            sprite ikon SVG bersama
│  ├─ assets/              logo, foto kampus, footer strip
│  └─ slides/              satu fragmen HTML per slide
├─ src/
│  ├─ main.js             loader, reveal, present mode, navigasi
│  ├─ main.css            entry Tailwind + import token
│  └─ styles/
│     ├─ tokens.css       token desain, theme IPB, Tailwind @theme
│     └─ components.css   layer base & kelas komponen via @apply
└─ assets/
   └─ banner.svg          artwork README
```

## Susunan slide

| Slide | File | Isi |
| --- | --- | --- |
| 1 | `01-cover.html` | Cover: foto kampus, logo, judul, info penyusun, footer strip |
| 2-12 | `layout-01.html` … `layout-11.html` | Kanvas kosong: topbar (logo + nomor) + footer strip |
| 13 | `12-closing.html` | Penutup: latar navy penuh, ucapan terima kasih, info nama/tanggal |

Slide `layout-01` sampai `layout-11` sengaja dikosongkan sebagai kanvas. Isi dengan layout dan komponen yang tersedia sesuai kebutuhan materi.

## Tambah konten ke slide

Setiap `layout-N.html` punya kerangka berikut:

```html
<section class="slide">
  <div class="pad">
    <div class="topbar reveal d1">
      <div class="brand"><img src="assets/logo-svipb.png" alt="Sekolah Vokasi IPB" /></div>
      <div class="num"><span data-pagenum></span></div>
    </div>
    <div class="foot-img reveal d5"><img src="assets/footer-1.png" alt="" /></div>
  </div>
</section>
```

Isi area di antara `topbar` dan `foot-img` dengan layout pilihanmu. Nomor halaman terisi otomatis lewat atribut `data-pagenum`. Kelas `reveal` plus `d1` sampai `d8` mengatur animasi masuk bertahap.

## Layout dan komponen

Layout menentukan kerangka slide: `l-cover`, `l-split`, `l-grid`, `l-statrow`, `l-timeline`, `l-divider`, `l-agenda`, `l-steps`, `l-compare`, `l-quote`, `l-qna`, `l-table`, `l-media`.

Komponen mengisinya: `stat`, `tile`, `infocard`, `agenda-item`, `step`, `node`, `badge`, `tier`, `phase`, `chip`, `iconchip`, `quote-text`, `compare-col`, `dtable`, `imgph`.

Semua diukur dalam unit container-query, jadi tipografi dan spasi ikut skala slide, bukan viewport. Slide tampil identik di galeri, di mode presentasi, dan di hasil cetak.

## Theming

Theme adalah blok variabel CSS di `src/styles/tokens.css`, diekspos ke Tailwind lewat `@theme`. Untuk ganti, set nama theme di manifest:

```json
{ "title": "Deck Saya", "theme": "ipb" }
```

Theme `ipb` memakai palet resmi Sekolah Vokasi. Untuk membuat sendiri, salin blok `[data-theme="..."]`, ganti nama, lalu sesuaikan paletnya. Karena komponen merujuk token lewat utilitas Tailwind seperti `bg-surface` dan `text-primary`, satu blok cukup untuk menata ulang seluruh deck.

## Ekspor ke PDF

Tekan `Ctrl+P` (atau `Cmd+P`) lalu pilih Save as PDF. Stylesheet cetak memaksa rasio 16:9 satu slide per halaman, menyembunyikan toolbar, dan meratakan animasi agar setiap slide tercetak penuh. Untuk hasil terbaik, aktifkan Background graphics di dialog cetak.

## Dibuat dengan AI

Template ini dirancang untuk didorong oleh AI coding agent. Repositori menyertakan [AGENTS.md](./AGENTS.md) yang mengajarkan agen struktur, aturan, dan resep prompting, jadi kamu bisa mendeskripsikan slide dalam bahasa biasa dan biarkan agen menulis markup-nya.

[CLAUDE.md](./CLAUDE.md) juga disertakan untuk tool berbasis Claude. Keduanya menunjuk ke panduan yang sama.

## Lisensi

MIT. Pakai untuk apa saja, termasuk pekerjaan komersial. Lihat [LICENSE](./LICENSE).
