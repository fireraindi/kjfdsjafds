# 📋 ISSUE: Company Profile Website — Legal Consultant

> **Assignee:** Junior Programmer / AI Agent  
> **Tech Stack:** SvelteKit + Tailwind CSS v3  
> **Priority:** High  
> **Labels:** `frontend` `svelte` `tailwind` `company-profile` `hukum`

---

## 📌 Deskripsi Proyek

Buat **Company Profile Website** untuk perusahaan **Konsultan Hukum (Legal Consultant)**.  
Website ini adalah wajah digital perusahaan — menampilkan identitas, portofolio kasus, struktur tim, dan kontak secara profesional.

- **Tema:** Hukum — berwibawa, terpercaya, profesional
- **Warna Utama:** Biru tua `#1E3A5F` + Orange `#F97316`
- **Tipe:** Single Page Application (SPA) dengan smooth scroll antar section
- **Data:** Gunakan **dummy data** (hardcoded di file JS)
- **Logo:** File `logo.png` ada di **root project** → salin ke `static/logo.png`

---

## 🎨 Design Guidelines

| Item | Value |
|------|-------|
| Warna Primer | `#1E3A5F` (biru tua) |
| Warna Aksen | `#F97316` (orange) |
| Background | `#F8FAFC` (abu sangat terang) |
| Font Heading | `Playfair Display` (Google Fonts) |
| Font Body | `Inter` (Google Fonts) |
| Style | Modern, clean, professional, mobile-first |
| Animasi | Fade-in saat elemen masuk viewport |

---

## 📄 Konten Website (5 Section Utama)

### Section 1 — Hero
- Logo perusahaan (`/logo.png`)
- Nama: **"Pratama & Associates Law Firm"**
- Moto: *"Keadilan Adalah Komitmen Kami"*
- Owner: **H. Budi Pratama, S.H., M.H.** — Founding Partner
- Foto owner (placeholder: `https://picsum.photos/seed/owner/400/400`)
- Tombol CTA → scroll ke Contact

### Section 2 — Portofolio
Filter tab per kategori + card list (min. 3 item per kategori):

| Kategori | Key |
|----------|-----|
| Kasus Hukum Pidana | `pidana` |
| Kasus Hukum Perdata | `perdata` |
| Kasus Hukum Tata Usaha Negara | `tun` |
| Kasus Hukum Perpajakan | `pajak` |
| Pembuatan Akta Perusahaan | `akta` |

Setiap card: **Judul Kasus**, **Tahun**, **Deskripsi**, **Status** (Menang/Selesai)

### Section 3 — About
- **Sejarah:** Perusahaan berdiri 2010, 500+ kasus ditangani
- **Visi:** Menjadi kantor hukum terdepan di Indonesia
- **Misi:** List 4 poin dengan icon centang
- **Goals/Stats:** 500+ Kasus | 14 Tahun | 20+ Tim | 98% Puas Klien

### Section 4 — Struktur Organisasi
Tampilkan card tim dengan foto placeholder, nama, jabatan, spesialisasi:
- Founding Partner: H. Budi Pratama, S.H., M.H.
- Senior Partner: Dr. Siti Rahayu (Perdata) & Ahmad Fauzi (Perusahaan)
- Associate: Rini (Pidana), Deni (TUN), Maya (Pajak)
- Support: Admin & Keuangan, Legal Research, Client Relations

### Section 5 — Contact
- Alamat, Telepon, WhatsApp, Email, Jam Operasional
- Form: Nama, Email, Telepon, Pesan → Submit → alert sukses (no backend)
- Embed placeholder peta

---

## 📁 Struktur Folder

