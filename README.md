# App Hub — BKPSDM Kota Pekalongan

Portal terpusat untuk semua aplikasi internal staf Renval.

## Struktur File

```
app-hub/
├── index.html      ← Halaman utama (semua UI ada di sini)
├── apps.json       ← Data seed awal (hanya dipakai saat pertama kali)
├── vercel.json     ← Konfigurasi deploy Vercel
└── README.md
```

## Cara Deploy ke Vercel

### Opsi 1 — Via GitHub (Direkomendasikan)
1. Upload folder `app-hub/` ke repositori GitHub
2. Buka [vercel.com](https://vercel.com) → **Add New Project**
3. Pilih repositori tersebut
4. Klik **Deploy** — selesai!

### Opsi 2 — Via Vercel CLI
```bash
npm i -g vercel
cd app-hub
vercel
```

## Cara Pakai

- **Tambah Aplikasi**: Klik tombol **＋ Tambah Aplikasi** di pojok kanan atas
- **Filter Kategori**: Klik kategori di sidebar kiri
- **Cari**: Ketik di kolom pencarian di header
- **Edit/Hapus**: Hover pada kartu aplikasi, muncul tombol ✏️ dan 🗑️

## Catatan Teknis

- Database berbasis `localStorage` browser — data tersimpan di perangkat masing-masing
- Data seed awal dibaca dari `apps.json` (hanya sekali saat pertama buka)
- Tidak butuh backend / server — murni static site
- Untuk berbagi data antar perangkat, pertimbangkan upgrade ke Supabase/Firebase nantinya
