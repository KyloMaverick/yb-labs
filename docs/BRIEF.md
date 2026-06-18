---

```markdown
# 📋 BRIEF.md — Product Requirement Document (PRD) YB Labs

**Version:** 1.0 (Final)
**Date:** 2026-05-29
**Status:** Ready for Execution

---

## 1. INFORMASI UMUM

### Identitas Proyek
- **Nama Proyek:** Website Portofolio YB Labs
- **Tagline:** "Digital Laboratory & Knowledge Library."
- **Headline (Inggris):** "Engineering the Present. Archiving the Future."
- **Sub-headline (Indonesia):** "Merancang website profesional untuk sekolah, balai desa, dan UMKM. Menyimpan semua sistem dan template agar terus berkembang."

### Tujuan & Positioning
- **Tujuan Utama:** Menunjukkan kualitas dan profesionalitas YB Labs, BUKAN menjual secara agresif.
- **Metafora:** Website adalah "laboratorium digital" — tempat eksperimen, pembelajaran, dan arsip pengetahuan.
- **Filosofi:** Transparansi, kepercayaan, dan pertumbuhan bersama klien.

### Target Audiens

**Target Audiens Utama:**
- Kepala Sekolah (PAUD, SD, SMP, SMA)
- Aparat Balai Desa / Kepala Desa
- Pelaku UMKM di Pedesaan (Kafe, Toko, Jasa Lokal)

**Target Audiens Sekunder:**
- Calon klien dari luar daerah
- Sesama developer / professional muda
- Institusi pemerintah lokal

---

## 2. PERSONA TARGET

### Persona 1: Pak Budi (Kepala Sekolah, 45 tahun)
- **Lokasi:** Daerah pinggiran / pedesaan
- **Device Utama:** Desktop (browsing di kantor sekolah)
- **Koneksi:** Stabil (WiFi kantor)
- **Pain Point:**
  - Tidak paham detail teknis web
  - Khawatir harga website mahal
  - Tidak percaya pada "orang IT" yang tidak dikenal
  - Butuh contoh website sekolah lain yang sudah jadi
- **Trigger Kepercayaan:**
  - Melihat portofolio website sekolah yang mirip
  - Penjelasan harga transparan
  - Testimoni dari kepala sekolah lain
- **Alur Ideal:** Landing → Lihat Karya → Buka demo sekolah → Hubungi

### Persona 2: Bu Ani (Kepala Desa, 40 tahun)
- **Lokasi:** Pedesaan
- **Device Utama:** Mobile (browsing sambil mobile, di rumah)
- **Koneksi:** Lambat (WiFi desa, sering putus)
- **Pain Point:**
  - Diwajibkan punya website oleh pemerintah
  - Bingung mulai dari mana
  - Budget terbatas, harus approval APBD
  - Tidak tahu apa saja fitur website desa
- **Trigger Kepercayaan:**
  - Penjelasan alur kerja yang sederhana dan step-by-step
  - Durasi project jelas
  - Harga sesuai budget desa kecil
- **Alur Ideal:** Landing → Scroll → Lihat Layanan → Chatbot tanya harga → WhatsApp

### Persona 3: Mas Dedi (UMKM, 30 tahun)
- **Lokasi:** Pedesaan, punya toko/usaha lokal
- **Device Utama:** Mobile (browsing sambil bekerja, di toko)
- **Koneksi:** Mobile data / WiFi toko (variable)
- **Pain Point:**
  - Website terasa ribet dan mahal
  - Lebih suka jualan di WhatsApp + media sosial
  - Butuh solusi cepat (tidak mau project 2 bulan)
  - Minimal feature (katalog + tombol order)
- **Trigger Kepercayaan:**
  - Paket murah dan cepat
  - Tombol WhatsApp langsung terlihat
  - Bisa lihat demo instant
- **Alur Ideal:** Landing → Lihat demo UMKM → Klik harga → WhatsApp

---

## 3. DAFTAR HALAMAN & FUNGSIONALITAS

### Navigasi Utama (6 Halaman)

| No. | Label Navigasi | Headline Halaman | Fungsi Strategis | Status |
|-----|---|---|---|---|
| 1 | Beranda | YB Labs | Tamparan pertama, ringkasan eksekutif | Wajib |
| 2 | Tentang Saya | Tentang Saya | Personal trust building | Wajib |
| 3 | Skill | The Arsenal | Menunjukkan kompetensi teknis | Wajib |
| 4 | Karya | The Archive | Bukti nyata, galeri proyek | Wajib |
| 5 | Layanan | Layanan | Menjelaskan paket & alur kerja | Wajib |
| 6 | Kontak | The Open Channel | Saluran komunikasi | Wajib |

### Halaman Khusus (Tidak di Navigasi Utama)

| No. | Label | Headline | Akses | Fungsi |
|-----|---|---|---|---|
| 7 | Demo Interaktif | The Componentarium | Link di Layanan & Footer | Test drive komponen UI |
| 8 | Studio | The Backstage Lab | Link di Footer | Transparansi proses kerja |
| 9 | Chatbot | Lab Assistant | Widget di semua halaman | Pemandu & support 24 jam |

---

## 4. SPESIFIKASI FITUR & INTERAKSI PER HALAMAN

### 4.1 Beranda (Home)

**Tujuan:** Memberikan kesan pertama profesional + inviting klien explore lebih dalam

**Layout & Visual:**
- Hero section full viewport dengan avatar YB Labs di tengah
- Avatar dengan efek Spotlight (cahaya mengikuti kursor mouse)
- Breathing Parallax (gerakan halus background saat scroll)
- 3 Kartu Target di bawah avatar: Sekolah, Desa, UMKM (dengan ikon representatif)
- Tombol CTA utama: "Eksplorasi Laboratorium →" (scroll ke Layanan/Karya)

**Interaksi:**
- Avatar: Spotlight cahaya mengikuti kursor (desktop only)
- Breathing Parallax: Background bergerak halus saat scroll (desktop only)
- Kartu Target: Hover scale + border glow, klik buka halaman terkait
- Tombol CTA: Hover background color shift, smooth scroll

**Mobile Fallback:**
- Spotlight: Disabled, tetap tampil avatar static
- Parallax: Disabled, background static
- Kartu Target: Tetap interactive, hover menjadi active/tap state
- Touch target: Min 44px untuk kartu target

**Performance:**
- Avatar image: Lazy load, WebP format
- Animation durasi: Spotlight smooth tracking, parallax offset max 30px
- Load time: < 1.5s

---

### 4.2 Tentang Saya (About)

**Tujuan:** Personal trust building melalui cerita, nilai, dan tools yang digunakan

**Layout & Visual:**
- Lanyard ID interaktif (kartu identitas seperti employee badge)
  - Tampil nama, role, deskripsi singkat
  - Saat hover (desktop): Goyang lembut (rotate max 3 derajat), cahaya soft glow
  - Photo profile dengan corner rounded

- Kartu Profil glassmorphism
  - Background: Transparan dengan blur (backdrop-filter)
  - Konten: Cerita personal (2-3 paragraf), nilai core (3 nilai), tools favorit
  - Border subtle, shadow soft

**Interaksi:**
- Lanyard: Hover → rotate lembut + scale 1.02 (desktop)
- Profil card: Scroll reveal animation (fade-in, slide-up)
- Tools: Grid dengan hover icon animation

**Mobile Fallback:**
- Lanyard: 2D rotate saja (max 2 derajat), jangan 3D perspective
- Glassmorphism: Opacity adjusted untuk readability mobile
- Touch-friendly: Layout single column

**Content:**
```
CERITA PERSONAL:
"Saya [Nama], Web Systems Engineer yang fokus membangun infrastruktur digital
untuk institusi pendidikan dan pemerintahan desa. Dengan latar belakang [Background],
saya memahami bahwa teknologi harus menjadi alat pemberdayaan, bukan hambatan.

