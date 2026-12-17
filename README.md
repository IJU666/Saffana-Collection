# Sistem Pencatatan Keuangan dan Stok Gudang: Safana Collection

Aplikasi Android untuk pencatatan keuangan dan stok gudang UMKM konveksi **Safana Collection** (Desa Cibiru Wetan, Kec. Cileunyi, Kab. Bandung).

Proyek Tugas Besar UTS Digitalisasi UMKM (IF00131), Teknik Informatika, Universitas Muhammadiyah Bandung. Kelas A, Kelompok 6, Semester Ganjil 2026/2027.

## Tim

| Nama | NIM | Peran |
|------|-----|-------|
| Fauzi Maulana Akbar | 230102049 | Ketua |
| Daffa Aqyla Riyadi | 230102031 | Anggota |
| Fachri Fatrian Nugraha | 230102041 | Anggota |

Dosen pengampu: Taufik Rahmat Kurniawan, S.Kom., M.T.

## Deskripsi

Mengganti pencatatan manual (buku dan nota) dengan aplikasi mobile yang mencakup:

- Pencatatan pemasukan dan pengeluaran, riwayat transaksi, serta laba rugi otomatis (harian/mingguan/bulanan)
- Master barang (bahan baku dan barang jadi), stok masuk/keluar, kartu stok, dan stock opname
- Peringatan stok menipis dan dashboard grafik
- Rekap kas dan ekspor laporan PDF/Excel
- Log perubahan data (`log_perubahan`) untuk setiap ubah/hapus

## Tech Stack

- **Frontend:** Flutter (Android 8+)
- **Database:** Cloud Firestore (cache offline, sinkron real-time)
- **Backend/Security:** Firebase (Spark/free tier), Security Rules
- **Desain:** Figma

## Ruang Lingkup

Di luar cakupan: IoT/RFID, iOS/web, akuntansi lengkap (neraca, pajak, SAK EMKM), payroll, multi-cabang, integrasi marketplace.

## Setup

```bash
git clone <repo-url>
cd <repo-folder>
flutter pub get
flutter run
```

> Konfigurasi Firebase (`google-services.json`) perlu ditambahkan ke `android/app/`.

## Lisensi

Proyek akademik, tidak untuk distribusi komersial.