```
/
├── static/
│   └── logo.png
├── src/
│   ├── lib/
│   │   ├── components/
│   │   │   ├── Navbar.svelte
│   │   │   ├── Footer.svelte
│   │   │   ├── HeroSection.svelte
│   │   │   ├── PortfolioSection.svelte
│   │   │   ├── PortfolioCard.svelte
│   │   │   ├── AboutSection.svelte
│   │   │   ├── OrgSection.svelte
│   │   │   ├── TeamCard.svelte
│   │   │   └── ContactSection.svelte
│   │   └── data/
│   │       ├── portfolio.js
│   │       ├── team.js
│   │       └── company.js
│   ├── routes/
│   │   ├── +layout.svelte
│   │   └── +page.svelte
│   └── app.css
├── tailwind.config.js
├── svelte.config.js
└── package.json
```

---

## ✅ Task List Teknis

### PHASE 1 — Setup Project

- [ ] **1.1** Init SvelteKit project
  ```bash
  npx sv create ./ --template minimal --no-add-ons
  ```

- [ ] **1.2** Install & konfigurasi Tailwind CSS v3
  ```bash
  npm install -D tailwindcss postcss autoprefixer
  npx tailwindcss init -p
  ```

- [ ] **1.3** Edit `tailwind.config.js` — tambahkan warna custom & font:
  ```js
  theme: {
    extend: {
      colors: {
        primary: { DEFAULT: '#1E3A5F', light: '#2E5490' },
        accent:  { DEFAULT: '#F97316', light: '#FB923C' },
      },
      fontFamily: {
        heading: ['"Playfair Display"', 'serif'],
        body: ['Inter', 'sans-serif'],
      },
    },
  },
  content: ['./src/**/*.{html,js,svelte,ts}'],
  ```

- [ ] **1.4** Tambahkan Google Fonts di `src/app.html`:
  ```html
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Playfair+Display:wght@400;600;700&display=swap" rel="stylesheet">
  ```

- [ ] **1.5** Tambahkan Tailwind directives ke `src/app.css`:
  ```css
  @tailwind base;
  @tailwind components;
  @tailwind utilities;
  ```

- [ ] **1.6** Salin `logo.png` dari root ke `static/logo.png`

