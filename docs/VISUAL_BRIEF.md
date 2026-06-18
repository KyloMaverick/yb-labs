Baik, Panglima! Maafkan saya. Ini dia, file yang Anda minta. Bukan ringkasan, bukan setengah-setengah. Ini adalah **dokumen `VISUAL_BRIEF.md` lengkap**, hasil sintesis antara rancangan Jenderal Claude dan visi YB Labs yang sudah kita perjuangkan bersama.

Silakan salin seluruh isi di bawah ini dan simpan sebagai `VISUAL_BRIEF.md` di folder proyek Anda.

```markdown
# 🎨 VISUAL_BRIEF.md — YB Labs Portfolio Website

**Version:** 2.0 (Final)
**Status:** Ready for Execution
**Paired with:** BRIEF.md v1.0 Final

---

## 1. DNA DESAIN: LUXURY MINIMALISM

### Filosofi Inti
Mewah bukan karena banyak hiasan, tapi karena presisi dan ruang kosong. Setiap elemen punya tujuan strategis. Tidak ada yang ditempel "biar rame". Kesan yang dibangun: Laboratorium digital yang tenang, presisi, eksklusif, dan dapat dipercaya.

### Prinsip Utama Eksekusi

**White Space Agresif**
- Padding dan margin longgar di setiap section
- Section vertical padding: 80px (mobile) hingga 120px (desktop)
- Jangan takut untuk meninggalkan area kosong—ini menunjukkan kepercayaan diri

**Kontras Terukur**
- Navy pekat (#0A0F1A) vs Emas metalik (#C9A96E)
- Tidak lebih dari 3 warna dominan per halaman
- Setiap warna memiliki fungsi psikologis yang jelas

**Gerakan Halus (Breathing Motion)**
- Semua animasi harus terasa "bernapas", bukan "meloncat"
- Duration default: 300ms untuk state changes, 150ms untuk toggle mode
- Easing: `cubic-bezier(0.4, 0, 0.2, 1)` untuk smoothness yang konsisten

**Progressive Enhancement**
- Desktop: Full effects (spotlight, parallax, 3D)
- Tablet: Simplified (no 3D, reduce parallax intensity)
- Mobile: Fallback essentials (static assets, subtle hover)
- Fallback harus sudah tested sebelum feature diproduksi

---

## 2. PALET WARNA: THE DUAL CHAMBER

### Night Lab (Mode Default)

| Peran | Kode Hex | RGB | Penggunaan |
|-------|----------|-----|-----------|
| Background Utama | `#0A0F1A` | rgb(10, 15, 26) | Body, Hero, Section background utama |
| Background Sekunder | `#131C2E` | rgb(19, 28, 46) | Kartu, Panel, Navbar saat scroll |
| Teks Utama | `#FFFFFF` | rgb(255, 255, 255) | Judul, Paragraf utama, CTA text |
| Teks Sekunder | `#94A3B8` | rgb(148, 163, 184) | Caption, Label, Meta info, Secondary text |
| Aksen Emas | `#C9A96E` | rgb(201, 169, 110) | Tombol primary, Garis dekorasi, Ikon, Highlight, Border aktif |
| Border Default | `rgba(201,169,110,0.2)` | — | Pembatas kartu, Input default, Divider |
| Border Aktif | `rgba(201,169,110,0.6)` | — | Border saat hover, fokus, atau active state |
| Shadow Level 1 | `0px 10px 30px -10px rgba(0,0,0,0.3)` | — | Elevasi kartu di rest state |
| Shadow Level 2 | `0px 25px 50px -12px rgba(0,0,0,0.4)` | — | Elevasi kartu saat hover atau active |
| Glow Effect | `0px 0px 20px rgba(201,169,110,0.25)` | — | Spotlight, accent glow, hover emphasis |

### Day Lab (Mode Terang)

| Peran | Kode Hex | RGB | Penggunaan |
|-------|----------|-----|-----------|
| Background Utama | `#FFFFFF` | rgb(255, 255, 255) | Body, Hero, Section background utama |
| Background Sekunder | `#F8F9FA` | rgb(248, 249, 250) | Kartu, Panel, Navbar saat scroll |
| Teks Utama | `#0A0F1A` | rgb(10, 15, 26) | Judul, Paragraf utama, CTA text |
| Teks Sekunder | `#475569` | rgb(71, 85, 105) | Caption, Label, Meta info, Secondary text |
| Aksen Emas | `#C9A96E` | rgb(201, 169, 110) | Tombol primary, Garis dekorasi, Ikon (TETAP SAMA) |
| Border Default | `rgba(10,15,26,0.1)` | — | Pembatas kartu, Input default, Divider |
| Border Aktif | `rgba(201,169,110,0.6)` | — | Border saat hover, fokus, atau active state |
| Shadow Level 1 | `0px 10px 30px -10px rgba(0,0,0,0.08)` | — | Elevasi kartu di rest state (subtle) |
| Shadow Level 2 | `0px 25px 50px -12px rgba(0,0,0,0.12)` | — | Elevasi kartu saat hover atau active |
| Glow Effect | `0px 0px 20px rgba(201,169,110,0.2)` | — | Spotlight, accent glow, hover emphasis |

### Mode Toggle Mechanism

**Visual Design:**
- Icon toggle di navbar kanan: Lingkaran kaca dengan ikon bulan/matahari berwarna emas
- Icon berrotasi 180° saat diklik (duration: 150ms)
- Label tooltip: "Switch to Day Lab" / "Switch to Night Lab"

**Technical Implementation:**
```
localStorage key: "yblabs_theme"
Nilai: "night-lab" atau "day-lab"
Default: Deteksi prefers-color-scheme (dark → night-lab, light → day-lab)
Transisi warna: 150ms cubic-bezier(0.4, 0, 0.2, 1)
CSS Variable: Use :root[data-theme="night-lab"] dan :root[data-theme="day-lab"]
```

---

## 3. TIPOGRAFI

### Font Families
- **Heading Font:** Cormorant Garamond (Google Fonts) — Editorial luxury feel, brand identity
- **Body Font:** Inter (Google Fonts) — Clean, highly readable, accessible

### Hierarchy & Sizing

| Peran | Font | Weight | Desktop Size | Mobile Size | Line Height | Letter Spacing | Catatan |
|-------|------|--------|---|---|---|---|---|
| Heading 1 (Hero) | Cormorant Garamond | 600 | `clamp(2.5rem, 5vw, 4rem)` | `clamp(1.75rem, 5vw, 2.5rem)` | 1.1 | Normal | Huruf kapital di awal kata (Title Case) |
| Heading 2 (Section) | Cormorant Garamond | 500 | `clamp(2rem, 4vw, 3rem)` | `clamp(1.5rem, 4vw, 2rem)` | 1.2 | Normal | Title Case |
| Heading 3 (Card) | Inter | 600 | `1.25rem` | `1.125rem` | 1.3 | Normal | Semua caps jika label |
| Body (Paragraph) | Inter | 400 | `16px` | `16px` | 1.6 | Normal | Minimum 16px untuk readability |
| Caption/Label | Inter | 500 | `0.875rem` | `0.875rem` | 1.5 | `0.05em` | Uppercase untuk label |
| Navigation Link | Inter | 500 | `0.9rem` | `0.875rem` | 1.5 | Normal | Hover: Emas, active: underline |
| Button Text | Inter | 600 | `1rem` | `0.9375rem` | 1.5 | Normal | Center aligned, semua caps optional |
| Form Input | Inter | 400 | `1rem` | `16px` | 1.5 | Normal | Min 16px untuk avoid mobile zoom |

### Loading Strategy
- Use `display: swap` untuk Google Fonts (fallback system font saat loading)
- Preload Cormorant Garamond di `<head>` (luxury font untuk hero)
- Preload Inter di `<head>` (body font critical)
- Font file optimization: Woff2 format, subset Latin + Extended Latin

---

## 4. ATURAN VISUAL KETAT (DESIGN TOKENS)

### Shadow System (Elevasi & Depth)

**Night Lab (Dark mode):**
```
Level 1 (Card rest): 0px 10px 30px -10px rgba(0,0,0,0.3)
Level 2 (Card hover): 0px 25px 50px -12px rgba(0,0,0,0.4)
Level 3 (Modal/Spotlight): 0px 0px 40px rgba(201,169,110,0.25)
```

**Day Lab (Light mode):**
```
Level 1 (Card rest): 0px 10px 30px -10px rgba(0,0,0,0.08)
Level 2 (Card hover): 0px 25px 50px -12px rgba(0,0,0,0.12)
Level 3 (Modal/Spotlight): 0px 0px 40px rgba(201,169,110,0.2)
```

**Usage Pattern:**
- Card di rest state → Level 1
- Card saat hover → transition ke Level 2 (300ms)
- Modal/elevated panel → Level 3 (permanent)

### Border Radius System

```
Button: 12px
Kartu & Panel: 16px
Input Field: 8px (untuk garis bawah style, radius minimal)
Avatar / Lingkaran: 50% (perfect circle) atau 16px (kotak dengan curve)
Checkbox/Radio: 4px
Modal: 20px (untuk soft appearance)
```