Setiap proyek dimulai dengan mendengarkan. Tidak ada asumsi. Hanya solusi yang
dirancang khusus untuk kebutuhan unik komunitas Anda.

Saya percaya bahwa web yang baik adalah web yang sustainable — tidak hanya
terlihat bagus, tapi juga mudah digunakan dan di-maintain oleh tim lokal Anda."

NILAI CORE:
1. Jujur — Transparansi total tentang proses, timeline, harga
2. Dampak — Solusi yang benar-benar membantu, bukan hanya fancy
3. Sustainability — Sistem yang tumbuh bersama Anda, tidak tiba-tiba ketinggalan zaman

TOOLS FAVORIT:
Next.js, TypeScript, Tailwind CSS, Supabase, Vercel, Figma, Cursor
```

---

### 4.3 Skill (The Arsenal)

**Tujuan:** Menunjukkan kompetensi teknis melalui metafora visual menarik

**Layout & Visual:**
- 4 Rak laboratorium kayu gelap bertingkat dengan bingkai emas
- Setiap rak berisi wadah kaca (jar containers) berisi "spesimen" skill
- Setiap wadah: Logo skill melayang di dalam, label kategori di bawahnya
- Saat hover: Wadah sedikit membesar, cahaya soft glow

**Kategori Skill (4 Rak):**

**Rak 1: Fondasi Murni (Fundamental)**
- HTML5, CSS3, JavaScript (Vanilla)
- Fondasi web paling murni. Ringan, cepat, dan mudah dikelola.

**Rak 2: Senjata Modern (Framework & Tools)**
- React, Next.js, Tailwind CSS
- Framework modern untuk website interaktif dan dinamis.

**Rak 3: Laboratorium Digital (Backend & Data)**
- Supabase, Node.js, REST API
- Backend dan database untuk sistem yang membutuhkan penyimpanan data.

**Rak 4: Instrumen Presisi (Design & Deployment)**
- Figma, Git, Vercel
- Alat desain dan deployment untuk hasil yang rapi dan profesional.

**Interaksi:**
- Hover wadah: Scale 1.05 + box-shadow glow
- Klik wadah: Panel detail skill slide-in
  - Nama skill, deskripsi, tools relation, icon
  - Contoh penggunaan (screenshot atau demo link)
  - Proficiency level (Fundamental / Advanced / Expert)
- Scroll reveal: Stagger animation wadah saat masuk viewport

**Mobile Fallback:**
- Rak: Single column stack
- Click-to-expand: Touch state trigger panel
- Icon: Simple 2D, jangan 3D rotation

---

### 4.4 Karya (The Archive)

**Tujuan:** Menunjukkan bukti nyata kemampuan melalui galeri proyek interaktif

**Layout & Visual:**
- Grid slot arsip kaca (archive slots) berisi miniatur website
- Setiap slot: Thumbnail project, label kategori (Sekolah/Desa/UMKM), judul project
- Background miniatur: Actual screenshot website atau mockup

**Interaksi:**
- Hover slot:
  - Card terangkat (shadow meningkat, translateY -5px)
  - Miniatur website membesar sedikit (scale 1.03)
  - Border glow cahaya
  - Durasi: 200ms smooth
- Klik slot: Modal/panel detail project slide-in dari kanan
  - Panel konten: Deskripsi project, studi kasus, fitur utama, teknologi
  - Button "Lihat Demo Live" (buka iframe atau tab baru)
  - Button "Lihat Code" (jika open-source, link ke GitHub)
- Scroll reveal: Stagger animation setiap slot saat masuk viewport

**Mobile Fallback:**
- Slot: Single column stack
- Interaksi: Tap untuk expand, swipe untuk navigate antar project
- Demo: Full-screen modal, jangan overlay
- Ukuran: Responsif, tidak ada horizontal scroll

**Project Data Structure:**
```
{
  id: "project-1",
  title: "Website Sekolah Harapan",
  category: "Sekolah",
  thumbnail: "/images/project-1.jpg",
  description: "Website profil sekolah dengan sistem PPDB online",
  features: [
    "Profil sekolah & berita",
    "Sistem pendaftaran online (PPDB)",
    "Galeri kegiatan sekolah",
    "Dashboard admin sederhana"
  ],
  technology: ["Next.js", "Supabase", "Tailwind CSS"],
  liveUrl: "https://demo-sekolah.vercel.app",
  codeUrl: "https://github.com/yblabs/...",
  caseStudy: "Kepala sekolah [Nama] kesulitan mengelola pendaftaran siswa baru.
             Kami membangun sistem PPDB online yang mengurangi waktu pendaftaran
             dari 2 hari jadi 2 jam. Hasil: Kepuasan orangtua meningkat 85%."
}
```

**Koleksi Awal:**
1. Website Sekolah Harapan (Kategori: Sekolah) - Real demo
2. Portal Desa Digital (Kategori: Desa) - Real demo
3. Website Toko Kopi (Kategori: UMKM) - Real demo
4. Coming Soon: Proyek-proyek mendatang (placeholder inspiratif)

---

### 4.5 Layanan (Services)

**Tujuan:** Menjelaskan alur kerja transparansi dan menampilkan pilihan paket

**Bagian 1: The Synthesis Protocol (Alur Kerja)**

**Layout & Visual:**
- 4 langkah animasi bertingkat (timeline vertikal):
  1. **Konsultasi** — Kami mendengarkan kebutuhan Anda
  2. **Rancang** — Membuat blueprint solusi
  3. **Rekayasa** — Membangun sistem
  4. **Meluncur** — Deploy & training

- Setiap langkah:
  - Nomor urut (1-4) dalam lingkaran
  - Icon representatif (MessageCircle, Palette, Code, Rocket)
  - Judul langkah
  - Deskripsi singkat (2-3 kalimat)
  - Timeline estimasi

**Interaksi:**
- Scroll reveal: Setiap langkah fade-in + scale, stagger 0.15s
- Hover langkah: Border glow cahaya, icon berubah warna menjadi emas
- Connecting line: Animated SVG path yang "draw" saat scroll

**Content (The Synthesis Protocol):**
```
LANGKAH 1: KONSULTASI
"Kami duduk bersama Anda, mendengarkan tantangan, mimpi, dan batasan.
Tidak ada anggapan. Hanya pertanyaan jujur dan pencatatan cermat.
Durasi: 1 minggu."

