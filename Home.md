![alt](https://github.com/Meyshuu/mamak-store/blob/main/public/banners.png?raw=true)
# 1. Introduction
### Overview

Mamak-Store adalah website sederhana menggunakan Node.js (server.js) untuk menyajikan file statis dari folder public/. Semua frontend menggunakan HTML, CSS, dan JavaScript murni, tanpa framework.  

Repository: [Repo Github](https://github.com/Meyshuu/mamak-store?utm_source=chatgpt.com)  
Website : [Website Preview](mamak-store.vercel.app)

### Karakteristik:
- Node.js untuk server statis.
- Menggunakan JSON file sebagai data (non-database).
- Semua file frontend berada di folder public/.
- Data tidak persisten, akan reset saat reload.

# 2. Project Requirements
### Software Requirements
- Node.js 18+
- npm
- Git

# 3. Getting Started
### Instalasi & Menjalankan Secara Lokal

Clone repository:
```bash
git clone https://github.com/Meyshuu/mamak-store.git
cd mamak-store
```
Install dependencies:
```nginx
npm install
```
Jalankan server:
```nginx
node server.js
```
Akses di browser:
```nginx
http://localhost:3000
```

# 4. Project Structure
Struktur Folder
```
/mamak-store
│── .gitignore
│── package.json
│── package-lock.json
│── server.js
│── vercel.json
│── reviews.json
│── userData.json
│── /public
      ├── index.html
      └── lainnya...
└── /node_Modules
      ├── Modul yang harus di Instaliasi
```
Penjelasan
- `server.js` → server Node.js yang menyajikan file statis.
- `public/` → HTML, CSS, JS, dan assets untuk frontend.
- `reviews.json` & `userData.json` → file data statis.
- `vercel.json` → konfigurasi deployment.

# 5. Server Architecture
#### server.js

Server Node.js hanya menyajikan file statis dari folder `public/`.

Contoh server.js:
```javascript
const express = require("express");
const app = express();
const PORT = 3000;

app.use(express.static("public"));

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```
Catatan
- Tidak menggunakan database.
- Data statis dari JSON.
- Reload → semua state reset.

# 6. Data Handling
### File Data
- `reviews.json` → data review pengguna
- `userData.json` → data profil pengguna

Contoh struktur JSON:
```JSON
[
  {
    "username": "player1",
    "review": "Game bagus!"
  }
]
```
Flow Data
- JSON dibaca di frontend atau backend.
- Tidak ada mekanisme penyimpanan ulang.
- Reload server → state kembali default.

# 7. Frontend Development
### Teknologi
- HTML, CSS, JavaScript (vanilla)

Folder public/
- Halaman HTML: index.html, dsb.
- Stylesheet: styles.css
- Script JS: scripts.js
- Assets: gambar, icon, library statis.

# 8. UI/UX Design
### Prinsip
- UI sederhana dan cepat dimuat.
- Layout modern (flexbox/grid).
- Desain responsif.
- Asset gambar mendukung tampilan visual webstore.

# 9. Quality Assurance
### Pengujian
- Semua halaman HTML terbuka dan assets ter-load.
- JSON file (`reviews.json`, `userData.json`) terbaca.
- Server.js berjalan tanpa error.
- Browser kompatibilitas: Chrome, Firefox, Edge.

# 10. Deployment
###Deployment ke Vercel
- Repository sudah memiliki `vercel.json`
- Bisa langsung di-deploy ke platform Vercel tanpa Docker.

###Deployment Manual
- Jalankan server secara lokal menggunakan Node.js (`node server.js`)
- Pastikan folder `public/` tersedia.
- Akses di browser: `http://localhost:3000`

# 11. Contributing
### Cara Berkontribusi
1. Fork repository.
2. Buat branch baru:
```bash
git checkout -b feature-nama-fitur
```

3. Commit perubahan.
4. Push ke fork dan buat Pull Request.

### Standar Kode
- HTML rapi.
- CSS Menjadi Satu Dengan HTML.
- JS modular dan terorganisir.
- JSON valid.

# 12. Changelog
```pgsql
v0.0.1 – Initial commit
v0.0.2 – Add reviews.json & userData.json
v0.1.0 – Add public/ assets & structure
v0.2.0 – Improve server.js & Vercel config
```
# 13. Roadmap
- Tambah fitur dynamic review
- Tambah fitur login (non-persistent)
- Tambah UI wishlist/cart (frontend only)
- Tambah animasi UI
- Tambah filtrasi dan pencarian game
- Tambah dokumentasi per-halaman