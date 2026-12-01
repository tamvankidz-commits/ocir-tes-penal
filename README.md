# Kalkulator Penal LSPD

Kalkulator web untuk menghitung total denda dan penjara dari pasal Penal 1 sampai 9 (Grand Country).

## Fitur
- Cari pasal berdasarkan kode atau nama
- Total denda dan penjara dijumlahkan otomatis
- Pasal dengan pilihan jenis (1C, 1Y, 2C, 6L, 7C), tambahan per pelanggaran (1A, 1N, 7A), bill belum dibayar (1B), dan denda manual (6F)
- Penanda sitaan (kendaraan, SIM, senjata, bangunan) dan catatan pasal
- Penanda **wajib interogasi** sesuai pengumuman arrest procedure
- Tombol salin ringkasan

## Cara pakai
Buka `index.html` di browser, atau lewat GitHub Pages.

## Pasang di GitHub Pages
1. Upload semua file ke repository.
2. Buka **Settings > Pages**.
3. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Situs aktif di `https://USERNAME.github.io/NAMA-REPO/`.

## Mengubah data
Semua pasal ada di bagian `PENAL` dalam `index.html`. Daftar pasal wajib interogasi ada di `INTEROGASI_PASAL` dan `INTEROGASI_KODE`.

Format satu pasal: `A("kode","nama",denda,penjara_bulan,"sitaan","catatan",{opsi})`

## Belum ada angka
2A, 2E, dan 5E tidak punya angka denda atau penjara di teks penal, jadi ditampilkan sebagai catatan.

## Lisensi
MIT