LANGKAH 2: RANCANG
"Kami merancang blueprint lengkap: wireframe, user flow, arsitektur teknis.
Anda review dan approve sebelum kami menulis kode pertama.
Durasi: 1-2 minggu."

LANGKAH 3: REKAYASA
"Kami membangun sistem dalam sprint 2-mingguan. Update progress setiap hari.
Anda bisa lihat hasil kerja, memberikan feedback, dan kami adjust.
Durasi: 4-6 minggu (tergantung paket)."

LANGKAH 4: MELUNCUR
"Website goes live. Kami train tim Anda. Dokumentasi lengkap ditinggalkan.
1 bulan support gratis untuk bug fixing dan optimasi kecil.
Durasi: 1 minggu training + ongoing support."
```

---

**Bagian 2: Pod Paket (Pricing)**

**Layout & Visual:**
- 3 Pod Paket horizontal (desktop) / vertical stack (mobile)
- Setiap pod: Card glassmorphism dengan border subtle
- Standard pod: Highlighted (border glow emas, badge "Pilihan Populer")
- Tidak ada tombol "Pesan Sekarang", hanya "Konsultasi Gratis"

**Paket Specification:**

```
PAKET 1: BASIC — Fondasi Digital
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Harga Mulai: Rp 1.500.000
Timeline: 3-5 minggu
Effort: ~20 jam kerja
Tech Stack: HTML5, Tailwind CSS, Vanilla JS (Ringan & Cepat)

✓ Website 3-5 halaman (responsif)
✓ Konten & foto Anda sendiri
✓ Design profesional (custom, bukan template)
✓ SEO dasar (meta tags, sitemap)
✓ Google Analytics setup
✓ 1 bulan support gratis
✓ Hosting recommendation + domain setup

✗ Sistem database
✗ Admin dashboard
✗ Integrasi pihak ketiga
✗ Ongoing maintenance

Cocok Untuk:
- Sekolah PAUD/TK yang butuh profil online pertama kali
- UMKM dengan produk sederhana
- Organisasi yang hanya butuh informasi statis
```

```
PAKET 2: STANDARD — The Laboratory (Pilihan Populer)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Harga Mulai: Rp 3.000.000
Timeline: 6-8 minggu
Effort: ~35 jam kerja
Tech Stack: React/Next.js, Supabase (Interaktif & Dinamis)

✓ Semua fitur BASIC, plus:
✓ Website 5-10 halaman
✓ Database sederhana (Supabase)
✓ Admin dashboard mini (login + CMS)
✓ Form kontak → email + database
✓ Contact form automation
✓ Performance optimization
✓ 3 bulan support gratis
✓ Basic training untuk admin

✗ Fitur advanced (payment gateway, user login)
✗ Mobile app
✗ API public

Cocok Untuk:
- Sekolah dengan sistem pendaftaran online sederhana
- Desa yang butuh portal informasi + form pengajuan
- UMKM dengan katalog produk + form order
```

```
PAKET 3: PREMIUM — The Archive (Custom)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Harga: Custom quote (mulai Rp 6.000.000+)
Timeline: 10-14 minggu+
Effort: ~60+ jam kerja
Tech Stack: Full-Stack Custom (Next.js, Node.js, Supabase) (Solusi Kompleks)

✓ Semua fitur STANDARD, plus:
✓ Unlimited pages & fitur custom
✓ User authentication (multi-role: admin, staff, user)
✓ Advanced database architecture
✓ Payment gateway integration (Midtrans, Stripe)
✓ Mobile app considerations
✓ API documentation (jika ada)
✓ 6 bulan support + ongoing maintenance
✓ Dedicated chat support
✓ Quarterly review & optimization

✗ Tergantung kebutuhan (discuss dengan tim)

