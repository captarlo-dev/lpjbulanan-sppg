# Laporan Bulanan Penggunaan Dana Program MBG TA 2026

Aplikasi web statis untuk penyusunan **Laporan Bulanan Penggunaan Dana Program MBG TA 2026** (Formulir Terpadu SPPG) yang berjalan sepenuhnya di browser tanpa memerlukan backend.

## Fitur Utama

- **Panduan & Status**: Ringkasan KPI (Dana Pemasukan, Total Realisasi, Sisa Anggaran, Total Penerima Manfaat) serta status kelengkapan setiap formulir.
- **Summary & Kop**: Pengaturan Kop Surat & Logo (kiri/kanan), identitas SPPG, rincian keuangan, keterangan penggunaan dana, dan pengesahan penandatangan.
- **Anggaran**: Pencatatan transaksi kas masuk & keluar bulanan dengan perhitungan saldo otomatis serta sinkronisasi ke Summary & Buku Neraca Besar.
- **Penerima Manfaat**: Rekap harian 7 kategori Peserta Didik dan 5 kategori Non Peserta Didik.
- **Buku Neraca Besar**: Pencatatan transaksi real-time berurutan lengkap dengan nomor bukti, debet, kredit, dan saldo berjalan.
- **Impor & Template Excel (`.xlsx` / `.xls` / `.csv`)**: Deteksi otomatis seluruh sheet, format tanggal `DD-MM-YYYY`, dan label penandatangan fleksibel.
- **Simpan Profil Permanen**: Data Kop Surat, Logo, Identitas SPPG, dan Penandatangan tersimpan di `localStorage` browser.
- **Ekspor Dokumen Resmi**: Mendukung ekspor ke **.DOCX** dan **.PDF** dengan pilihan ukuran kertas **A4** dan **F4** (Portrait untuk Summary & Anggaran, Landscape untuk Penerima Manfaat & Buku Neraca Besar).

## Struktur File

```text
laporan-mbg-2026/
├── index.html     # Aplikasi web utama (HTML, CSS, JavaScript)
├── _headers       # Header keamanan & cache untuk Cloudflare Pages
├── _redirects     # Fallback routing untuk Cloudflare Pages
├── .gitignore     # Daftar file yang diabaikan Git
└── README.md      # Dokumentasi proyek & panduan deploy
```

## Cara Upload ke GitHub

Jalankan perintah berikut di dalam folder proyek (`laporan-mbg-2026`):

```bash
git init
git add .
git commit -m "Initial commit: Aplikasi Laporan Bulanan MBG TA 2026"
git branch -M main
git remote add origin https://github.com/USERNAME_ANDA/NAMA_REPO.git
git push -u origin main
```

> Ganti `USERNAME_ANDA` dan `NAMA_REPO` sesuai repository GitHub yang Anda buat.

## Cara Hosting di Cloudflare Pages

1. Buka [Cloudflare Dashboard](https://dash.cloudflare.com/) dan masuk ke menu **Workers & Pages**.
2. Klik **Create** → pilih tab **Pages** → **Connect to Git**.
3. Hubungkan akun GitHub Anda dan pilih repository `NAMA_REPO`.
4. Pada pengaturan build (**Set up builds and deployments**):
   - **Production branch**: `main`
   - **Framework preset**: `None`
   - **Build command**: *(kosongkan)*
   - **Build output directory**: `/` (atau `.`)
5. Klik **Save and Deploy**.
6. Setelah proses selesai (±30 detik), aplikasi Anda akan aktif di domain `https://nama-proyek.pages.dev` (dan dapat dihubungkan ke custom domain Anda).

## Menjalankan Secara Lokal

Cukup buka `index.html` langsung di browser, atau jalankan server lokal sederhana:

```bash
npx serve .
```
