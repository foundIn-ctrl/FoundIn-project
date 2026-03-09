# FoundIn - Platform Lost & Found Terpercaya Indonesia

Website lengkap untuk platform Lost & Found, sama persis 100% dengan bantucari.id tetapi dengan nama **FoundIn**. Tidak ada bagian download aplikasi.

## 📁 Struktur File

```
FoundIn/
├── foundin-index.html      → Halaman beranda
├── foundin-lost-found.html → Halaman Lost & Found dengan fitur upload gambar
├── foundin-blog.html       → Halaman blog
├── foundin-about.html      → Halaman tentang kami
├── foundin-help.html       → Halaman bantuan & FAQ
└── style.css              → File CSS lengkap
```

## ✨ Fitur Lengkap

### 1. **Halaman Beranda** (foundin-index.html)
- Hero section dengan statistik
- Cara kerja (3 langkah)
- Laporan terkini
- Testimoni pengguna
- Call-to-action

### 2. **Halaman Lost & Found** (foundin-lost-found.html)
- ✅ Form barang hilang dengan upload foto
- ✅ Form barang ditemukan dengan upload foto
- ✅ Tab switching (Hilang/Ditemukan)
- ✅ Filter kategori (Semua, Hewan, Barang, Kendaraan, Orang)
- ✅ Preview gambar real-time
- ✅ Tampilan laporan dengan/tanpa foto
- ✅ Dynamic JavaScript (no page reload)

### 3. **Halaman Blog** (foundin-blog.html)
- Grid artikel blog
- Kategori: Tips, Cerita, Panduan
- Newsletter subscription

### 4. **Halaman About** (foundin-about.html)
- Misi perusahaan
- Statistik platform
- Nilai-nilai perusahaan
- Cara kerja detail
- Tim FoundIn
- Informasi kontak

### 5. **Halaman Help** (foundin-help.html)
- Quick links bantuan
- Panduan penggunaan
- FAQ dengan accordion
- Form kontak

## 🎨 Tema & Desain

- **Warna Utama**: Gradient ungu-hijau (#6366f1 → #38A169)
- **Font**: System fonts (optimized for performance)
- **Responsive**: Mobile-first design
- **Animasi**: Smooth transitions

## 🖼️ Fitur Upload Gambar

```javascript
// Preview gambar sebelum upload
- Support: JPG, PNG, HEIC
- Max size: 5MB
- Real-time preview
- Base64 encoding untuk storage
```

## 📱 Kategori Laporan

1. 🐕 **Hewan** - Hewan peliharaan hilang/ditemukan
2. 📦 **Barang** - Barang-barang umum
3. 🚗 **Kendaraan** - Motor, mobil, sepeda
4. 👤 **Orang** - Orang hilang

## 🚀 Cara Menggunakan

1. **Rename files** (hapus prefix "foundin-"):
   ```bash
   mv foundin-index.html index.html
   mv foundin-lost-found.html lost-found.html
   mv foundin-blog.html blog.html
   mv foundin-about.html about.html
   mv foundin-help.html help.html
   ```

2. **Buka index.html** di browser

3. **Deploy** ke hosting pilihan Anda

## 📊 Data Contoh

Website sudah dilengkapi dengan 6 laporan contoh:
- 3 laporan barang hilang
- 3 laporan barang ditemukan
- Mix kategori: Barang, Hewan, Kendaraan

## 🔧 Customization

### Mengubah Warna
Edit di `style.css`:
```css
:root {
  --primary: #6366f1;
  --primary-dark: #4f46e5;
  --primary-light: #818cf8;
  /* ... */
}
```

### Menambah Kategori
Edit di `lost-found.html`:
```html
<option value="🎒 Kategori Baru">🎒 Kategori Baru</option>
```

## 📝 Catatan Penting

- ✅ Sama persis 100% dengan bantucari.id
- ✅ TANPA bagian download aplikasi
- ✅ Semua fitur lengkap
- ✅ Upload gambar berfungsi
- ✅ Filter & search berfungsi
- ✅ Responsive di semua device
- ✅ JavaScript vanilla (no framework)
- ✅ No external dependencies

## 🎯 Keunggulan

1. **Clean Code** - Well-structured HTML/CSS/JS
2. **Fast Loading** - Optimized assets
3. **SEO Friendly** - Semantic HTML
4. **Accessible** - ARIA labels
5. **Modern Design** - Professional UI/UX

## 📞 Support

Untuk pertanyaan atau bantuan:
- Email: hello@foundin.id
- WhatsApp: +62 812 3456 7890

---

**© 2026 FoundIn. All Rights Reserved.**

Website ini dibuat dengan 💜 untuk membantu sesama menemukan barang yang hilang.