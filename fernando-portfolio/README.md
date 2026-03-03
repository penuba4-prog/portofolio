# Fernando Kie — Portfolio Website

## Struktur Folder

```
fernando-portfolio/
├── index.html              # Halaman utama (single-page)
├── README.md               # Dokumentasi ini
└── assets/
    ├── css/
    │   └── style.css       # Semua styling
    ├── js/
    │   └── main.js         # Semua interaksi & logika
    ├── img/                # (opsional) Tambahkan foto/gambar di sini
    └── pdf/                # (opsional) Tambahkan CV PDF di sini

```

## Cara Deploy ke GitHub Pages (GRATIS)

### Langkah 1 — Buat Repository GitHub
1. Buka https://github.com dan login
2. Klik **"New repository"**
3. Nama repository: `portofolio` (atau nama lain)
4. Set ke **Public**
5. Klik **"Create repository"**

### Langkah 2 — Upload File
**Via GitHub Web (tanpa Git):**
1. Di halaman repo baru, klik **"uploading an existing file"**
2. Upload semua file dan folder (index.html + folder assets/)
3. Klik **"Commit changes"**

**Via Git (lebih cepat):**
```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/USERNAME/portofolio.git
git push -u origin main
```

### Langkah 3 — Aktifkan GitHub Pages
1. Di repository, klik **Settings**
2. Scroll ke **"Pages"** di sidebar kiri
3. Source: pilih **"Deploy from a branch"**
4. Branch: **main** / folder: **/ (root)**
5. Klik **Save**

### Langkah 4 — Akses Website
Setelah 1-2 menit, website bisa diakses di:
```
https://USERNAME.github.io/portofolio/
```
Ganti `USERNAME` dengan username GitHub kamu.

---

## Kustomisasi

### Ganti Foto Profil
- Tambahkan foto ke `assets/img/foto.jpg`
- Di `index.html`, ganti div `.avatar-placeholder` dengan tag `<img>`

### Tambah CV PDF
- Simpan CV di `assets/pdf/Fernando-CV.pdf`
- Update link di index.html (cari `href="assets/pdf/..."`

### Update Konten
- Edit langsung di `index.html` untuk teks
- Edit `assets/css/style.css` untuk warna/tampilan

### Ganti Warna Aksen
Di `style.css`, ubah CSS variable:
```css
--accent: #6c63ff;     /* warna utama (ungu) */
--accent2: #a78bfa;    /* warna sekunder */
--accent3: #38bdf8;    /* warna biru */
```

---

## Fitur Website
- Dark / Light mode toggle
- Typewriter effect pada hero
- Smooth scroll navigation
- Project filter (Web Dev / Design / Tech)
- Blog modal dengan artikel lengkap
- Contact form (redirect ke email)
- Responsive untuk semua perangkat
- Animasi scroll reveal
- Loader screen

---

Built with pure HTML, CSS, and Vanilla JS — no frameworks needed!