- [ ] **1.7** Buat file dummy data di `src/lib/data/`:

  **`portfolio.js`**
  ```js
  export const portfolioItems = [
    { id:1, category:'pidana', title:'Pembelaan Kasus Penggelapan Dana', year:2023, description:'Membuktikan ketidakbersalahan klien dalam kasus penggelapan Rp 2,5M.', status:'Menang' },
    { id:2, category:'pidana', title:'Kasus Penipuan Investasi Bodong', year:2022, description:'Mendampingi korban penipuan, berhasil mendapatkan ganti rugi penuh.', status:'Selesai' },
    { id:3, category:'pidana', title:'Perkara KDRT', year:2024, description:'Perlindungan hukum hingga putusan pengadilan.', status:'Menang' },
    { id:4, category:'perdata', title:'Sengketa Tanah 5 Ha', year:2023, description:'Penyelesaian sengketa kepemilikan tanah antara dua keluarga.', status:'Menang' },
    { id:5, category:'perdata', title:'Gugatan Wanprestasi Kontrak', year:2022, description:'Memenangkan gugatan dan mendapat ganti kerugian klien.', status:'Menang' },
    { id:6, category:'perdata', title:'Kasus Perceraian & Hak Asuh', year:2024, description:'Pendampingan proses perceraian dan hak asuh anak.', status:'Selesai' },
    { id:7, category:'tun', title:'Gugatan IMB Ilegal', year:2023, description:'Berhasil membatalkan IMB yang tidak prosedural.', status:'Menang' },
    { id:8, category:'tun', title:'SK Pemberhentian PNS', year:2022, description:'Membatalkan SK pemberhentian yang tidak berdasar hukum.', status:'Menang' },
    { id:9, category:'tun', title:'Sengketa Sertifikat Tanah Ganda', year:2021, description:'Penyelesaian sengketa administrasi di BPN.', status:'Selesai' },
    { id:10, category:'pajak', title:'Keberatan PPh Badan', year:2023, description:'Pengurangan kewajiban pajak klien melalui keberatan resmi.', status:'Menang' },
    { id:11, category:'pajak', title:'Sengketa PPN Rp 1,8M', year:2022, description:'Memenangkan sengketa PPN di Pengadilan Pajak.', status:'Menang' },
    { id:12, category:'pajak', title:'Pendampingan Pemeriksaan Pajak', year:2024, description:'Minimalisasi koreksi fiskal dalam pemeriksaan perusahaan.', status:'Selesai' },
    { id:13, category:'akta', title:'Pendirian PT Startup Teknologi', year:2024, description:'Akta pendirian PT + legalitas lengkap untuk startup.', status:'Selesai' },
    { id:14, category:'akta', title:'Perubahan Anggaran Dasar', year:2023, description:'Perubahan AD/ART sesuai regulasi terbaru.', status:'Selesai' },
    { id:15, category:'akta', title:'Pembuatan Akta CV & NIB', year:2022, description:'Pengurusan akta CV, NPWP, NIB, perizinan terintegrasi.', status:'Selesai' },
  ];
  ```

  **`team.js`**
  ```js
  export const teamMembers = [
    { id:1, name:'H. Budi Pratama, S.H., M.H.', role:'Founding Partner', specialization:'Hukum Pidana & Perdata', level:'founding', photo:'https://picsum.photos/seed/budi/200/200' },
    { id:2, name:'Dr. Siti Rahayu, S.H., LL.M.', role:'Senior Partner', specialization:'Hukum Perdata & Keluarga', level:'senior', photo:'https://picsum.photos/seed/siti/200/200' },
    { id:3, name:'Ahmad Fauzi, S.H., M.Kn.', role:'Senior Partner', specialization:'Hukum Perusahaan & Notariat', level:'senior', photo:'https://picsum.photos/seed/ahmad/200/200' },
    { id:4, name:'Rini Wulandari, S.H.', role:'Associate Lawyer', specialization:'Hukum Pidana', level:'associate', photo:'https://picsum.photos/seed/rini/200/200' },
    { id:5, name:'Deni Kusuma, S.H.', role:'Associate Lawyer', specialization:'Hukum TUN', level:'associate', photo:'https://picsum.photos/seed/deni/200/200' },
    { id:6, name:'Maya Sari, S.H.', role:'Associate Lawyer', specialization:'Hukum Pajak', level:'associate', photo:'https://picsum.photos/seed/maya/200/200' },
  ];
  ```

  **`company.js`**
  ```js
  export const company = {
    name: 'Pratama & Associates Law Firm',
    motto: 'Keadilan Adalah Komitmen Kami',
    owner: 'H. Budi Pratama, S.H., M.H.',
    ownerTitle: 'Founding Partner',
    ownerPhoto: 'https://picsum.photos/seed/owner/400/400',
    founded: 2010,
    history: 'Pratama & Associates didirikan pada 2010 oleh H. Budi Pratama, S.H., M.H. dari kepedulian terhadap minimnya akses masyarakat pada layanan hukum berkualitas. Selama lebih dari satu dekade, kami menangani 500+ kasus di berbagai bidang hukum.',
    vision: 'Menjadi kantor hukum terdepan di Indonesia yang berintegritas, profesional, dan memberikan keadilan bagi semua lapisan masyarakat.',
    missions: [
      'Memberikan layanan hukum berkualitas tinggi dengan harga terjangkau',
      'Mengedepankan integritas dan etika profesi dalam setiap kasus',
      'Meningkatkan kesadaran hukum masyarakat melalui edukasi',
      'Membangun kepercayaan melalui transparansi dan komunikasi baik',
    ],
    stats: [
      { value: '500+', label: 'Kasus Ditangani' },
      { value: '14', label: 'Tahun Pengalaman' },
      { value: '20+', label: 'Tim Profesional' },
      { value: '98%', label: 'Klien Puas' },
    ],
    address: 'Jl. Sudirman No. 45, Lantai 8, Jakarta Pusat 10220',
    phone: '+62 21 5555-1234',
    whatsapp: '6281234567890',
    email: 'info@pratama-lawfirm.co.id',
    hours: 'Senin – Jumat, 08.00 – 17.00 WIB',
  };
  ```