### Border Style & Dekorasi

**Default Border:**
```
Day Lab: 1px solid rgba(10,15,26,0.1)
Night Lab: 1px solid rgba(201,169,110,0.2)
```

**Hover/Focus/Active Border:**
```
Day Lab: 1px solid rgba(201,169,110,0.6)
Night Lab: 1px solid rgba(201,169,110,0.6)
```

**Glow Effect (Emphasis):**
```
box-shadow: 0px 0px 20px rgba(201,169,110,0.3)
Digunakan untuk: Spotlight, accent highlight, card hover glow
Transisi: 300ms smooth
```

### Transisi & Animasi Global

**Duration Rules:**
```
State change (hover, focus): 300ms
Mode toggle (dark/light): 150ms (fast, responsive)
Page entrance (fade-in): 400-600ms (slower, deliberate)
Loading animation: 0.8s (draw), 0.4s (exit) = 1.2s total
Tooltip/popover: 150-200ms (quick feedback)
```

**Easing Function:**
```
Global easing: cubic-bezier(0.4, 0, 0.2, 1)
Named: ease-in-out atau expo-out feel
Pattern: Smooth acceleration, smooth deceleration
```

**CSS Rule (Global):**
```css
* {
  transition: color 300ms cubic-bezier(0.4, 0, 0.2, 1),
              background-color 300ms cubic-bezier(0.4, 0, 0.2, 1),
              border-color 300ms cubic-bezier(0.4, 0, 0.2, 1),
              box-shadow 300ms cubic-bezier(0.4, 0, 0.2, 1),
              transform 300ms cubic-bezier(0.4, 0, 0.2, 1);
}

/* Mode toggle exception: faster */
:root[data-transitioning] {
  transition: background-color 150ms, color 150ms, border-color 150ms !important;
}
```

### Glassmorphism (Wadah Kaca)

**Night Lab:**
```css
.glass-card {
  background: rgba(19, 28, 46, 0.5);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(201, 169, 110, 0.2);
  
  @supports not (backdrop-filter: blur(12px)) {
    background: rgba(19, 28, 46, 0.8);
    border: 1px solid rgba(201, 169, 110, 0.3);
  }
}
```

**Day Lab:**
```css
.glass-card {
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(10, 15, 26, 0.1);
  
  @supports not (backdrop-filter: blur(12px)) {
    background: rgba(248, 249, 250, 0.9);
    border: 1px solid rgba(10, 15, 26, 0.15);
  }
}
```

**Browser Support Fallback:**
- Chrome/Edge 76+: Full support
- Firefox 103+: Full support
- Safari 9+: Full support
- Fallback: Use solid background dengan opacity (tidak blur, tapi tetap readable)

---

## 5. SPESIFIKASI KOMPONEN UI GLOBAL

### Tombol (Button Component)

#### Primary (CTA - Call To Action)
```
Background: #C9A96E (Emas)
Teks: #0A0F1A (Navy, Night Lab) / #0A0F1A (Navy, Day Lab)
Font: Inter, 600, 1rem
Padding: 12px 24px
Border Radius: 12px
Border: None
Box Shadow: Level 1 default, Level 2 on hover
Hover State: brightness(1.1), shadow upgrade, transform: translateY(-2px)
Active State: brightness(0.95), shadow reduce, transform: translateY(0)
Focus State: outline: 2px solid rgba(201,169,110,0.4), outline-offset: 2px
Disabled State: opacity: 0.5, cursor: not-allowed
Transisi: 300ms
```

#### Secondary (Outline)
```
Background: Transparan
Border: 1px solid #C9A96E
Teks: #C9A96E (Night Lab) / #C9A96E (Day Lab)
Font: Inter, 600, 1rem
Padding: 12px 24px
Border Radius: 12px
Hover State: background: #C9A96E, teks: #0A0F1A, shadow: Level 1
Active State: background: rgba(201,169,110,0.9), shadow: Level 2
Focus State: outline: 2px solid rgba(201,169,110,0.4)
Transisi: 300ms
```

#### Ghost (Navigation/Minimal)
```
Background: Transparan
Border: None
Teks: Teks utama (Night/Day)
Font: Inter, 500, 0.9rem
Padding: 8px 16px
Border Radius: 8px
Hover State: Teks #C9A96E, background: rgba(201,169,110,0.1)
Focus State: outline: 2px solid rgba(201,169,110,0.4)
Transisi: 300ms
```

#### Loading State (All Buttons)
```
Show spinner atau text: "Mengirim..."
Disable click interaction
Opacity: 0.8
Cursor: wait
Duration: Spinner 1s infinite
```

### Input Field (Form)

```
Default State:
- Background: Transparan
- Border: None, border-bottom 1px solid rgba(201,169,110,0.4) (Night) / rgba(201,169,110,0.5) (Day)
- Teks: Teks utama, Font Inter 1rem
- Placeholder: Teks sekunder, opacity 0.6
- Padding: 12px 0 (vertical only, garis bawah style)
- Font: Inter, 400, 1rem

Focus State:
- Border-bottom: 2px solid #C9A96E
- Box Shadow: 0 2px 0 rgba(201,169,110,0.3) (bottom glow)
- Background: Tetap transparan atau very subtle wash (opacity 0.02)
- Color: Teks utama

Error State:
- Border-bottom: 2px solid #EF4444 (red, jika ada error)
- Error message di bawah input: Inter 0.875rem, warna red, margin-top: 4px
- Pesan: Bahasa Indonesia, clear & actionable

Disabled State:
- Opacity: 0.5
- Cursor: not-allowed
- Border-bottom: 1px dotted rgba(201,169,110,0.2)

Mobile Specific:
- Font size: Min 16px (prevent auto-zoom pada iOS)
- Tap target: Height min 44px
- Touch feedback: Background wash opacity 0.05 pada tap
```

### Kartu (Card Component)

```
Base Style:
- Background: Glass (sesuai mode, see section 4 glassmorphism)
- Border: 1px solid rgba(201,169,110,0.2)
- Border Radius: 16px
- Padding: 24px (mobile) hingga 32px (desktop)
- Box Shadow: Level 1

Hover State:
- Transform: translateY(-5px)
- Border: 1px solid rgba(201,169,110,0.6)
- Box Shadow: Level 2
- Glow: 0px 0px 20px rgba(201,169,110,0.3)
- Transisi: 300ms

Mobile Specific:
- Padding: 16px (reduce untuk screen kecil)
- Hover: Mobile tidak punya hover. Use active state on tap:
  - Tap: Opacity 0.9, transform: scale(0.98)
  - Release: Snap back to normal dengan spring physics (stiffness: 150, damping: 15)
- Touch target: Min 44px height/width
```

---

## 6. DESAIN PER HALAMAN

### 6.1 Loading Screen — "The Signature"

**Tujuan:** Transisi elegan dari blank page ke website yang fully loaded. Showcase brand identity YB Labs.

**Visual Design:**

```
Background: #0A0F1A (Navy gelap, penuh viewport)
Animasi Utama: SVG path dengan teks "yb labs" hand-drawn style
  - Stroke color: #C9A96E (Emas)
  - Stroke width: 2px
  - Stroke-dasharray animation: Draw effect
  - Durasi: 0.8 detik

Efek Sekunder: Subtle particle atau dot animation di background (optional)
  - Banyak: 5-10 partikel saja
  - Color: Emas (opacity 0.2)
  - Movement: Slow drift, smooth

Transisi Keluar:
  - Content fade-in di belakang loading screen (dimulai di detik 0.6)
  - Loading screen opacity 1 → 0 (0.4s)
  - Total durasi: 1.2 detik (0.8s draw + 0.4s fade out)

Hasil Akhir: SVG teks "yb labs" mengecil dan landing di navbar logo position (top-left)
```

**Mobile Fallback:**
- Same animation, tapi:
  - Screen size smaller → logo end position adjust untuk navbar
  - Stroke width: tetap 2px
  - Particle effect: disable (save performance)

**Performance Optimization:**
- SVG path optimized (tidak complex path)
- Animation: CSS/SVG native (bukan JavaScript-heavy)
- No images, pure SVG + CSS
- Estimated file size: < 5KB

**Accessibility:**
- ARIA: `aria-label="Loading page"`
- No interaction during loading
- Fallback text: Hidden (display: none) tetapi present di DOM

---

### 6.2 Navbar

**Tujuan:** Navigation sticky dan theme toggle tanpa menggangu content.

**Base Style:**

```
Height: 64px (h-16)
Position: sticky top-0, z-index: 40
Background (transparent di atas hero): transparent
Border-bottom: none
Padding: 0 24px

Saat scroll (setelah hero):
- Background: rgba(10,15,26,0.8) (Night) / rgba(255,255,255,0.8) (Day)
- Backdrop-filter: blur(12px)
- Border-bottom: 1px solid rgba(201,169,110,0.2)
- Box-shadow: Level 1
```

**Content Layout:**

