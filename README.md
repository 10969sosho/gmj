# GMJ - Grace Ministry Journey Website

Website company profile modern dan elegan untuk Gereja GMJ (Grace Ministry Journey) dengan pengalaman visual yang kuat dan desain minimalis spiritual.

## 🎨 Fitur Desain

- **Tema Warna**: Hitam & Putih dengan aksen hijau sage elegan (`#96A78D`, `#B6CEB4`, `#D9E9CF`)
- **Gaya Visual**: Minimalis modern, spiritual, dan elegan
- **Typography**: 
  - Font: Gotham, ui-sans-serif, system-ui, sans-serif
  - Semua teks menggunakan uppercase (kecuali untuk readability)
- **Animasi**: AOS (Animate On Scroll) untuk transisi halus
- **Parallax Scrolling**: Background image dengan efek fixed
- **Responsive Design**: Fully optimized untuk mobile dan desktop
- **Multi-language**: Dukungan 3 bahasa (Indonesia, English, Chinese)

## 🏗️ Struktur Website

### A. Hero Section
- Background dengan overlay hijau tipis
- Text center sangat besar: "GRACE MINISTRY JOURNEY"
- Tagline: "BERSAMA YESUS PASTI BISA!"
- Parallax scrolling effect

### B. Divider Marquee
- Divider hijau dengan tinggi 80px
- Text looping: "BETHANY YESTOYA GMJ"
- Animasi marquee seamless

### C. About Section (GMJ)
- Background image (`bg2.png`) dengan overlay
- Single column, centered text
- Text putih dengan shadow untuk readability
- Height besar dengan vertical centering

### D. Visi & Misi
- Background hijau solid
- Layout dua kolom besar dan bold
- **Visi GMJ**: Grace, Ministry, Journey
- **Misi**: Membawa gereja sebagai gereja yang menyembah dan memuridkan
- Text putih dengan spacing besar

### E. Pelayanan & Kegiatan
- Carousel dengan 3 cards default (desktop)
- Background images untuk setiap layanan
- Navigation: Next/Previous buttons + dots
- Auto-play setiap 5 detik
- Responsive: 1 card di mobile dengan movement lebih dramatis
- Layanan: Ibadah Raya, 24 Worship, Chosen Generation, Kidz, GMJ Fams

### F. Gembala Section
- Layout dua kolom
- Foto rectangular di kiri
- Card deskripsi putih di kanan
- PDP. JOHANNES DEPP

### G. Contact Section
- Background hijau
- Form kontak dengan validasi
- Google Maps iframe (1:1 aspect ratio, width penuh)
- Informasi kontak:
  - Alamat: Jl. Bali No.147 A, Karangtengah, Kec. Sananwetan, Kota Blitar, Jawa Timur 66137
  - Phone: +62 821-2014-1974
- Social media links

### H. Footer
- Background hitam
- Copyright information

## ⚙️ Teknologi

- **HTML5**: Semantic markup
- **CSS3**: Modern styling dengan flexbox/grid, animations, transitions
- **JavaScript**: Vanilla JS untuk interaktivitas
- **AOS.js**: Animate On Scroll library
- **PWA**: Service Worker untuk Progressive Web App
- **Google Maps**: Embedded map integration
- **LocalStorage**: Untuk menyimpan preferensi bahasa

## 🌐 Multi-Language Support

Website mendukung 3 bahasa dengan language switcher di navbar:
- 🇮🇩 **Bahasa Indonesia** (default)
- 🇬🇧 **English**
- 🇨🇳 **中文 (Chinese)**

Semua konten menggunakan `data-translate` attributes untuk translation system.

## 📱 Responsive Design

- **Desktop**: 3 cards carousel, full layout
- **Tablet** (768px): Adjusted spacing dan layout
- **Mobile** (480px): 
  - 1 card carousel dengan movement lebih dramatis (1.5x)
  - Stacked layouts
  - Hamburger menu
  - Optimized touch interactions

## 🚀 Cara Menjalankan

1. Clone repository:
   ```bash
   git clone https://github.com/10969sosho/gmj.git
   cd gmj
   ```

2. Buka file `index.html` di browser
   
   Atau serve dengan local server:
   ```bash
   # Python
   python -m http.server 8000
   
   # Node.js
   npx serve .
   
   # PHP
   php -S localhost:8000
   ```

3. Buka browser dan akses `http://localhost:8000`

## 📁 Struktur File

```
/
├── index.html              # Halaman utama
├── sw.js                   # Service Worker untuk PWA
├── assets/
│   ├── css/
│   │   └── style.css       # Styling utama
│   ├── js/
│   │   ├── script.js       # JavaScript functionality
│   │   └── translations.js # Multi-language translations
│   ├── img/
│   │   ├── banner.jpeg     # Hero background
│   │   └── bg2.png         # About section background
│   └── video/              # Video assets (jika ada)
└── README.md               # Dokumentasi
```

## 🎯 Fitur Interaktif

- ✅ Smooth scrolling navigation
- ✅ Navbar dengan scroll effect (shadow & border)
- ✅ Parallax scrolling effects
- ✅ AOS animations
- ✅ Language switcher dengan flag icons
- ✅ Contact form dengan validasi
- ✅ Mobile-responsive hamburger menu
- ✅ Services carousel dengan auto-play
- ✅ Loading screen animation
- ✅ Hover effects dan transitions
- ✅ Performance optimizations
- ✅ PWA support

## 🎨 Color Palette

- **Primary Green**: `#96A78D`
- **Secondary Green**: `#B6CEB4`
- **Light Green**: `#D9E9CF`
- **Black**: `#000000`
- **White**: `#FFFFFF`
- **Background Green**: `#328079` (loading screen)

## 📞 Kontak

- **Alamat**: Jl. Bali No.147 A, Karangtengah, Kec. Sananwetan, Kota Blitar, Jawa Timur 66137
- **Phone**: +62 821-2014-1974
- **Sekretariat**: Gereja GMJ

## 🔧 Customization

### Mengubah Warna
Edit file `assets/css/style.css` dan cari variabel warna hijau:
- `.vision-mission` background
- `.contact` background
- `.divider-marquee` background

### Menambah Konten
- **Services**: Edit array di `assets/js/script.js` function `initializeCarousel()`
- **Translations**: Edit `assets/js/translations.js`
- **Team**: Edit section `#team` di `index.html`

## 📝 License

© 2025 GMJ – Grace Ministry Journey. All Rights Reserved.

---

**Dibuat dengan ❤️ untuk Gereja GMJ**