Cocok Untuk:
- Sekolah besar dengan sistem attendance, grades, parent portal
- Desa dengan sistem transparansi anggaran, forum masyarakat
- UMKM dengan membership program, inventory management
- Organisasi dengan kebutuhan khusus yang kompleks
```

**Paket Option: Custom (Di bawah 3 pod)**

```
CUSTOM? BISA BANGET.
Jika kebutuhan Anda tidak sesuai paket standar, mari diskusi.
Kami bisa:
- Merge fitur dari multiple paket
- Extend timeline dengan budget lebih fleksibel
- Cicilan monthly basis selama project (jika Anda UMKM/desa)

Hubungi untuk custom quote.
```

**Interaksi:**
- Scroll reveal: Stagger pod saat masuk viewport
- Hover pod: Scale 1.02, shadow meningkat, border glow
- Standard pod: Always highlighted (badge "Pilihan Populer", border emas)
- Tombol "Konsultasi Gratis" di setiap pod: Warna emas, hover brightness
- Klik tombol: Smooth scroll ke halaman Kontak

---

### 4.6 Kontak (The Open Channel)

**Tujuan:** Saluran komunikasi non-agresif, mudah diakses

**Layout & Visual:**
- Form konsultasi minimal (input dengan garis bawah style)
  - Nama (required)
  - Email (required)
  - Pesan / Deskripsi kebutuhan (required)
  - Paket minat (dropdown: Basic/Standard/Premium/Tidak tahu)
  - Tombol kirim

- Kartu ID YB Labs (prominent, tidak tertimbun form)
  - Avatar photo
  - Nama lengkap, title
  - Bio singkat
  - Tombol WhatsApp (warna hijau, icon WhatsApp)
  - Email link
  - Location
  - Working hours

**Interaksi:**
- Form input: Focus indicator (border warna emas), placeholder terang
- Tombol kirim: Hover background shift, loading state (spinner), success message
- WhatsApp button: Hover scale + glow, klik buka chat langsung
- Form validation: Real-time, error message bahasa Indonesia

**Error & Success Messages:**
```
ERROR:
"Email tidak valid. Pastikan format benar (contoh: nama@email.com)"
"Pesan tidak boleh kosong. Tolong jelaskan kebutuhan Anda sedikit lebih detail."
"Terjadi kesalahan saat mengirim. Coba lagi atau hubungi via WhatsApp."

SUCCESS:
"Terima kasih! Pesan Anda sudah kami terima. Kami akan merespons dalam 24 jam."
"Jika mendesak, hubungi kami langsung via WhatsApp →"
```

**Integration:**
- Form submission → Kirim ke email YB Labs + Simpan di Supabase database
- WhatsApp button: Link ke https://wa.me/[NOMOR] dengan pre-filled message
- Fallback: Jika form error, tetap ada tombol WhatsApp untuk komunikasi alternatif

---

### 4.7 Demo Interaktif (The Componentarium)

**Tujuan:** Klien bisa test drive komponen UI, lihat bagaimana website bekerja

**Layout & Visual:**
- Grid wadah kaca berisi komponen UI live:
  - Tombol (berbagai state: default, hover, active, disabled)
  - Kartu (card dengan shadow, border, hover state)
  - Form input (text, email, select, textarea)
  - Badge & labels
  - Table dengan pagination
  - Navigation tabs
  - Modal/dialog
  - Toast notification

- Setiap komponen: Wadah transparan, bisa di-interact

**Interaksi:**
- Klik komponen: Buka panel detail
  - Nama komponen
  - Props/options
  - Kode sumber (syntax highlight)
  - Variasi state (hover, active, disabled, loading)
  - Copy kode button
- Hover komponen: Glow cahaya, label tooltip

**Content:**
```
KOMPONEN TERSEDIA:
1. Primary Button (solid emas)
2. Secondary Button (outline)
3. Project Card (hover effect)
4. Service Pod (pricing card)
5. Form Input (text, email)
6. Toast Notification (success, error, warning)
7. Modal Dialog (header, body, footer)
8. Tabs Navigation (active indicator)
9. Badge (berbagai warna)
10. Loading Spinner (animasi)
```

**Mobile Fallback:**
- Grid single column
- Interaksi: Tap untuk expand, swipe untuk navigasi
- Kode sumber: Expandable section, jangan popup overlay

---

### 4.8 Studio (The Backstage Lab)

**Tujuan:** Transparansi proses kerja, menunjukkan bagaimana kami bekerja

**Layout & Visual:**
- Grid jurnal (timeline card) berisi screenshot proses digital:
  - Screenshot Figma design
  - Screenshot Cursor coding session
  - Screenshot testing checklist
  - Screenshot deployment logs
  - Deskripsi singkat setiap tahap

- Setiap card: Label tahap, tanggal, durasi, kesimpulan

**Interaksi:**
- Hover card: Shadow meningkat, zoom image preview
- Klik card: Buka modal dengan full-size screenshot
- Filter button: Filter berdasarkan project atau tahap (Figma, Code, Test, Deploy)

**Content Example:**
```
TAHAP 1: DISCOVERY & DESIGN
Screenshot: Figma wireframe sekolah portal
Deskripsi: "Kami membuat wireframe 5 halaman: profil, PPDB, galeri, kontak, admin.
           Setiap halaman di-discuss dengan kepala sekolah untuk memastikan sesuai
           kebutuhan. Durasi: 3 hari."
Status: Complete
Date: 15-17 Mei 2026

TAHAP 2: CODING & SETUP
Screenshot: VS Code dengan komponen Next.js
Deskripsi: "Membuat component library: Button, Card, Form, Navigation.
           Setup Tailwind CSS, integration Supabase untuk database.
           Durasi: 5 hari, commit per hari."
Status: In Progress
Date: 18-22 Mei 2026

TAHAP 3: INTEGRATION & TESTING
Screenshot: Testing checklist, Lighthouse report
Deskripsi: "Testing semua fitur: form submission, image optimization,
           SEO meta tags, mobile responsiveness. Lighthouse score: 95.
           Durasi: 2 hari."
Status: Complete
Date: 23-24 Mei 2026