```
Flex: justify-between, items-center

LEFT SIDE:
- Logo "yb labs" (Cormorant Garamond, 1.25rem, 700 weight)
- atau SVG yang result dari loading screen animation
- Color: #C9A96E (Emas)

MIDDLE (Desktop only, hide on mobile < 768px):
- Navigation Links: About, The Lab, Works, Pricing, Contact
- Link spacing: 32px
- Font: Inter, 0.9rem, 500
- Hover: Teks color #C9A96E
- Active: Border-bottom 2px #C9A96E

RIGHT SIDE:
- Mode toggle button (lingkaran kaca dengan icon bulan/matahari)
- Button size: 44px × 44px (touch target)
- Icon color: #C9A96E
- Animation: rotate 180° saat click (150ms)
- Tooltip: "Switch to Day Lab" atau "Switch to Night Lab"

Mobile (< 768px):
- HIDE middle links
- Show hamburger menu icon (Lucide Menu)
- Menu trigger: Slide-over/drawer dari kanan
```

**Drawer Menu (Mobile):**

```
Position: Fixed right-0 top-0, z-index: 50
Width: 280px atau 100% - 60px (flexible)
Height: 100vh
Background: Glass (see section 4)
Animation: slideIn dari right (300ms)

Content:
- Close button (X icon, top-right)
- Navigation links (full-width, stacked vertical)
- Link padding: 16px 24px
- Link text: 1rem, 500
- Link hover: background rgba(201,169,110,0.1), text #C9A96E
- Divider antara sections (1px border)

Backdrop overlay:
- Position: Fixed, full viewport
- Background: rgba(0,0,0,0.5)
- Backdrop-filter: blur(4px)
- Click to close
```

**Responsive Breakpoints:**

```
Desktop (> 1024px): Full navbar, middle links visible, hamburger hidden
Tablet (768 - 1023px): Hamburger menu visible, middle links hidden, logo visible
Mobile (< 768px): Hamburger menu visible, hide middle links entirely, logo visible
```

---

### 6.3 Beranda (Home / Hero)

**Tujuan:** First impression yang powerful dan engaging. Tunjukkan profesionalitas tanpa hard selling.

**Layout:**

```
Full viewport height (100vh)
Flex container: space-between, items-center
Padding: 80px 24px (mobile) hingga 120px 60px (desktop)
Gap: 60px di antara content dan avatar

LEFT SECTION (60% desktop, 100% mobile):
- Headline: "Engineering the Present. Archiving the Future." (Cormorant, 3.5rem desktop / 2.5rem mobile)
- Sub-headline: "Merancang website profesional untuk sekolah, balai desa, dan UMKM..." (Inter, 1.125rem, teks sekunder)
- CTA button: "Eksplorasi Laboratorium →" (Primary button style)
- Margin antara heading dan CTA: 40px

RIGHT SECTION (40% desktop, hidden mobile):
- Avatar YB Labs (circular, 300px × 300px desktop)
```

**Avatar Interaktif (Desktop):**

```
Base Style:
- Shape: Circular (border-radius: 50%)
- Size: 300px × 300px
- Border: 2px solid rgba(201,169,110,0.4)
- Default state: Grayscale filter, brightness 85%, slightly dimmed

Spotlight Effect:
- Radial gradient emas mengikuti posisi kursor
- Gradient: dari emas (opacity 0.8) di center ke transparent di edge
- Radius: ~150px
- Update rate: 60fps max (throttle mousemove event ke 16ms)
- Only color area di bawah spotlight yang berubah dari grayscale ke full color
- Area lain tetap grayscale (create focused effect)

Breathing Parallax:
- Background subtle movement mengikuti kursor (max offset: 10px)
- Smooth, tidak jerky
- Durasi transisi: 200ms

Hover State:
- Avatar scale 1.05
- Border glow: 0px 0px 30px rgba(201,169,110,0.4)
```

**Avatar Fallback (Mobile & Graceful Degradation):**

```
Mobile (< 1024px):
- DISABLE spotlight effect
- DISABLE breathing parallax
- Avatar: Static, full color (tidak grayscale)
- Border: 2px solid rgba(201,169,110,0.3)
- Add subtle glow on load: Animation fade-in 0.8s

Browser tidak support mousemove tracking:
- Avatar tetap static
- Warna: Full color
- Border: Static
- Glow: Static subtle glow dengan CSS animation
```

**Responsive Breakpoints:**

```
Desktop (> 1024px): 
- Split layout (60/40), avatar visible, spotlight + parallax active

Tablet (768-1023px):
- Split layout (50/50), avatar smaller (250px)
- Spotlight + parallax active tapi reduced intensity
- Avatar pada right side

Mobile (< 768px):
- Single column stack
- Avatar full-width (250px, centered, below text)
- Text centered
- Spotlight + parallax disabled
- Avatar static dengan glow on load
```

**CTA Button:**

```
Text: "Eksplorasi Laboratorium →"
Style: Primary button
Action: Smooth scroll ke section "Skill" atau "Karya" (TBD di BRIEF.md section interaction)
Icon arrow: Animasi slide-right on hover (2px movement, 300ms)
```

---

### 6.4 Tentang Saya (About)

**Tujuan:** Personal trust building melalui cerita, nilai, dan tools yang digunakan.

**Layout:**

```
Desktop (> 1024px): Split 40/60 (Lanyard left, profil right)
Tablet (768-1023px): Split 35/65
Mobile (< 768px): Stack vertikal (Lanyard atas, profil bawah, full-width)
Section padding: 80px 24px hingga 120px 60px
Gap antara kolom: 60px
```

**LEFT COLUMN: Lanyard ID**

```
Visual: Tali lanyard navy dengan elemen emas
Kartu ID:
- Size: 180px width, 240px height
- Background: #FFFFFF (selalu putih untuk authenticity)
- Border: 2px solid #C9A96E
- Border-radius: 8px
- Padding: 16px
- Foto (top): Circular, 80px diameter, border 2px gold
- Teks (bottom): "YB LABS", nama, title, date issued
- Font: Inter, 12px untuk text, 14px untuk nama

Interactive (Desktop):
- Base: Rotation 0deg
- Hover: Rotate max 3 derajat (perspective terbatas, bukan 3D full)
- Drag fallback: Jika user try to drag, show subtle spring physics (stiffness 150, damping 15)
- Durasi return-to-center: 400ms
- Glow on hover: 0px 0px 20px rgba(201,169,110,0.2)

Mobile Fallback:
- DISABLE rotation
- Static kartu ID
- Tap to flip animation (alternative interaction):
  - Flip animation: rotateY(180deg) 0.6s
  - Show back side: QR code atau contact info
  - Tap lagi untuk flip back
```

**RIGHT COLUMN: Profil Card**

```
Card Style: Glass (see section 4 glassmorphism)
Padding: 32px
Content:
- Heading: "Tentang Saya" (Cormorant, 2rem)
- Bio paragraf: 3 paragraf (dari BRIEF.md, formatted dengan clear spacing)
  - Paragraph spacing: 16px
  - Line-height: 1.6
  - Font: Inter, 1rem
- Values pills: 3 items, arranged horizontal (atau stack di mobile)
  - "Jujur", "Dampak", "Sustainability"
  - Pill style: Rounded pill, border emas, text emas, background transparent
  - Hover: background rgba(201,169,110,0.1)

Scroll reveal animation:
- Entrance: fade-in + slideUp dari bawah 30px (duration 0.6s)
- Stagger pills: delay antara each 0.1s
```

**Responsive Breakpoints:**

```
Desktop: 40/60 split, lanyard left sticky saat scroll, profil right flowing
Tablet: 35/65 split, lanyard smaller
Mobile: Stack, full-width, both elements centered
```

---

### 6.5 Skill — "The Lab Rack"

**Tujuan:** Menunjukkan kompetensi teknis melalui metafora visual "rak laboratorium dengan spesimen kaca".

**Layout:**

```
Background: #0A0F1A (Night) / #F8F9FA (Day) dengan subtle gradient
Section padding: 80-120px
Container: max-width 1280px, centered
Grid: Responsive (see below)
Gap: 24px
```

**Visual Metaphor: Rak Laboratorium**

```
Background: Visual wooden rack dengan texture dan emas accent
Atau: Clean modern rak dengan glass containers, minimalist aesthetic
Tidak perlu complex 3D — dapat dilakukan dengan CSS background pattern + SVG

Grid Container: Flex atau CSS Grid untuk arrange wadah
Setiap wadah: "Spesimen jar" (silinder kaca transparan)
```

**Spesimen Jar (Skill Card)**

```
Shape: Cylinder glass jar dengan tutup emas (atau simple rounded rectangle)
Size: Responsive (150px mobile, 200px desktop)
Background: Glass dengan slight opacity
Border: 1px solid rgba(201,169,110,0.2)
Border-radius: 16px atas, 16px bawah

Content (di dalam jar):
- Skill logo / icon (48px, centered)
- Skill name (text di bawah icon)
- Font: Inter, 14px, 600

Interactive (Desktop):
- Hover: Scale 1.05, border glow, shadow upgrade
- Tooltip: Show proficiency level
- Click: Buka detail panel (lihat di bawah)

Mobile Fallback:
- Tap to expand (accordion style)
- No scale, use opacity shift
- Touch target: Min 44px
```

**Detail Panel (On Click/Tap)**

