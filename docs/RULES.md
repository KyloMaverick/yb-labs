# ⚖️ RULES.md — Konstitusi Kode YB Labs

**Version:** 1.0 Final
**Status:** Wajib dipatuhi oleh semua AI (Cursor, Gemini, dll.)
**Paired with:** BRIEF.md & VISUAL_BRIEF.md

---

## 1. TECH STACK (Disarikan dari BRIEF.md)
- **Frontend:** HTML5, Tailwind CSS (via CDN atau build), Vanilla JavaScript.
- **Backend (Opsional):** Supabase (hanya untuk form kontak & chatbot log).
- **Hosting:** Vercel (auto-deploy dari GitHub).
- **Font:** Cormorant Garamond (heading), Inter (body). Sumber: Google Fonts.

---

## 2. ATURAN TEKNIS WAJIB
- **Semantic HTML:** Gunakan `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`. Jangan gunakan `<div>` untuk semua elemen.
- **Heading Hierarki:** H1 → H2 → H3 terstruktur. Tidak boleh loncat (misal: H1 langsung ke H4).
- **Gambar:**
  - Semua `<img>` wajib ada atribut `alt=""` yang deskriptif.
  - Gunakan format WebP dengan fallback JPG.
  - Lazy loading untuk gambar di bawah lipatan (attribute `loading="lazy"`).
- **Form & Tombol:**
  - Semua input harus punya `<label>` yang terhubung.
  - Tombol harus bisa diakses dengan keyboard (Tab/Enter) dan punya `aria-label` jika hanya berupa ikon.

---

## 3. PERFORMA & ANIMASI (Progressive Enhancement)
- **Desktop (>1024px):** Boleh pakai animasi kompleks: Spotlight effect, 3D tilt, parallax halus.
- **Tablet (768-1024px):** Kurangi animasi. Tidak ada 3D, parallax minimal. Gunakan transisi opacity/fade.
- **Mobile (<768px):** **Matikan semua animasi berat.** Hanya boleh transisi CSS sederhana: fade, slide, scale 2D. Durasi animasi maksimal 200ms.
- **Loading Screen:** Total durasi tidak boleh lebih dari 1.2 detik (0.8s menggambar, 0.4s transisi keluar).
- **Throttle:** Event `mousemove` untuk efek Spotlight harus di-throttle (max 60fps).

---

## 4. AKSESIBILITAS (WCAG 2.1 AA)
- **Kontras Warna:** Minimal 4.5:1 untuk teks normal, 3:1 untuk teks besar (18px+).
- **Focus State:** Semua elemen interaktif harus punya `focus-visible` outline `2px solid #C9A96E` dengan offset 2px.
- **Keyboard Navigation:** Semua menu, tombol, form, dan chatbot harus bisa dioperasikan hanya dengan keyboard (Tab, Enter, Esc, Arrow Keys).
- **Skip Link:** Sediakan "Skip to main content" di awal halaman.

---

## 5. FALLBACK & ERROR HANDLING
- **CSS Grid:** Jika browser tidak support, fallback ke Flexbox.
- **Backdrop-filter:** Jika tidak support, fallback ke solid background dengan opacity lebih tinggi.
- **JavaScript:** Bungkus semua script interaktif dengan `try...catch`. Jika error, fitur mati secara diam-diam, tidak merusak halaman.
- **Gambar Gagal Muat:** Tampilkan placeholder dengan warna latar dan teks alternatif.

---

## 6. PANTAKAN MUTLAK (JANGAN PERNAH)
- ❌ **Lorem Ipsum** atau teks placeholder tidak bermakna.
- ❌ **Hard Selling:** Kata "Murah", "Promo", "Diskon", "Pesan Sekarang", atau urgensi palsu.
- ❌ **Warna di Luar Palet:** Hanya boleh pakai Navy `#0A0F1A`, Emas `#C9A96E`, Putih `#FFFFFF`, Abu `#F8F9FA`, dan turunannya.
- ❌ **Library Berat:** Jangan usulkan Framer Motion, GSAP, atau library animasi besar lainnya. Gunakan CSS Animation atau Web Animations API.
- ❌ **`!important`** dalam CSS, kecuali untuk override tema mode gelap/terang.

---

## 7. FORMAT OUTPUT KODE
- Berikan kode per komponen atau section, jangan dump seluruh halaman jika diminta satu bagian.
- Tambahkan komentar singkat di bagian kode yang logikanya tidak jelas.
- Gunakan `async/await` untuk operasi asynchronous, hindari callback.
- Gunakan Tailwind classes. Jangan menulis CSS kustom kecuali benar-benar diperlukan (contoh: animasi keyframes).