TAHAP 4: DEPLOYMENT
Screenshot: Vercel deployment log, domain setup
Deskripsi: "Push ke GitHub, auto-deploy via Vercel. Setup custom domain.
           DNS record update, SSL certificate. Website live!
           Durasi: 2 jam."
Status: Complete
Date: 25 Mei 2026
```

**Privacy Note:**
```
"Data klien riil tidak ditampilkan untuk privacy. Screenshot di-blur/anonymized
untuk melindungi informasi sensitif klien. Hanya process flow dan technical
approach yang ditunjukkan."
```

---

### 4.9 Chatbot (Lab Assistant)

**Tujuan:** Pemandu 24 jam, menjawab pertanyaan umum, lead qualifying

**Layout & Visual:**
- Widget floating di kanan bawah screen
- Avatar YB Labs di lingkaran kaca (glassmorphism)
- Status indicator: Online (dot hijau) / Offline (dot abu)
- Draggable (optional, untuk mobile space saving)

**Interaksi:**
- Klik avatar: Chat window slide-in dari kanan (desktop) / full-screen modal (mobile)
- Chat bubbles: User (kanan, background emas), Bot (kiri, background transparan)
- Quick replies: Chip button yang bisa diklik
- Typing indicator: Dot animation saat bot "mengetik"
- Close button: X di header chat window

**Chat Flows & Quick Replies:**

```
GREETING:
Bot: "Halo! 👋 Saya Lab Assistant, pemandu digital YB Labs.
      Ada yang bisa saya bantu?"

Quick Replies:
1. "Lihat Paket Layanan"
2. "Tanya Harga"
3. "Bagaimana Cara Memesan?"
4. "Hubungi via WhatsApp"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

FLOW 1: Lihat Paket Layanan
User clicks → Bot: "Kami punya 3 paket utama:

📦 BASIC (Rp 1.5M) — Website profil + info statis
📦 STANDARD (Rp 3M) — Website + database & admin dashboard
📦 PREMIUM (Custom) — Semua fitur + custom development

Paket mana yang paling sesuai kebutuhan Anda?"

Quick Replies:
- "Basic (Rp 1.5M)"
- "Standard (Rp 3M)"
- "Premium (custom)"
- "Bingung, konsultasi dulu"

User select "Basic" → Bot: "Basic cocok untuk sekolah/desa/UMKM
yang butuh website profil sederhana. Timeline: 3-5 minggu.
Pengin konsultasi lebih lanjut?"

Quick Replies:
- "Hubungi via WhatsApp"
- "Tanya yang lain"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

FLOW 2: Tanya Harga
User clicks → Bot: "Harga kami transparan, tanpa hidden cost:

💰 Basic: Rp 1.500.000 (20 jam kerja, 3-5 minggu)
💰 Standard: Rp 3.000.000 (35 jam kerja, 6-8 minggu)
💰 Premium: Custom (diskusi detail terlebih dahulu)

Semua paket sudah termasuk: design custom, responsive mobile,
support 1 bulan gratis.

Sesuai budget Anda?"

Quick Replies:
- "Yes, ingin lanjut"
- "Tanya lebih detail"
- "Hubungi via WhatsApp"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

FLOW 3: Bagaimana Cara Memesan?
User clicks → Bot: "Prosesnya gampang:

1️⃣ Kirim pesan ke form atau WhatsApp dengan kebutuhan Anda
2️⃣ Kami review & bikin penawaran detail + timeline
3️⃣ Anda approve, kami mulai project
4️⃣ 2x seminggu kami update progress
5️⃣ Website selesai & live!
6️⃣ Kami train tim Anda + support 1 bulan gratis

Pengin mulai? Hubungi kami! →"

Quick Replies:
- "Hubungi via WhatsApp"
- "Isi form di website"
- "Tanya yang lain"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

FLOW 4: Hubungi via WhatsApp
User clicks → Buka WhatsApp chat dengan preset message:

"Halo YB Labs! 👋 Saya [Nama], dari [Institusi/UMKM].
Saya tertarik dengan [paket/kebutuhan].
Bisa konsultasi lebih detail?"

+ Link: https://wa.me/[NOMOR]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

FALLBACK (User asks something undefined):
Bot: "Maaf, saya belum paham pertanyaan Anda.
      Untuk topik lain, hubungi kami langsung via WhatsApp
      atau isi form di website ya! 😊"

Quick Replies:
- "Hubungi via WhatsApp"
- "Kembali ke menu awal"
```

**Technical Implementation:**
- Hardcoded decision tree (JSON-based, easy to update)
- No AI/LLM (untuk reliability dan privacy)
- Error fallback: Selalu ada tombol WhatsApp

**Mobile Specific:**
- Chat window: Full screen (bukan floating overlay)
- Draggable: Disabled di mobile (save space)
- Quick replies: Wrap ke 2-3 per line
- Font size: Min 16px untuk readability

---

## 5. FITUR DUAL MODE: THE DUAL CHAMBER

### Night Lab (Mode Gelap) — Default
- **Primary Background:** Navy Deep #0A0F1A
- **Secondary Background:** Navy Lighter #161E30
- **Accent Color:** Gold #C9A96E
- **Text Foreground:** White #FFFFFF
- **Text Secondary:** Light Gray #D1D5DB
- **Border:** Subtle Gold #4A3E38

**Mood:** Sophisticated, premium, laboratory aesthetic

### Day Lab (Mode Terang) — Alternative
- **Primary Background:** White #FFFFFF
- **Secondary Background:** Light Gray #F8F9FA
- **Accent Color:** Navy #1A1A1A (dark text)
- **Text Foreground:** Dark Navy #1A1A1A
- **Text Secondary:** Medium Gray #6B7280
- **Border:** Light Gray #E5E7EB
- **Accent Highlight:** Gold #C9A96E (tetap sama untuk highlight)

**Mood:** Clean, professional, accessible untuk pengguna lebih tua

### Toggle Mechanism

**Visual Design:**
- Icon toggle di navbar: Wadah kaca (prisma) berisi icon bulan/matahari emas
- Icon berputar (rotate 180°) saat diklik (durasi 400ms)
- Label tooltip: "Switch to Day Lab" / "Switch to Night Lab"

**Implementation:**
- Toggle button: Position fixed navbar kanan
- Transisi halus: 400ms fade + hue shift
- Preference saved: localStorage key "yblabs_theme"
- System preference detection: saat first visit, deteksi prefers-color-scheme
  - Jika dark: Default Night Lab
  - Jika light: Default Day Lab
  - User bisa override kapan saja

**Code Structure:**
```javascript
// localStorage key
const THEME_KEY = 'yblabs_theme';
// Nilai: 'night-lab' atau 'day-lab'