```
Position: Slide-down dari jar card, atau modal
Background: Glass
Content:
- Skill name (Cormorant, 1.5rem)
- Proficiency: "Advanced" / "Intermediate" (dengan visual bar)
- Description: 2-3 baris (Inter, 1rem)
- Related tools: Tags atau chip dengan tools lain yg related
- Example project: Link ke project di halaman Karya (if applicable)

Close: Click outside, X button, atau Escape key
Animation: Slide-down 300ms, fade-in
```

**Skill Categories (From BRIEF.md):**

```
FRONTEND: HTML/CSS, JavaScript/TypeScript, React/Next.js, Tailwind CSS, Responsive Design, UI Components
BACKEND: Node.js, PostgreSQL/Supabase, API Design, Authentication, Server-side Rendering
DESIGN: UI/UX Design, Figma, Design Systems, Wireframing, Prototyping
TOOLS: Git/GitHub, Vercel, Docker, Performance Optimization, Web Accessibility
```

**Responsive Breakpoints:**

```
Desktop (> 1024px): 4 kolom grid, full jar size
Tablet (768-1023px): 3 kolom grid, medium jar size
Mobile (< 768px): 2 kolom grid (atau 1 kolom full-width), smaller jar
```

---

### 6.6 Karya — "The Archive Chamber"

**Tujuan:** Menunjukkan bukti nyata kemampuan melalui galeri proyek interaktif dengan demo langsung.

**Layout:**

```
Background: Gelap dengan subtle spotlight effect dari panel
Section padding: 80-120px
Container: max-width 1280px, centered
Grid: Responsive (see below)
Gap: 32px
Lighting: Subtle effect lampu sorot di background (CSS gradient)
```

**Visual Metaphor: Ruang Arsip Kaca**

```
Background: Glass archive aesthetic
Setiap project: Slot arsip dengan miniatur website di dalam
Visual: Kombinasi glass container + mockup website preview
```

**Slot Arsip (Project Card)**

```
Container:
- Background: Glass (see section 4 glassmorphism)
- Border: 1px solid rgba(201,169,110,0.2)
- Border-radius: 16px
- Padding: 24px
- Size: Responsive (240px mobile, 300px desktop)

Content (di dalam card):
- Miniatur website: 3D rotasi lambat (desktop only)
  - Desktop: Rotate-Y animation 360deg, 6s infinite, linear
  - Mobile: Static 2D mockup screenshot
  - Size: 200px × 150px (aspect-video)
  - Border: 1px solid gold

- Project info:
  - Category label: Pill badge, "Sekolah" / "Desa" / "UMKM"
  - Project title: Cormorant, 1.25rem, 600
  - Description: Inter, 0.875rem, teks sekunder, 2-3 lines
  - Tech pills: Grid, masing-masing 0.875rem, border subtle

Interactive (Desktop):
- Hover: Card terangkat (translateY -10px), shadow upgrade, border glow
- 3D rotasi miniatur: Continue spinning, tidak pause
- Scale: Card scale 1.03
- Click: Buka detail panel dengan demo iframe

Interactive (Mobile):
- Tap: Expand accordion style
- 3D rotasi: DISABLE (static mockup)
- Mockup: Static screenshot, tidak animasi
- Click: Modal dengan demo iframe atau external link
```

**Detail Panel (On Click)**

```
Format: Modal atau slide-out panel
Background: Glass
Size: Responsive (100% mobile, 600px desktop)
Content:
- Project title (Cormorant, 2rem)
- Category label
- Full description (2-4 paragraf)
- Features list: 4-6 fitur utama (checkmark bullets)
- Technology: Tags dengan tech yang dipakai
- Case study (if applicable): "Sebelum Kami → Sesudah Kami" dengan metrics
- Buttons:
  - "Lihat Demo Live" (Primary) → link atau iframe embed
  - "Lihat Code" (Secondary, jika open-source) → GitHub link
  - Close: X button, click outside, Escape

Animation: Slide-in dari kanan (300ms), fade-in
Overlay: Dark overlay di belakang modal (click to close)
```

**3D Rotasi Miniatur (Desktop Only)**

```
CSS Implementation:
- perspective: 1000px
- transform-style: preserve-3d
- animation: slow-rotate 6s linear infinite

@keyframes slow-rotate {
  from { transform: rotateY(0deg); }
  to { transform: rotateY(360deg); }
}

Performance Optimization:
- will-change: transform
- GPU acceleration: transform-gpu (bukan akan-change saat tidak dibutuhkan)
- Test: Ensure 60fps pada desktop, disable jika jatuh di bawah 50fps

Fallback (Browser tidak support):
- Static mockup image, tidak rotasi
- Image shadow sebagai penanda "depth"
```

**Project Data (From BRIEF.md):**

```
1. Website Sekolah Harapan
   - Category: Sekolah
   - Description: Website profil sekolah dengan sistem PPDB online
   - Features: Profil, PPDB online, Galeri, Admin dashboard
   - Tech: Next.js, Supabase, Tailwind CSS

2. Portal Desa Digital
   - Category: Desa
   - Description: Portal informasi desa dengan transparansi budget
   - Features: Info desa, Budget transparency, Download form, Gallery
   - Tech: Next.js, PostgreSQL, shadcn/ui

3. Website Toko Kopi
   - Category: UMKM
   - Description: Landing page produk kopi dengan WhatsApp order
   - Features: Katalog, WhatsApp order, Contact form
   - Tech: Next.js, Framer Motion, Vercel

4. (Future) Placeholder inspiratif
   - Status: "Coming Soon"
   - Description: Project berikutnya dalam development
```

**Responsive Breakpoints:**

```
Desktop (> 1024px): 3 kolom grid, full card size, 3D rotasi active
Tablet (768-1023px): 2 kolom grid, medium card, 3D rotasi disabled
Mobile (< 768px): 1 kolom full-width, smaller mockup, static image
```

---

### 6.7 Layanan (Services) — "The Configuration Chamber"

**Tujuan:** Transparansi alur kerja + penampilan paket harga tanpa agresif selling.

**Section Bagian 1: The Synthesis Protocol (Alur Kerja)**

**Layout:**

```
Desktop: Horizontal timeline (4 lingkaran kaca berjajar, dihubung garis emas)
Tablet: 2x2 grid dengan connecting lines
Mobile: Vertical stack (4 items, dihubung garis vertikal)
Section padding: 80-120px
Container: max-width 1200px, centered
Spacing: 60px vertical gap antara sections
```

**Visual: Petri Dish Steps**

```
Setiap step: Lingkaran kaca (wadah kaca, style "petri dish")
Size: 120px diameter
Background: Glass (semi-transparent)
Border: 2px solid rgba(201,169,110,0.3)
Icon: 48px, centered, warna emas

Konten (di dalam / di bawah dish):
- Step number: "01", "02", etc (Cormorant, 2rem, emas)
- Step title: Cormorant, 1.5rem, white
- Description: Inter, 1rem, teks sekunder, 2-3 baris

Connecting line:
- Horizontal (desktop): Dashed, 2px, color emas (opacity 0.4)
- Vertikal (mobile): Dashed, 1px, color emas (opacity 0.4)
- Animation: Flowing partikel atau SVG path animation (optional, nice-to-have)

Hover (Desktop):
- Lingkaran scale 1.1
- Border glow rgba(201,169,110,0.6)
- Description text color lighter
```

**Steps Detail (From BRIEF.md):**

```
STEP 1: KONSULTASI
Icon: MessageCircle
Description: "Kami duduk bersama Anda, mendengarkan tantangan dan mimpi. Tidak ada asumsi."
Duration: ~1 minggu

STEP 2: RANCANG
Icon: Palette (atau FileText)
Description: "Blueprint lengkap: wireframe, user flow, arsitektur teknis. Anda approve sebelum coding."
Duration: ~1-2 minggu

STEP 3: REKAYASA
Icon: Code2
Description: "Membangun dalam sprint 2-mingguan. Update progress setiap hari. Anda bisa feedback."
Duration: ~4-6 minggu (tergantung paket)

STEP 4: MELUNCUR
Icon: Rocket
Description: "Website goes live. Training tim Anda. Dokumentasi lengkap ditinggalkan. 1 bulan support gratis."
Duration: ~1 minggu training
```

**Responsive Breakpoints:**

```
Desktop (> 1024px): Horizontal 4 steps, garis horizontal connecting
Tablet (768-1023px): 2x2 grid, garis connecting di antara
Mobile (< 768px): 1 kolom vertikal, garis vertikal connecting
```

---

**Section Bagian 2: Paket Layanan (Pricing Pods)**

**Layout:**

```
Desktop: Horizontal 3 pod (equal width, side by side)
Tablet: 3 pod, centered, mungkin wrap ke 2+1
Mobile: 1 pod per row, full width
Section padding: 60px 24px
Gap: 24px (pod-to-pod)
Container: max-width 1200px, centered
```

**Pod Paket (Card)**

