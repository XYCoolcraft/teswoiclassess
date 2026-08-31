# Website Kelas XII IPA 1

Website resmi kelas dengan sistem role-based access, dibangun menggunakan **Next.js (App Router)** + **Tailwind CSS** + **JSON local database**.

## Fitur

- 🏠 **Beranda** modern dengan hero, statistik, dan pengumuman terbaru
- 📢 **Pengumuman** dengan kategori & pin
- 👥 **Anggota Kelas** + struktur organisasi
- 📅 **Jadwal Pelajaran** per hari
- 🖼️ **Galeri** (placeholder)
- ℹ️ **Tentang Kelas**
- 🔐 **Login & Dashboard** berbasis role
- 🛡️ **Role-based permissions**:
  - **Developer** — full access
  - **Guru** — pengumuman, jadwal
  - **Ketua Kelas** — pengumuman, anggota
  - **Sekretaris** — pengumuman, absensi

## Teknologi

- Next.js 16 (App Router)
- TypeScript
- Tailwind CSS v4
- Lucide React (icons)
- JSON file database (`/data/*.json`)
- LocalStorage untuk session auth

## Akun Demo

| Role          | Username    | Password  |
|---------------|-------------|-----------|
| Developer     | developer   | dev123    |
| Guru          | guru        | guru123   |
| Ketua Kelas   | ketua       | ketua123  |
| Sekretaris    | sekretaris  | sekre123  |

## Menjalankan

```bash
cd class-website
npm install
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000)

## Struktur Folder

```
src/
├── app/                 # Pages & API routes
│   ├── api/             # Backend API (JSON CRUD)
│   ├── dashboard/
│   ├── login/
│   ├── pengumuman/
│   ├── anggota/
│   ├── jadwal/
│   ├── galeri/
│   └── tentang/
├── components/          # Navbar, Footer
├── context/             # AuthContext
├── lib/                 # db.ts, utils.ts
└── types/               # TypeScript interfaces
data/                    # JSON database files
```

## Catatan

Database disimpan di folder `data/` sebagai file JSON. Session login disimpan di `localStorage` browser.