// Deteksi preferensi sistem
function getSystemTheme() {
  if (window.matchMedia('(prefers-color-scheme: dark)').matches) {
    return 'night-lab';
  }
  return 'day-lab';
}

// Set theme (update CSS variables)
function setTheme(theme) {
  document.documentElement.setAttribute('data-theme', theme);
  localStorage.setItem(THEME_KEY, theme);
}

// On page load
function initTheme() {
  const saved = localStorage.getItem(THEME_KEY);
  const theme = saved || getSystemTheme();
  setTheme(theme);
}
```

### CSS Variables (Example)

```css
:root[data-theme="night-lab"] {
  --bg-primary: #0A0F1A;
  --bg-secondary: #161E30;
  --accent: #C9A96E;
  --text-primary: #FFFFFF;
  --text-secondary: #D1D5DB;
  --border: #4A3E38;
}

:root[data-theme="day-lab"] {
  --bg-primary: #FFFFFF;
  --bg-secondary: #F8F9FA;
  --accent: #1A1A1A;
  --text-primary: #1A1A1A;
  --text-secondary: #6B7280;
  --border: #E5E7EB;
}

/* Usage */
body {
  background-color: var(--bg-primary);
  color: var(--text-primary);
  transition: background-color 400ms, color 400ms;
}
```

### Accessibility Note

**Mengapa Dual Mode?**
- Target audience Pak Budi (45 tahun) mungkin lebih nyaman dengan mode terang
- Dark mode punya reputation "cool/modern" tapi tidak accessible untuk semua usia
- Option choice = respect untuk user preference
- Gold accent tetap di kedua mode untuk brand consistency

---

## 6. PERFORMA & TARGET METRIK

### Lighthouse Targets
- **Performance:** ≥ 90 (optimization: image, code splitting, lazy load)
- **Accessibility:** ≥ 95 (semantic HTML, contrast, focus indicator, ARIA)
- **Best Practices:** ≥ 90 (HTTPS, no console errors, library versions)
- **SEO:** ≥ 90 (meta tags, heading hierarchy, mobile-friendly)

### Conversion Funnel Metrics

```
LANGKAH 1: Landing → Explore (button click)
Target: > 60% of visitors click "Eksplorasi Laboratorium"
Meaning: Klien tertarik untuk explore lebih dalam

LANGKAH 2: Explore → Lihat Karya (navigate to portfolio)
Target: > 40% dari yang click explore, masuk halaman Karya
Meaning: Klien tertarik lihat bukti nyata

LANGKAH 3: Lihat Karya → Open Demo (click project)
Target: > 30% dari yang di halaman Karya, buka demo project
Meaning: Klien engage dengan demo interaktif

LANGKAH 4: Demo → Klik Hubungi (call-to-action)
Target: > 20% dari yang buka demo, klik "Konsultasi"
Meaning: Intent untuk contact

LANGKAH 5: Hubungi → Submit Info (form/WhatsApp)
Target: > 60% dari yang klik hubungi, submit info kontak
Meaning: Lead qualified & captured

FINAL: Visitor → Lead Conversion
Target: > 5% of total visitors = qualified leads
(Contoh: 1000 visitor → 50+ leads)
```

### Engagement Metrics
- **Bounce Rate:** < 50% (dari landing page)
- **Average Session Duration:** > 2 menit
- **Pages per Session:** ≥ 3 (landing → portfolio → kontak/layanan)
- **Return Visitor Rate:** > 15% (dalam 30 hari)

### Chatbot-Specific Metrics
- **Initiation Rate:** 15-20% of visitors open chatbot
- **Message Count:** Avg 2-3 turns per conversation
- **Helpful Rating:** > 70% click "helpful" button
- **Handoff Rate:** 30-40% dari chatbot conversation → WhatsApp

### Technical Metrics
- **Page Load Time:** < 2.5s on 4G (Slow 4G simulation)
- **Time to Interactive (TTI):** < 3.5s
- **Cumulative Layout Shift (CLS):** < 0.1
- **First Input Delay (FID):** < 100ms

### Tracking Implementation
- **Google Analytics 4:** Conversion funnel, event tracking, user journey
- **Vercel Analytics:** Real-time performance metrics
- **Sentry:** Error logging & monitoring
- **Form submission:** Tracked di Supabase, email notification

---

## 7. FALLBACK & ERROR HANDLING

### Browser & Device Compatibility

**Fallback untuk Fitur Advanced:**

| Fitur | Desktop | Mobile | Fallback |
|-------|---------|--------|----------|
| Spotlight Avatar | ✅ Aktif | ❌ Disabled | Avatar static, no mouse tracking |
| Breathing Parallax | ✅ Aktif | ❌ Disabled | Background static |
| 3D Tilt (Lanyard) | ✅ Aktif (3D perspective) | ❌ Disabled | 2D rotate saja (max 2 deg) |
| Glassmorphism | ✅ Full blur | Reduce opacity | Fallback: solid background + opacity |
| Complex Animation | ✅ 60fps target | Simplify/disable | Static state / fade-in only |
| Wadah Interaktif | ✅ Hover expand | Tap-to-expand | Touch state trigger |

### CSS Feature Detection

```javascript
// Detect CSS Grid support
if (CSS.supports('display', 'grid')) {
  // Use Grid
} else {
  // Fallback: Flexbox
}