```
Container:
- Background: Glass (see section 4 glassmorphism)
- Border: 2px solid rgba(201,169,110,0.2) (atau 1px default)
- Border-radius: 16px
- Padding: 32px
- Height: Min-height untuk equal heights di desktop
- Box-shadow: Level 1

Standard Pod (Highlighted):
- Border: 2px solid rgba(201,169,110,0.8) (lebih tebal, lebih visible)
- Box-shadow: 0px 0px 30px rgba(201,169,110,0.2)
- Badge "Pilihan Populer": top-right corner, position absolute
  - Background: #C9A96E
  - Text: #0A0F1A, Cormorant 0.875rem, bold
  - Padding: 8px 16px
  - Border-radius: 24px

Content:
- Pod name: Cormorant, 1.5rem, emas
- Price: Cormorant, 2.5rem, emas, bold
  - Format: "Rp X.XXX.000" atau "Custom"
- Duration: Inter, 0.875rem, teks sekunder
- Features list:
  - Icon checkmark (emas) atau X (muted)
  - Text: Inter, 0.9rem
  - Item spacing: 12px

CTA Button:
- Basic/Premium: Secondary button style
- Standard: Primary button style
- Text: "Konsultasi Gratis" (semua paket, TIDAK "Pesan Sekarang")
- Action: Scroll ke Kontak atau buka modal konsultasi

Hover (Desktop):
- Scale 1.02
- Shadow upgrade ke Level 2
- Border glow
- Transisi: 300ms
```

**Pod Data (From BRIEF.md):**

```
PAKET 1: BASIC
- Name: "Basic"
- Headline: "Fondasi Digital"
- Price: "Rp 1.500.000"
- Duration: "3-5 minggu"
- Features: [Website 3-5 halaman, Responsive, SEO dasar, Analytics, Support 1 bulan]
- Not included: [Sistem database, Admin dashboard, Integrasi lanjutan]

PAKET 2: STANDARD (Highlighted)
- Name: "Standard"
- Headline: "The Laboratory (Pilihan Populer)"
- Price: "Rp 3.000.000"
- Duration: "6-8 minggu"
- Badge: "Pilihan Populer"
- Features: [Semua Basic +, Database sederhana, Admin dashboard mini, Form automation, Training]
- Not included: [Payment gateway, User login advanced]

PAKET 3: PREMIUM
- Name: "Premium"
- Headline: "The Archive (Custom)"
- Price: "Custom quote (mulai Rp 6.000.000+)"
- Duration: "10-14 minggu+"
- Features: [Semua Standard +, Custom features, Authentication advanced, Payment integration, 6 bulan support]
- Not included: [TBD per project]
```

**Custom Paket Option**

```
Ditempatkan di bawah 3 pod
Text: "CUSTOM? BISA BANGET. Jika kebutuhan Anda tidak sesuai paket standar, mari diskusi..."
Button: "Tanya Custom Quote" → CTA, link ke Kontak
Style: Light, tidak prominent (opsional, informational)
```

**Responsive Breakpoints:**

```
Desktop: 3 pod horizontal, equal height
Tablet: 3 pod, mungkin wrap atau shrink
Mobile: 1 pod per row, full width (minus padding)
```

---

### 6.8 Kontak (Contact) — "The Open Channel"

**Tujuan:** Saluran komunikasi non-agresif, mudah diakses, minimal friction untuk conversion.

**Layout:**

```
Desktop: Split 50/50 (Form left, Kartu ID right)
Tablet: Split 40/60 (Form left, Kartu right, shrink)
Mobile: Stack vertikal (Form atas, Kartu bawah, full-width)
Section padding: 80-120px
Gap: 60px (desktop), 40px (mobile)
Container: max-width 1200px, centered
```

**LEFT COLUMN: Form Konsultasi**

```
Form title: "Mulai Konsultasi" (Cormorant, 2rem)
Subtitle: "Ceritakan kebutuhan Anda. Kami akan merespons dalam 24 jam." (Inter, 1rem, teks sekunder)

Form fields:
1. Nama (required)
   - Placeholder: "Nama lengkap Anda"
   - Input style: Garis bawah (see section 5 Input Field)
   - Validation: Min 2 chars, required

2. Email (required)
   - Placeholder: "email@anda.com"
   - Input style: Garis bawah
   - Validation: Valid email format

3. Institusi/Bisnis (required)
   - Placeholder: "Nama sekolah / desa / UMKM Anda"
   - Input style: Garis bawah
   - Validation: Min 3 chars

4. Paket minat (dropdown, optional)
   - Options: "Basic", "Standard", "Premium", "Tidak tahu / Custom"
   - Default: "Tidak tahu / Custom"
   - Style: Custom dropdown dengan border bawah emas

5. Pesan / Deskripsi (required)
   - Placeholder: "Jelaskan kebutuhan Anda..."
   - Type: Textarea
   - Min height: 120px
   - Validation: Min 10 chars

Submit button:
- Text: "Kirim Pesan"
- Style: Primary button (emas)
- Loading state: Text "Mengirim...", disabled
- Success: "Terima kasih! Pesan Anda sudah kami terima. Kami akan merespons dalam 24 jam."
- Error: "Gagal mengirim. Cek koneksi atau coba lagi." + Retry button

Form validation (Real-time):
- Jangan spam validation, validate on blur (saat user keluar field)
- Error message: Bahasa Indonesia, specific (e.g., "Email tidak valid")
- Visual feedback: Border turn red, error text di bawah field
```

**RIGHT COLUMN: Kartu ID + WhatsApp**

```
Kartu ID (sama style dengan About section):
- Size: 180px × 240px
- Background: #FFFFFF
- Border: 2px solid #C9A96E
- Padding: 16px
- Foto circular, 80px diameter
- Text: "YB LABS", nama, title
- Font: Inter, 12-14px

WhatsApp Button (Primary):
- Background: #25D366 (WhatsApp green)
- Text: #FFFFFF
- Font: Inter, 1rem, 600
- Padding: 12px 24px
- Border-radius: 12px
- Icon WhatsApp (16px, left side)
- Text: "Chat via WhatsApp"
- Action: Open https://wa.me/[NOMOR] dengan pre-filled message:
  "Halo YB Labs! 👋 Saya [Nama], dari [Institusi]. Saya tertarik dengan [paket/kebutuhan]. Bisa konsultasi lebih detail?"

Email Link (Secondary):
- Style: Outline button, border emas
- Text: "Kirim Email"
- Action: mailto:hello@yblabs.id?subject=Konsultasi%20YB%20Labs

Working hours:
- Text: "Kami aktif Senin-Sabtu, 08:00-17:00 WIB"
- Font: Inter, 0.875rem, teks sekunder
- Position: Di bawah buttons
```

**Integration:**

```
Form submission → Email ke hello@yblabs.id + Simpan di Supabase database
WhatsApp button → Direct link ke WhatsApp chat
Fallback (jika form error) → Tetap ada tombol WhatsApp untuk komunikasi alternatif
```

**Responsive Breakpoints:**

```
Desktop: 50/50 split, form left, kartu right
Tablet: 40/60 split, shrink karta
Mobile: Stack, form full-width atas, kartu full-width bawah
```

---

### 6.9 Demo Interaktif — "The Componentarium"

**Tujuan:** Klien bisa test-drive komponen UI, melihat bagaimana website bekerja secara interaktif.

**Page Info:**
- URL: `/demo` atau `/componentarium`
- Access: Link di halaman Layanan (section "Lihat Contoh Komponen") + Footer
- Heading: "The Componentarium — Interactive Components Lab"
- Subheading: "Explore, interact, and learn from live UI components"

**Layout:**

```
Section padding: 80-120px
Container: max-width 1400px, centered
Grid: Responsive (see below)
Gap: 24px
```

**Grid Layout: Wadah Kaca Komponen**

```
Setiap wadah: Container glass dengan komponen live di dalamnya
Size: Responsive (300px mobile, 350px tablet, 400px desktop)
Background: Glass (see section 4 glassmorphism)
Border: 1px solid rgba(201,169,110,0.2)
Border-radius: 16px
Padding: 24px
Box-shadow: Level 1

Header (di dalam wadah):
- Component name: Inter, 1rem, 600, emas
- Category label: 0.75rem, muted

Component preview (di tengah wadah):
- Actual live component, interactive
- Size: 100% width, auto height
- Padding: 16px
- Background: Subtle wash (opacity 0.02)

Footer (di bawah component):
- "View Code" button (text, small): Ghost button style
- "Copy Code" button (text, small): Ghost button style
- Hover: Show code snippet di bawah, atau trigger modal

Interactive (Desktop):
- Hover wadah: Scale 1.02, shadow upgrade, border glow
- Click "View Code": Expand panel dengan code + multiple states
- Click "Copy Code": Copy ke clipboard, show toast "Kode disalin!"

Interactive (Mobile):
- Tap wadah: Expand accordion style
- Show code inline (scrollable)
- "Copy Code": Copy ke clipboard
```

**Komponen yang Tersedia:**

