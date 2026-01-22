# 🎓 LKMM TD 2026 - Certificate Access Website

Website interaktif untuk akses sertifikat peserta dan panitia **Latihan Keterampilan Manajemen Mahasiswa Tingkat Dasar** Ilmu Komputer Universitas Yatsi Madani.

## ✨ Fitur

- **3D Particle Background** - Sistem partikel interaktif menggunakan Three.js
- **Glassmorphism Design** - Efek kaca frosted modern
- **Responsive Layout** - Mobile-first design dengan Tailwind CSS
- **Smooth Animations** - Fade-in, hover effects, dan parallax scrolling
- **Interactive Elements** - Mouse tracking dan dynamic particle movement
- **Premium Typography** - Google Fonts (Inter)
- **SEO Optimized** - Meta tags dan Open Graph

## 🚀 Cara Menggunakan

1. **Buka file `index.html`** di browser modern (Chrome, Firefox, Edge)
2. **Scroll** untuk melihat animasi fade-in
3. **Klik tombol** untuk akses Google Drive sertifikat

## 🔧 Kustomisasi

### Mengganti Link Google Drive

Edit file `index.html` pada baris berikut:

**Sertifikat Peserta** (sekitar baris 165):
```html
<a href="https://drive.google.com/drive/folders/PESERTA_FOLDER_ID" 
```

**Sertifikat Panitia** (sekitar baris 184):
```html
<a href="https://drive.google.com/drive/folders/PANITIA_FOLDER_ID"
```

Ganti `PESERTA_FOLDER_ID` dan `PANITIA_FOLDER_ID` dengan ID folder Google Drive Anda.

### Mengubah Warna Gradient

Edit di `index.html` bagian `<style>`:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Menyesuaikan Jumlah Partikel

Edit di `script.js` baris 22:
```javascript
const particleCount = 1500; // Ubah angka ini
```

## 📱 Teknologi

- **HTML5** - Struktur semantik
- **Tailwind CSS** - Utility-first CSS framework
- **Three.js** - 3D graphics library
- **Vanilla JavaScript** - Interaktivitas dan animasi
- **Google Fonts** - Typography (Inter)

## 🎨 Desain

- **Color Palette**: Purple-Blue gradient (#667eea → #764ba2)
- **Typography**: Inter (Google Fonts)
- **Effects**: Glassmorphism, glow, floating animations
- **Layout**: Mobile-first responsive design

## 📋 Struktur File

```
lkmm-certificate-site/
├── index.html          # Main HTML file
├── script.js           # Three.js & JavaScript logic
└── README.md           # Documentation
```

## 🌐 Browser Support

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Edge 90+
- ✅ Safari 14+
- ⚠️ Requires WebGL support

## 📝 Catatan

- Website ini menggunakan CDN untuk semua library (tidak perlu instalasi)
- Pastikan koneksi internet aktif saat pertama kali membuka
- Untuk performa optimal, gunakan browser modern dengan GPU acceleration

## 🎯 Deployment

### Hosting Gratis

1. **GitHub Pages**
   - Upload ke repository GitHub
   - Enable GitHub Pages di Settings
   
2. **Netlify**
   - Drag & drop folder ke Netlify
   - Otomatis deploy

3. **Vercel**
   - Import repository
   - Deploy otomatis

## 👨‍💻 Pengembangan Lebih Lanjut

Ide untuk enhancement:
- [ ] Tambah search functionality untuk cari sertifikat
- [ ] Integrasi Google Drive API untuk preview
- [ ] Dark/Light mode toggle
- [ ] Download all certificates button
- [ ] Certificate verification system

## 📄 Lisensi

© 2026 LKMM TD - Universitas Yatsi Madani

---

**Dibuat dengan ❤️ menggunakan Three.js & Tailwind CSS**