// Detect backdrop-filter support
if (CSS.supports('backdrop-filter', 'blur(10px)')) {
  // Use glassmorphism
} else {
  // Fallback: solid background + opacity
}
```

### JavaScript Errors & Fallback

```javascript
// Try-catch untuk interactive features
try {
  // Avatar spotlight tracking
  document.addEventListener('mousemove', (e) => {
    // Spotlight logic
  });
} catch (error) {
  console.warn('Spotlight error, falling back to static avatar');
  // Avatar tetap static, no error visible to user
}

// Form submission fallback
try {
  await fetch('/api/contact', { ... });
} catch (error) {
  // If form API fails, show WhatsApp button
  showFallbackWhatsAppButton();
}
```

### Image Fallback

```html
<!-- Image dengan fallback -->
<img 
  srcset="image-400w.webp 400w, image-800w.webp 800w" 
  src="image-800w.jpg" 
  alt="Deskripsi gambar untuk akses"
  loading="lazy"
/>

<!-- Jika gagal load -->
<div class="image-placeholder" style="background: var(--bg-secondary);">
  <p>Gambar sedang dimuat...</p>
</div>
```

### Form Validation & Error Messages

```
FIELD VALIDATION:
Nama: Required, min 2 chars
Email: Required, valid format (regex check)
Pesan: Required, min 10 chars
Paket: Optional (dropdown default: "Belum tahu")

ERROR MESSAGE (Bahasa Indonesia):
- "Nama tidak boleh kosong"
- "Email tidak valid. Format: nama@email.com"
- "Pesan minimal 10 karakter"

SUCCESS MESSAGE:
- "Pesan berhasil dikirim! Kami akan merespons dalam 24 jam."

SUBMIT ERROR (Network):
- "Gagal mengirim. Cek koneksi internet Anda. Coba lagi atau hubungi via WhatsApp."
```

### Chatbot Error Handling

```
CHATBOT ERROR SCENARIO 1: Decision tree undefined
User: "Apa itu blockchain?"
Bot: "Maaf, saya belum mengerti pertanyaan itu.
     Hubungi kami langsung via WhatsApp untuk diskusi detail."
Quick reply: "Hubungi via WhatsApp"

CHATBOT ERROR SCENARIO 2: Network disconnect
Bot: "Koneksi terputus. Coba refresh halaman atau
     hubungi kami langsung via WhatsApp ya!"
Quick reply: "Hubungi via WhatsApp"

CHATBOT ERROR SCENARIO 3: API timeout
Bot: "Ada gangguan teknis. Hubungi kami langsung!"
Quick reply: "Hubungi via WhatsApp" + phone icon button
```

### Loading States

```
PAGE LOAD:
- Skeleton loading (tidak blank screen)
- Progress bar 0-100% dengan smooth animation
- Estimated time: "Memuat... ~2 detik"

IMAGE LOAD:
- Placeholder gradient/blur (LQIP - Low Quality Image Placeholder)
- Fade-in saat fully loaded
- Alt text selalu visible

FORM SUBMISSION:
- Button loading state: "Mengirim..."
- Disable button (prevent double-submit)
- Spinner animation

CHATBOT LOAD:
- Avatar fade-in gentle (opacity 0 → 1)
- Message delay 500ms (feel natural)
- Typing indicator (dot animation)
```

### Offline Support (Service Worker)

```javascript
// Cache strategy: Cache first, fallback to network
const CACHE_NAME = 'yblabs-v1';
const ASSETS_TO_CACHE = [
  '/',
  '/index.html',
  '/css/main.css',
  '/js/main.js',
  '/fonts/...',
  '/images/avatar.webp'
];

// On offline
self.addEventListener('fetch', (e) => {
  e.respondWith(
    caches.match(e.request).then((response) => {
      return response || fetch(e.request);
    }).catch(() => {
      // Return offline page / cached content
      return caches.match('/offline.html');
    })
  );
});

// Offline page content
// "Sepertinya Anda sedang offline. Konten sebelumnya masih bisa dilihat.
//  Untuk mengirim pesan atau chat, tunggu koneksi kembali."
```

---

## 8. AKSESIBILITAS & DUKUNGAN PERANGKAT

### WCAG 2.1 AA Compliance

**Color Contrast Minimum:**
- Body text: 4.5:1 (normal text)
- Large text (18px+ bold): 3:1
- Non-text elements (border, icon): 3:1
- Example: White #FFFFFF on Navy #0A0F1A = 16.5:1 ✅

**Font Size & Readability:**
- Minimum body text: 16px
- Minimum caption: 12px
- Line-height: 1.5-1.6 (relaxed spacing)
- Letter-spacing: Normal (0)
- Maximum line length: 80 chars (untuk readability)

**Semantic HTML Structure:**
```html
<!-- Correct -->
<main>
  <h1>Website Title</h1>
  <section>
    <h2>Section Title</h2>
    <p>Content...</p>
  </section>
  <aside role="complementary">
    <h3>Related</h3>
  </aside>
</main>

<!-- Incorrect (jangan gunakan) -->
<div class="main">
  <div class="h1">Title</div>
  <div class="section"></div>
</div>
```

**Focus Indicators:**
- Keyboard focus: Visible ring (outline-offset 2px, outline-width 2px)
- Focus color: Gold accent (#C9A96E)
- All interactive elements: Focusable via Tab key

**ARIA Labels:**
```html
<!-- Icon button -->
<button aria-label="Toggle theme mode">
  <svg><!-- icon --></svg>
</button>

<!-- Form group -->
<div role="group" aria-labelledby="name-label">
  <label id="name-label">Nama Anda</label>
  <input type="text" aria-required="true" />
</div>

<!-- Landmark -->
<nav role="navigation" aria-label="Main navigation">
  <a href="#home">Home</a>
  ...