```
1. Primary Button
   - States: Default, Hover, Active, Disabled, Loading
   - Code: HTML + CSS pattern

2. Secondary Button
   - States: Default, Hover, Active, Disabled
   - Code: HTML + CSS pattern

3. Form Input (Text)
   - States: Default, Focus, Filled, Error, Disabled
   - Code: HTML + CSS pattern

4. Form Input (Email)
   - States: Default, Focus, Error (invalid email)
   - Code: HTML + CSS pattern

5. Project Card
   - States: Default, Hover, Active
   - Show miniature mockup + hover effect
   - Code: HTML + CSS pattern

6. Service Pod
   - States: Default, Highlighted, Hover
   - Show pricing details
   - Code: HTML + CSS pattern

7. Skill Jar
   - States: Default, Hover, Expanded
   - Show details panel
   - Code: HTML + CSS pattern

8. Toast Notification
   - States: Success, Error, Warning, Info
   - Show animation (slide-in + fade-out)
   - Code: HTML + CSS pattern

9. Modal Dialog
   - Content: Sample contact form
   - States: Open, Close
   - Backdrop: Dark overlay
   - Code: HTML + CSS pattern

10. Badge
    - Variants: Primary, Secondary, Success, Error
    - Text: Label atau status
    - Code: HTML + CSS pattern
```

**Code Panel (On Click)**

```
Position: Expand-down dari card, atau modal overlay
Background: Glass dengan darker background (untuk code visibility)
Content:
- Component name (Cormorant, 1.5rem)
- Code snippet: Monospace font (Fira Code), syntax highlight
- Multiple states tabs (Default, Hover, Active, Disabled, etc)
- "Copy Code" button: Copy entire snippet
- "Open in Sandbox" link (optional): CodePen / CodeSandbox integration
- Close: X button, click outside, Escape key

Animation: Slide-down 300ms, fade-in
Syntax highlighting: Highlight.js atau Prism.js
```

**Responsive Breakpoints:**

```
Desktop (> 1024px): 3 kolom grid, full size
Tablet (768-1023px): 2 kolom grid, medium size
Mobile (< 768px): 1 kolom full-width, smaller components
```

---

### 6.10 Studio — "The Backstage Lab"

**Tujuan:** Transparansi proses kerja. Menunjukkan bagaimana YB Labs bekerja melalui screenshots proses development.

**Page Info:**
- URL: `/studio` atau `/backstage-lab`
- Access: Link di Footer
- Heading: "The Backstage Lab — Behind the Scenes"
- Subheading: "Transparansi proses kerja kami dari awal hingga akhir"

**Layout:**

```
Section padding: 80-120px
Container: max-width 1200px, centered
Grid: 2 kolom (desktop), 1 kolom (mobile)
Gap: 32px
Card style: Glass (see section 4 glassmorphism)
```

**Journal Card (Proses Log)**

```
Card content:
- Stage/Phase number: "01", "02", etc (Cormorant, 1.5rem, emas)
- Stage title: "Discovery & Design", "Coding & Setup", etc (Cormorant, 1.25rem)
- Date: "15-17 Mei 2026" (Inter, 0.875rem, muted)
- Status badge: "Complete" (green) / "In Progress" (yellow) / "Upcoming" (gray)
- Duration: "3 hari" (Inter, 0.875rem)

Screenshot:
- Size: Responsive (200px mobile, 300px desktop)
- Border-radius: 12px
- Border: 1px solid rgba(201,169,110,0.2)
- Aspect ratio: 16:9
- Object-fit: cover
- On hover: Zoom-in effect (scale 1.05), shadow upgrade

Description:
- 2-4 baris text (Inter, 1rem)
- Bullet points (if applicable)
- Bahasa: Indonesia
- Privacy note: "Data klien di-blur untuk privacy"

Footer (dalam card):
- Tools used: Tags dengan tool names
  - "Figma", "Next.js", "TypeScript", "Vercel", etc
  - Font: 0.75rem, border subtle, padding 4px 8px

Interactive:
- Hover (Desktop): Shadow upgrade, border glow, screenshot zoom
- Click screenshot: Open lightbox dengan full-size image
- Click card: Open modal dengan full details
```

**Journal Entries (From BRIEF.md Studio Section):**

```
TAHAP 1: DISCOVERY & DESIGN
Date: 15-17 Mei 2026
Duration: 3 hari
Status: Complete
Screenshot: Figma wireframe screenshot
Description: Kami membuat wireframe 5 halaman: profil, PPDB, galeri, kontak, admin. 
             Setiap halaman di-discuss dengan kepala sekolah. Iterasi 2x untuk approval.
Tools: Figma, Notion

TAHAP 2: CODING & SETUP
Date: 18-22 Mei 2026
Duration: 5 hari
Status: Complete
Screenshot: VS Code terminal screenshot atau component code
Description: Membuat component library: Button, Card, Form, Navigation. 
             Setup Tailwind CSS, integration Supabase untuk database. 
             Commit per hari untuk tracking progress.
Tools: Next.js, TypeScript, Tailwind CSS, VS Code

TAHAP 3: INTEGRATION & TESTING
Date: 23-24 Mei 2026
Duration: 2 hari
Status: Complete
Screenshot: Lighthouse report screenshot
Description: Testing semua fitur: form submission, image optimization, SEO meta tags, 
             mobile responsiveness. Lighthouse score: 95. Perbaikan minor untuk CLS.
Tools: Chrome DevTools, Lighthouse, Jest (testing framework)

TAHAP 4: DEPLOYMENT
Date: 25 Mei 2026
Duration: 2 jam
Status: Complete
Screenshot: Vercel dashboard deployment log
Description: Push ke GitHub, auto-deploy via Vercel. Setup custom domain. 
             DNS record update, SSL certificate verification. Website live!
Tools: GitHub, Vercel, Namecheap (domain)

UPCOMING:
Date: TBD
Duration: TBD
Status: Upcoming
Description: [Placeholder untuk project-project mendatang]
Tools: TBD
```

**Filter Option (Nice-to-have):**

```
Filter buttons (desktop): "All", "Design", "Development", "Testing", "Deployment"
Select dropdown (mobile): Sama filter options
Aktif filter: Highlight button dengan border emas
Animation: Fade-in/fade-out cards saat filter change (300ms)
```

**Responsive Breakpoints:**

```
Desktop (> 1024px): 2 kolom grid, full card size
Tablet (768-1023px): 1-2 kolom, medium card
Mobile (< 768px): 1 kolom full-width, smaller screenshot
```

---

### 6.11 Chatbot — "Lab Assistant"

**Tujuan:** Pemandu 24 jam yang menjawab pertanyaan umum dan memqualify leads.

**Positioning:** Fixed, bottom-right corner, z-index: 40

**Widget Closed State:**

```
Shape: Circle
Size: 56px × 56px (44px touch target minimum, 56px for comfort)
Background: Emas (#C9A96E)
Border: 2px solid rgba(201,169,110,0.4)
Box-shadow: 0px 10px 30px -10px rgba(0,0,0,0.3), 0px 0px 20px rgba(201,169,110,0.2)
Icon: Avatar YB Labs atau chat bubble (Lucide MessageSquare, 24px, navy)
Cursor: pointer
Hover: Scale 1.1, shadow upgrade, glow increase
Active: Scale 0.95 (press feedback)
Pulse animation: Subtle pulse (opacity breathing) every 3s, to encourage click
```

**Widget Open State (Chat Panel):**

```
Position: Fixed, bottom-right corner (adjust untuk mobile)
Size: 
  - Desktop: 380px width × 500px height
  - Mobile: 100% width (minus padding), height 70vh max
Background: Glass (see section 4 glassmorphism)
Border: 1px solid rgba(201,169,110,0.3)
Border-radius: 20px (soft appearance)
Box-shadow: 0px 25px 50px -12px rgba(0,0,0,0.4)
Z-index: 50

Header (di dalam panel):
- Title: "Lab Assistant" (Inter, 1rem, 600)
- Status indicator: Green dot + "Online" (0.875rem, muted)
- Close button: X icon (top-right)
- Height: 56px

Messages area:
- Scrollable container
- Padding: 16px
- Max-height: calc(500px - 56px - 200px) untuk accommodate input area

Message bubbles:
- Bot message: Glass background (slightly darker), left-aligned, max-width 85%
  - Border-radius: 16px
  - Padding: 12px 16px
  - Font: Inter, 0.9rem
  - Color: Teks utama

- User message: Emas background (#C9A96E), right-aligned, max-width 85%
  - Border-radius: 16px
  - Padding: 12px 16px
  - Font: Inter, 0.9rem
  - Color: Navy (#0A0F1A)

- Typing indicator: 3 dot animation (1s)
  - Color: Emas

Quick reply buttons:
- Button style: Ghost (transparent)
- Border: 1px solid rgba(201,169,110,0.4)
- Border-radius: 24px (pill)
- Padding: 8px 16px
- Font: Inter, 0.875rem
- Hover: Background rgba(201,169,110,0.1), border solid
- Click: Send message + trigger bot response
- Max buttons per message: 4 (vertical stack)
- Spacing: 8px between buttons

Input area:
- Height: 60px
- Padding: 12px 16px
- Border-top: 1px solid rgba(201,169,110,0.2)
- Input field: Flex input + send button
  - Input placeholder: "Tanya sesuatu..."
  - Send button: Icon (Lucide Send, 20px, emas)
  - Send button hover: Scale 1.1
```

**Chat Flows & Decision Tree (From BRIEF.md Section 4.9):**