- [ ] **1.8** Verifikasi `npm run dev` jalan di `localhost:5173` tanpa error

---

### PHASE 2 — Komponen Global

- [ ] **2.1** Buat `Navbar.svelte`
  - Logo kiri, link navigasi tengah, tombol "Konsultasi Gratis" kanan
  - Fixed/sticky, background putih + shadow saat di-scroll
  - Hamburger menu untuk layar mobile (`<768px`)
  - Link: `#hero` | `#portfolio` | `#about` | `#tim` | `#contact`

- [ ] **2.2** Buat `Footer.svelte`
  - 3 kolom: Logo+tagline | Navigasi cepat | Info kontak
  - Background `primary` biru tua, teks putih
  - Copyright: `© 2025 Pratama & Associates Law Firm`

- [ ] **2.3** Rakit `+layout.svelte` (import Navbar, Footer, global CSS)

- [ ] **2.4** Rakit `+page.svelte` (susun semua section dengan id masing-masing)

---

### PHASE 3 — Implementasi Section

- [ ] **3.1** Buat `HeroSection.svelte` (`id="hero"`)
  - Background: gradient biru tua ke biru gelap
  - Layout 2 kolom: foto owner (kiri) + teks (kanan), stack di mobile
  - Moto dengan font `Playfair Display`, garis bawah orange
  - Animasi: `svelte/transition` fade atau CSS `@keyframes`
  - Tombol CTA orange → `href="#contact"`

- [ ] **3.2** Buat `PortfolioSection.svelte` + `PortfolioCard.svelte` (`id="portfolio"`)
  - 5 tombol filter tab kategori (aktif = bg orange, tidak aktif = outline biru)
  - `let activeCategory = 'pidana'`
  - `$: filtered = portfolioItems.filter(i => i.category === activeCategory)`
  - Card: judul, tahun, deskripsi, badge status (hijau=Menang, abu=Selesai)
  - Transisi kartu saat filter berubah: `{#each filtered (item.id)} <div in:fade>`

- [ ] **3.3** Buat `AboutSection.svelte` (`id="about"`)
  - Sejarah: paragraf naratif dengan highlight angka warna orange
  - Visi: box biru tua dengan border orange, teks putih, font italic
  - Misi: list dengan icon centang orange (`✓`) per poin
  - Stats: 4 kotak besar angka tebal + label kecil, bg biru tua, teks putih

- [ ] **3.4** Buat `OrgSection.svelte` + `TeamCard.svelte` (`id="tim"`)
  - `TeamCard`: foto bulat, nama bold, jabatan warna orange, spesialisasi
  - Layout: Founding Partner full-width center → Senior 2 kolom → Associate 3 kolom
  - Garis konektor opsional (CSS border/line)

- [ ] **3.5** Buat `ContactSection.svelte` (`id="contact"`)
  - Kolom kiri: info kontak (ikon + teks), link WhatsApp button hijau
  - Kolom kanan: form (Nama, Email, Telepon, Pesan textarea, tombol Kirim)
  - Submit handler: `e.preventDefault()` → `alert('Pesan terkirim! Kami akan menghubungi Anda segera.')`
  - Validasi: semua field `required`, email format check

---

### PHASE 4 — Polish & Responsive