</nav>
```

### Mobile Optimization

**Touch Targets:**
- Minimum size: 44x44 pixels (thumb-friendly)
- Padding: 12px minimum around interactive elements
- Example: Button 44x44px, input field height 44px

**Mobile-First Approach:**
- Single column layout (tidak multi-column di mobile)
- Menu hamburger (< 1024px width)
- Touch states (active/focus, tidak hover)
- Full-width modals (jangan overlay popup)

**Animation Reduction:**
- Mobile: 50% animation duration (faster on slower devices)
- Parallax: Disabled (battery drain)
- 3D effects: Simplified to 2D

**Viewport & Responsive:**
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, 
      maximum-scale=5.0, user-scalable=yes" />
<!-- Allow user zoom -->
```

### Browser Support

**Desktop Browsers (Last 2 versions):**
- Chrome/Chromium 121+
- Firefox 121+
- Safari 17+
- Edge 121+

**Mobile OS:**
- iOS: 12+ (Safari, Chrome)
- Android: 6+ (Chrome, Firefox, Samsung Internet)

**Feature Detection:**
- ES6 JavaScript: Supported on all target browsers
- CSS Grid: Fallback to Flexbox
- Backdrop-filter: Fallback to solid bg
- Service Worker: Graceful fallback if not supported

---

## 9. PANTANGAN (DO NOT)

### Hard Selling & Aggressive Marketing
- ❌ Kata "Murah", "Promo", "Diskon"
- ❌ Urgensi palsu ("Slot terbatas!", "Hanya hari ini!")
- ❌ Kata-kata sensasi ("Revolusioner!", "Terbaik di kelasnya!")
- ❌ Testimonial palsu (fake review dengan foto stok)
- ❌ Tombol "Beli Sekarang" yang besar & merah
- ❌ Pop-up interrupt saat halaman load
- ❌ Auto-play video atau audio

### Technical Issues
- ❌ Placeholder text Latin (Lorem Ipsum)
- ❌ Broken links (404 errors)
- ❌ Gambar missing / alt text kosong
- ❌ Animasi tergesa (durasi < 100ms)
- ❌ Responsif buruk di mobile
- ❌ Font terlalu kecil (< 16px body)
- ❌ Contrast rendah (< 4.5:1)

### Copy & Content
- ❌ Istilah teknis tanpa penjelasan ("Multi-tenant SaaS architecture")
- ❌ Nada "corporate speak" (formal berlebihan)
- ❌ Jargon marketing ("Synergy", "Leverage", "Disruptive")
- ❌ Warna teks yang sulit dibaca (kuning di putih, cyan di abu)
- ❌ Semua HURUF BESAR (hard to read)
- ❌ Animated text yang bergerak terus (distraction)

### Design & UX
- ❌ Terlalu banyak warna (rainbow palette)
- ❌ Animation yang berlebihan (parallax everywhere)
- ❌ Sticky header yang menyembunyikan content
- ❌ Infinite scroll (user tidak bisa ke footer)
- ❌ Auto-scroll (tangkap fokus dari user)
- ❌ Sound/music auto-play

---

## 10. TIMELINE & ROADMAP

### Phase 1: Setup & Foundation (Week 1)
- [ ] Initialize project (GitHub, npm, Vercel)
- [ ] Setup base layout & navigation
- [ ] Setup CSS variables (colors, typography)
- [ ] Create reusable components (Button, Card, Form)
- [ ] Setup Google Analytics & Vercel Analytics

### Phase 2: Core Pages (Week 2-3)
- [ ] Beranda (Hero section dengan Spotlight, 3 Kartu Target)
- [ ] Tentang Saya (Lanyard ID, Profil card glassmorphism)
- [ ] Skill (The Arsenal — rak laboratorium dengan wadah)
- [ ] Layanan (The Synthesis Protocol + 3 Pod Paket)

### Phase 3: Interactive Features (Week 3-4)
- [ ] Karya (The Archive — slot arsip dengan demo)
- [ ] Kontak (Form + Kartu ID + WhatsApp button)
- [ ] Chatbot (Lab Assistant dengan decision tree)
- [ ] Dual Mode Toggle (Night Lab / Day Lab)

### Phase 4: Polish & Optimization (Week 4)
- [ ] Demo Interaktif (The Componentarium)
- [ ] Studio (The Backstage Lab — process transparency)
- [ ] Performance optimization (Lighthouse ≥ 90)
- [ ] Accessibility testing (WCAG 2.1 AA)
- [ ] Mobile testing (real devices)

### Phase 5: Launch & Monitoring (Week 5)
- [ ] Final QA & bug fixes
- [ ] Deploy to production
- [ ] Monitor analytics & errors
- [ ] Gather early feedback
- [ ] Iterate improvements

---

## 11. SUCCESS CRITERIA

Website dianggap **sukses** jika:

✅ **Functional:**
- Semua halaman load tanpa error
- Interaktif bekerja (hover, click, form submit)
- Responsif di semua breakpoint (360px - 1440px)
- Dual mode toggle bekerja & preference tersimpan

✅ **Performance:**
- Lighthouse Performance ≥ 90
- Load time < 2.5s on 4G
- Bounce rate < 50%
- Session duration > 2 menit

✅ **Conversion:**
- Landing → Explore > 60%
- Explore → Portfolio > 40%
- Portfolio → Contact > 20%
- Contact → Lead > 60%
- **Final: Visitor → Lead > 5%**

✅ **Accessibility:**
- WCAG 2.1 AA compliance
- Color contrast ≥ 4.5:1
- Focus indicators visible
- Semantic HTML structure

✅ **User Feedback:**
- Clarity: "Website mudah dimengerti"
- Professionalism: "Terlihat profesional dan terpercaya"
- Engagement: "Saya ingin explore lebih lanjut"
- Navigation: "Mudah menemukan informasi yang dicari"

---

## 12. PERTANYAAN & ESCALATION

**Jika ada pertanyaan teknis selama BUILD:**
1. Refer ke brief section yang relevan
2. Jika tidak ada di brief, diskusi dengan team lead
3. Document decision di CHANGELOG untuk future reference

**Jika ada perubahan scope:**
1. Update brief version number
2. Document perubahan di section "Updates"
3. Inform semua stakeholder

---

**Version:** 1.0  
**Status:** ✅ Ready for Execution  
**Last Updated:** 2026-05-29

---

**End of Document**
```

---