```
GREETING:
Bot: "Halo! 👋 Saya Lab Assistant, pemandu digital YB Labs. Ada yang bisa saya bantu?"
Quick replies:
  - "Lihat Paket Layanan"
  - "Tanya Harga"
  - "Bagaimana Cara Memesan?"
  - "Hubungi via WhatsApp"

FLOW 1: Lihat Paket Layanan
User: Klik "Lihat Paket Layanan"
Bot: "Kami punya 3 paket utama:
     📦 BASIC (Rp 1.5M) — Website profil + info statis
     📦 STANDARD (Rp 3M) — Website + database & admin dashboard
     📦 PREMIUM (Custom) — Semua fitur + custom development
     
     Paket mana yang paling sesuai kebutuhan Anda?"
Quick replies:
  - "Basic (Rp 1.5M)"
  - "Standard (Rp 3M)"
  - "Premium (custom)"
  - "Bingung, konsultasi dulu"

User: Klik "Basic (Rp 1.5M)"
Bot: "Basic cocok untuk sekolah/desa/UMKM yang butuh website profil sederhana. 
     Timeline: 3-5 minggu. 
     Pengin konsultasi lebih lanjut?"
Quick replies:
  - "Hubungi via WhatsApp"
  - "Tanya yang lain"

FLOW 2: Tanya Harga
User: Klik "Tanya Harga"
Bot: "Harga kami transparan, tanpa hidden cost:
     💰 Basic: Rp 1.500.000 (20 jam kerja, 3-5 minggu)
     💰 Standard: Rp 3.000.000 (35 jam kerja, 6-8 minggu)
     💰 Premium: Custom (diskusi detail terlebih dahulu)
     
     Semua paket sudah termasuk: design custom, responsive mobile, support 1 bulan gratis.
     Sesuai budget Anda?"
Quick replies:
  - "Yes, ingin lanjut"
  - "Tanya lebih detail"
  - "Hubungi via WhatsApp"

FLOW 3: Bagaimana Cara Memesan?
User: Klik "Bagaimana Cara Memesan?"
Bot: "Prosesnya gampang:
     1️⃣ Kirim pesan ke form atau WhatsApp dengan kebutuhan Anda
     2️⃣ Kami review & bikin penawaran detail + timeline
     3️⃣ Anda approve, kami mulai project
     4️⃣ 2x seminggu kami update progress
     5️⃣ Website selesai & live!
     6️⃣ Kami train tim Anda + support 1 bulan gratis
     
     Pengin mulai? Hubungi kami!"
Quick replies:
  - "Hubungi via WhatsApp"
  - "Isi form di website"
  - "Tanya yang lain"

FLOW 4: Hubungi via WhatsApp
User: Klik "Hubungi via WhatsApp"
Bot: "Baik, buka WhatsApp Anda. Kami siap membantu! →"
Action: Open https://wa.me/[NOMOR] dengan pre-filled message:
  "Halo YB Labs! 👋 Saya tertarik dengan layanan Anda. Bisa konsultasi?"

FALLBACK: User asks something undefined
Bot: "Maaf, saya belum paham pertanyaan Anda. 
     Untuk topik lain, hubungi kami langsung via WhatsApp atau isi form di website ya! 😊"
Quick replies:
  - "Hubungi via WhatsApp"
  - "Kembali ke menu awal"
```

**Technical Implementation:**

```
Type: Hardcoded decision tree (JSON-based)
NOT AI/LLM: Untuk reliability dan privacy
Storage: Session memory (tidak persistent)
Error handling: Fallback ke WhatsApp button
Response latency: Simulate 500-1000ms delay (feel natural)
```

**Mobile Specific:**

```
Chat panel:
- Width: 100% (minus 16px padding left-right)
- Height: 70vh (leave room untuk keyboard)
- Position: Fixed bottom-left (align dengan mobile UI)
- Messages: Adjust padding untuk smaller screen

Buttons:
- Size: Tap-friendly 44px minimum
- Text: Wrap ke multiple lines jika perlu

Input area:
- Position: Stick to bottom
- Adjust saat keyboard open (use viewport height changes)
```

**Animation & Transitions:**

```
Panel open: Scale 0.9 → 1, opacity 0 → 1 (300ms)
Panel close: Reverse (300ms)
Message appearance: Fade-in 300ms, slight translateY 20px → 0
Typing indicator: Dot animation 1s
Button hover: Subtle scale 1.05 (150ms)
```

**Accessibility:**

```
ARIA labels:
- Button: aria-label="Open chat assistant"
- Panel: role="dialog", aria-label="Chat with Lab Assistant"
- Message list: role="log" (for screen readers)

Focus management:
- When panel open: Focus pada input field
- Close button: Visible focus indicator
- Quick reply buttons: Tab-able, Enter to select

Keyboard support:
- Escape: Close panel
- Tab: Navigate buttons
- Enter: Send message / Click button
```

---

### 6.12 Footer — "The Foundation"

**Tujuan:** Navigasi sekunder, info kontak, link ke halaman khusus, tanpa hard selling.

**Layout:**

```
Background: #0A0F1A (Navy, same as body)
Border-top: 1px solid #C9A96E
Padding: 80px 24px (mobile) hingga 120px 60px (desktop)
Container: max-width 1280px, centered

Main grid:
- Desktop: 3 kolom (equal width)
- Tablet: 3 kolom (mungkin wrap)
- Mobile: 1 kolom stack

Sub-footer:
- Divider: 1px border-top emas
- Padding-top: 32px
- Text-center, small text, copyright
```

**COLUMN 1: Brand & Description**

```
Heading: "YB Labs" (Cormorant, 1.5rem, emas)
Tagline: "Digital Laboratory & Knowledge Library." (Inter, 0.9rem, teks sekunder)
Bio: 2-3 baris deskripsi singkat (Inter, 1rem, teks sekunder)
  "Membangun infrastruktur digital untuk sekolah, desa, dan UMKM 
   dengan transparansi, integritas, dan impact nyata."

Spacing: 16px antara heading dan tagline

Optional: Social icons
- GitHub, LinkedIn (Lucide icons, 20px, emas, muted hover)
- Link ke profile
```

**COLUMN 2: Navigasi Cepat**

```
Heading: "Jelajahi" (Inter, 1rem, 600, emas uppercase)
Links (stacked vertical):
- "Tentang Saya" → /#about
- "Keahlian" → /#skills
- "Portofolio" → /#portfolio
- "Layanan" → /#services
- "Kontak" → /#contact

Link style:
- Font: Inter, 1rem
- Color: Teks sekunder
- Hover: Teks emas, border-left 2px emas (4px padding-left)
- Transisi: 300ms

Item spacing: 12px
```

**COLUMN 3: Informasi Lainnya**

```
Heading: "Lab Lainnya" (Inter, 1rem, 600, emas uppercase)
Links:
- "Demo Interaktif" → /demo
- "Studio" → /studio
- "Chatbot" → (anchor ke chatbot widget, atau info)

Subheading (below links): "Kontak" (Inter, 1rem, 600, emas uppercase)
Contact info:
- WhatsApp: Icon + phone number + "Chat via WhatsApp" link
- Email: Icon + email + "Kirim Email" link
- Address: Icon + location + "(Kota, Provinsi)"

Font: Inter, 1rem, teks sekunder
Icon size: 20px, emas
Link hover: Teks emas, icon brightness increase
Item spacing: 12px
```

**SUB-FOOTER: Copyright & Legal**

```
Divider: 1px border emas, margin: 32px 0
Content (center-aligned):
- Copyright text: "© 2026 YB Labs. All rights reserved." (Inter, 0.875rem, muted)
- Legal links (optional):
  - "Privacy Policy"
  - "Terms of Service"
  - "Cookie Policy"
  (separated by "|", small text)

Font: Inter, 0.875rem, teks sekunder
Link style: Ghost (transparent), hover emas
```

**Responsive Breakpoints:**

```
Desktop (> 1024px): 3 kolom grid, full layout
Tablet (768-1023px): 3 kolom, shrink column width
Mobile (< 768px): 1 kolom stack, full-width content
```

**Mobile Specific:**

```
Column spacing: 40px (vertikal antara sections)
Section heading: 1rem (same size, ensure readability)
Link: Padding 12px 0 (increase touch target)
Icons: Size 24px (larger untuk mobile)
```

---

## 7. RESPONSIVENESS & DEVICE SUPPORT

### Breakpoint System

```
Mobile (xs): 0px - 639px
Tablet (md): 640px - 1023px
Desktop (lg): 1024px - 1279px
Wide (xl): 1280px+
```

**CSS Implementation:**
```css
@media (max-width: 639px) { /* Mobile */ }
@media (min-width: 640px) and (max-width: 1023px) { /* Tablet */ }
@media (min-width: 1024px) and (max-width: 1279px) { /* Desktop */ }
@media (min-width: 1280px) { /* Wide */ }
```

### Font Scaling by Breakpoint

```
Hero H1:
- Mobile: 28px (clamp(1.75rem, 5vw, 2.5rem))
- Tablet: 40px
- Desktop: 56px

Section H2:
- Mobile: 24px (clamp(1.5rem, 4vw, 2rem))
- Tablet: 32px
- Desktop: 48px

Body text:
- All: 16px (locked, tidak scaled down)

Button text:
- Mobile: 14px (0.875rem)
- Desktop: 16px (1rem)
```