- [ ] **4.1** Cek breakpoint: mobile (`320px`), tablet (`768px`), desktop (`1280px`)
- [ ] **4.2** Semua warna HARUS pakai class Tailwind dari config (`text-primary`, `bg-accent`, dll.)
- [ ] **4.3** Tambahkan scroll animation via Intersection Observer atau library `svelte-intersection-observer`
- [ ] **4.4** Cek aksesibilitas: `alt` pada `<img>`, `aria-label` pada tombol icon
- [ ] **4.5** Tambahkan meta SEO di `src/app.html`:
  ```html
  <meta name="description" content="Pratama & Associates Law Firm — Konsultan Hukum Terpercaya di Indonesia">
  <meta property="og:title" content="Pratama & Associates Law Firm">
  <meta property="og:image" content="/logo.png">
  ```

---

### PHASE 5 — Testing

- [ ] **5.1** Jalankan `npm run build` — tidak boleh ada error

- [ ] **5.2** Smoke test manual di browser:
  - [ ] Logo tampil benar di Navbar dan Hero
  - [ ] Semua link Navbar scroll ke section yang benar
  - [ ] Filter portofolio bekerja di semua 5 kategori
  - [ ] Form contact menampilkan pesan sukses saat submit
  - [ ] Tampilan mobile normal (DevTools → Toggle Device Toolbar)
  - [ ] Tidak ada broken image / 404 asset

- [ ] **5.3** *(Opsional)* Automated test dengan Playwright:
  ```bash
  npm install -D @playwright/test
  npx playwright install chromium
  ```
  Buat `tests/smoke.test.js`:
  ```js
  import { test, expect } from '@playwright/test';
  test('homepage loads correctly', async ({ page }) => {
    await page.goto('http://localhost:5173');
    await expect(page.locator('nav')).toBeVisible();
    await expect(page.locator('#hero')).toBeVisible();
    await expect(page.locator('#portfolio')).toBeVisible();
    await expect(page.locator('#about')).toBeVisible();
    await expect(page.locator('#tim')).toBeVisible();
    await expect(page.locator('#contact')).toBeVisible();
  });
  test('portfolio filter works', async ({ page }) => {
    await page.goto('http://localhost:5173');
    await page.click('[data-category="perdata"]');
    const cards = page.locator('.portfolio-card');
    await expect(cards).toHaveCount(3);
  });
  test('contact form submits', async ({ page }) => {
    await page.goto('http://localhost:5173');
    await page.fill('#nama', 'Test User');
    await page.fill('#email', 'test@example.com');
    await page.fill('#telepon', '08123456789');
    await page.fill('#pesan', 'Test pesan dari playwright');
    page.on('dialog', d => d.accept());
    await page.click('button[type="submit"]');
  });
  ```
  Jalankan: `npx playwright test`

- [ ] **5.4** Fix semua error/warning yang ditemukan sebelum dianggap selesai

---

## 🚀 Cara Menjalankan

```bash
# Install dependencies
npm install

# Development server
npm run dev
# → http://localhost:5173

# Build produksi
npm run build

# Preview build
npm run preview
```

---

## ⚠️ Catatan Penting untuk Implementor

1. **Urutan phase WAJIB diikuti** — jangan loncat ke phase berikutnya sebelum phase sebelumnya selesai.
2. **`id` section wajib ada**: `id="hero"`, `id="portfolio"`, `id="about"`, `id="tim"`, `id="contact"` agar navigasi bekerja.
3. **Logo** → salin `logo.png` dari root ke `static/logo.png`. Di SvelteKit, file di `static/` diakses via `/logo.png`.
4. **Jangan hardcode warna hex** di komponen — selalu gunakan class Tailwind (`text-primary`, `bg-accent`, dll.).
5. **Commit per phase** — `git commit` setelah tiap phase agar mudah rollback jika ada masalah.
6. **Data dummy** di `src/lib/data/` — mudah diganti data asli nantinya tanpa ubah komponen.

---

## 📎 Referensi

| Resource | Link |
|----------|------|
| SvelteKit Docs | https://kit.svelte.dev/docs |
| Tailwind CSS v3 | https://tailwindcss.com/docs |
| Google Fonts | https://fonts.google.com |
| Playwright Docs | https://playwright.dev |
| Placeholder Images | https://picsum.photos |