### Touch & Mobile Optimization

```
Touch target minimum: 44px × 44px
Button padding: px-4 py-2 (min 44px height pada mobile)
Link tap area: 48px height untuk link dalam menu
Form input height: 44px (accommodate keyboard predictive text)
Spacing: 16px min margin antara interactive elements
```

### Performance Targets by Device

```
Desktop (Macbook Pro): Lighthouse Performance ≥ 90, FCP < 1.2s
Tablet (iPad Air): Lighthouse Performance ≥ 85, FCP < 1.5s
Mobile (iPhone SE): Lighthouse Performance ≥ 80, FCP < 2s
Low-end (Galaxy J2): Lighthouse Performance ≥ 75, FCP < 2.5s, animation simplified
```

---

## 8. ACCESSIBILITY COMPLIANCE (WCAG 2.1 AA)

### Color Contrast

```
Text on background: Minimum 4.5:1
- White (#FFFFFF) on Navy (#0A0F1A): 16.5:1 ✅
- Emas (#C9A96E) on Navy: 5.2:1 ✅
- Teks sekunder (#94A3B8) on Navy: 6:1 ✅

UI components: Minimum 3:1
- Border emas on Navy: 5.2:1 ✅
- Icon emas on Navy: 5.2:1 ✅
```

### Font & Readability

```
Minimum font size: 16px body text (prevent iOS auto-zoom)
Line-height: 1.5-1.6 (relaxed spacing)
Max line length: 80 chars (optimal reading)
Font rendering: Use -webkit-font-smoothing: antialiased (for smoothness)
```

### Focus & Keyboard Navigation

```
Focus indicator: 2px solid rgba(201,169,110,0.4) + outline-offset 2px
Visible on all interactive elements
Tab order: Logical, top-to-bottom, left-to-right
Keyboard support:
- Tab: Navigate forward
- Shift+Tab: Navigate backward
- Enter: Activate button / submit form
- Escape: Close modal / drawer
- Arrow keys: Navigate radio/select options
```

### ARIA Labels & Semantic HTML

```
Landmark regions:
<header role="banner">
<nav role="navigation" aria-label="Main navigation">
<main role="main">
<section role="region" aria-labelledby="section-title">
<footer role="contentinfo">

Form accessibility:
<label for="name">Nama</label>
<input id="name" required aria-required="true">

Icon buttons:
<button aria-label="Toggle theme mode">
  <IconMoon /> <!-- No text, needs label -->
</button>

Image alt text:
<img src="avatar.jpg" alt="Foto profil YB Labs — Web Systems Engineer" />
```

### Reduced Motion

```
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## 9. PERFORMANCE OPTIMIZATION CHECKLIST

- [ ] Image optimization: WebP format, srcset responsive, lazy load
- [ ] Font loading: Preload Google Fonts, use display:swap, subset Latin
- [ ] Code splitting: Dynamic imports untuk routes
- [ ] CSS minification: Inline critical CSS, defer non-critical
- [ ] JavaScript minification: Tree-shaking, remove unused code
- [ ] Service Worker: Cache static assets, offline fallback
- [ ] Lighthouse targets: Performance ≥ 90, Accessibility ≥ 95
- [ ] Core Web Vitals: FCP < 1.5s, LCP < 2.5s, CLS < 0.1
- [ ] Network throttle testing: Slow 4G simulation pass
- [ ] Device testing: iPhone SE, Galaxy J2 Prime (low-end) pass

---

## 10. BROWSER & DEVICE SUPPORT MATRIX

### Desktop Browsers (Last 2 Versions)
- Chrome/Chromium 121+
- Firefox 121+
- Safari 17+
- Edge 121+

### Mobile Browsers
- iOS Safari 12+ (iPhone SE 2016+)
- Chrome Android 121+
- Samsung Internet 18+
- Firefox Mobile 121+

### Graceful Degradation
- CSS Grid → Fallback Flexbox
- Backdrop-filter → Solid background + opacity
- CSS transforms → Static positioning
- SVG animations → Static SVG
- JavaScript interactivity → Basic HTML forms + links

### Feature Detection
```javascript
// CSS Grid support
if (CSS.supports('display', 'grid')) {
  // Use Grid
} else {
  // Fallback: Flexbox
}

// Backdrop filter support
if (CSS.supports('backdrop-filter', 'blur(10px)')) {
  // Use glassmorphism
} else {
  // Fallback: Solid background
}

// Web API support (Animation)
if ('requestAnimationFrame' in window) {
  // Use requestAnimationFrame
} else {
  // Fallback: setInterval
}
```

---

## 11. DESIGN SYSTEM SUMMARY

### Design Tokens Reference

| Token | Night Lab | Day Lab | Usage |
|-------|-----------|---------|-------|
| `--bg-primary` | #0A0F1A | #FFFFFF | Main background |
| `--bg-secondary` | #131C2E | #F8F9FA | Card background |
| `--text-primary` | #FFFFFF | #0A0F1A | Main text |
| `--text-secondary` | #94A3B8 | #475569 | Secondary text |
| `--accent` | #C9A96E | #C9A96E | Accent color (gold) |
| `--border-default` | rgba(201,169,110,0.2) | rgba(10,15,26,0.1) | Default border |
| `--border-active` | rgba(201,169,110,0.6) | rgba(201,169,110,0.6) | Active border |
| `--shadow-1` | 0px 10px 30px rgba(0,0,0,0.3) | 0px 10px 30px rgba(0,0,0,0.08) | Light shadow |
| `--shadow-2` | 0px 25px 50px rgba(0,0,0,0.4) | 0px 25px 50px rgba(0,0,0,0.12) | Heavy shadow |
| `--radius-sm` | 8px | 8px | Small radius |
| `--radius-md` | 12px | 12px | Medium radius |
| `--radius-lg` | 16px | 16px | Large radius |
| `--radius-full` | 50% | 50% | Full circle |
| `--duration-fast` | 150ms | 150ms | Mode toggle |
| `--duration-normal` | 300ms | 300ms | Standard animation |
| `--ease-smooth` | cubic-bezier(0.4, 0, 0.2, 1) | cubic-bezier(0.4, 0, 0.2, 1) | Global easing |

---

## 12. FINAL NOTES FOR DEVELOPERS (Cursor/Gemini)

### 5 Prinsip Emas Eksekusi

1. **PROGRESSIVE DEGRADATION FIRST**
   - Desktop: Full effects (spotlight, parallax, 3D)
   - Tablet: Simplified (no 3D, reduce parallax)
   - Mobile: Fallback only (static assets, subtle hover)
   - Code conditional dari awal, jangan rework nanti

2. **PERFORMANCE ≥ FLASHINESS**
   - Lighthouse Performance ≥ 90 adalah hard constraint
   - Jika animation menyebabkan frame drop → REMOVE, bukan optimize
   - Test di iPhone SE & Galaxy J2 Prime (device Bu Ani & Pak Budi)

3. **ACCESSIBILITY IS NON-NEGOTIABLE**
   - WCAG 2.1 AA: 4.5:1 contrast minimum
   - Keyboard navigation: Tab key bisa akses semua CTA
   - Focus indicator: Visible outline emas di semua interactive element
   - Alt text: Setiap image punya deskripsi real (TIDAK "image" atau "foto")

4. **LUXURY ≠ COMPLEXITY**
   - Luxury adalah presisi + whitespace, bukan banyak animasi
   - Setiap element harus justify existence-nya
   - "Apakah ini button/animation membuat UX lebih baik atau hanya rame?" — jika rame, hapus
   - Dual mode toggle harus feel smooth 150ms, bukan jarring

5. **FALLBACK HARUS SUDAH TESTED**
   - Jangan code feature tanpa fallback
   - Setiap fallback harus dipaksa test (disable feature, lihat apakah fallback kerja)
   - Tolerance: 0 bug saat fallback trigger

### Pre-Build Checklist

- [ ] Review BRIEF.md + VISUAL_BRIEF.md ini sepenuhnya
- [ ] Confirm font decision: Cormorant Garamond final untuk heading
- [ ] Confirm loading animation timing: 1.2 detik total (0.8s draw + 0.4s exit)
- [ ] Confirm mobile spotlight strategy: Static avatar dengan glow fallback
- [ ] Confirm 3D rotation strategy: Desktop-only dengan 2D fallback mobile
- [ ] Confirm mode toggle timing: 150ms untuk responsiveness
- [ ] Test responsive breakpoints pada real devices
- [ ] Validate accessibility: WCAG 2.1 AA compliance full
- [ ] Performance optimization: Lighthouse targets locked in
- [ ] Dual mode switch: localStorage + prefers-color-scheme detection tested

---

**Version:** 2.0 (Final, Locked)  
**Status:** ✅ Ready for Execution  
**Last Updated:** 2026-05-29

Dokumen ini adalah "kitab suci visual" untuk YB Labs portfolio website. Setiap detail di sini sudah through decision-making process yang matang. Eksekusi dengan presisi.

🫡 **Tim, siap untuk kode!**
```