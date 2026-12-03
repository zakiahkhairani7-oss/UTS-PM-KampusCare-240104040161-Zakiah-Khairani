# KampusCare

Aplikasi Android untuk mencatat dan mengelola temuan fasilitas kampus (lampu padam, kursi rusak, jaringan bermasalah, kebersihan ruangan, dan sejenisnya) langsung di perangkat pengguna. Proyek ini dibangun untuk memenuhi Ujian Tengah Semester (UTS) mata kuliah **Pemrograman Mobile**.

## Identitas

| Komponen | Keterangan |
|---|---|
| Nama | Zakiah Khairani |
| NIM | 240104040161 |
| Kelas | TI 24 B |
| Program Studi | Teknologi Informasi |
| Mata Kuliah | Pemrograman Mobile |
| Dosen Pengampu | Muhayat, M.IT |
| Institusi | Fakultas Dakwah dan Ilmu Komunikasi, UIN Antasari Banjarmasin |
| Nama Paket | `id.antasari.kampuscare` |

## Versi Alat dan Lingkungan Pengembangan

| Komponen | Keterangan |
|---|---|
| Bahasa & UI | Kotlin, XML Views, ViewBinding, Material Components |
| Penyimpanan Lokal | Room (skema versi 1, `exportSchema = true`) dan SharedPreferences |
| Versi Pustaka & Plugin | AGP, Kotlin, Room, Material, Lifecycle (lihat `gradle/libs.versions.toml`) |
| Konfigurasi SDK | `compileSdk`, `targetSdk`, `minSdk` (lihat `app/build.gradle.kts`) |
| Perangkat Uji | Emulator Pixel 8, Android 14 (API 34) |
| Alat Bantu | Android Studio, Logcat, `adb`, DB Browser for SQLite |

## Cara Menjalankan Proyek

1. *Clone* repositori ini, lalu buka folder **`KampusCare`** di Android Studio.
2. Tunggu proses **Gradle Sync** selesai (pastikan koneksi internet aktif untuk mengunduh dependensi).
3. Pilih emulator (disarankan **Pixel 8, API 34**) atau sambungkan perangkat Android fisik dengan *USB Debugging* aktif.
4. Klik tombol **Run** (`Shift + F10`) di Android Studio, atau bangun APK debug melalui terminal:
   ```bash
   ./gradlew assembleDebug      # Windows: gradlew.bat assembleDebug
   ```
5. Berkas APK hasil *build* tersedia pada direktori `app/build/outputs/apk/debug/`.

> **Catatan:** Berkas `local.properties` dibuat otomatis oleh Android Studio sesuai lokasi Android SDK di komputer lokal sehingga dikecualikan melalui `.gitignore`.

## Fitur Utama

* **Beranda:** Menampilkan identitas aplikasi, ringkasan fungsi, jumlah catatan tersimpan yang dibaca langsung dari database Room, serta tombol **Tambah Catatan**.
* **Daftar Catatan:** Menampilkan daftar catatan berbasis `RecyclerView` (judul, *chip* kategori, lokasi, dan waktu pembuatan), tampilan panduan saat daftar kosong (*empty state*), serta tombol *Floating Action Button* (FAB) untuk menambah catatan.
* **Rincian Catatan:** Menampilkan seluruh informasi catatan secara lengkap, indikator status *Tersimpan di perangkat*, serta tombol **Ubah** dan **Hapus** (dilengkapi dialog konfirmasi).
* **Formulir Tambah/Ubah:** Menyediakan input judul, kategori, lokasi, dan deskripsi dengan validasi per-kolom serta tombol **Simpan ke Perangkat**.
* **Pengaturan:** Menyediakan pengaturan urutan tampilan daftar (**Terbaru lebih dulu** atau **Terlama lebih dulu**) yang disimpan menggunakan `SharedPreferences`, serta informasi identitas pengembang.

### Aturan Validasi Input

| Field | Ketentuan |
|---|---|
| **Judul** | Wajib diisi, `3–100` karakter setelah spasi tepi dihapus *(diperbarui dari `5–100` karakter)* |
| **Kategori** | Wajib dipilih dari daftar kategori valid: `Penerangan`, `Kebersihan`, `Perabot`, `Jaringan`, dan `Lainnya` |
| **Lokasi** | Wajib diisi, `3–80` karakter setelah spasi tepi dihapus |
| **Deskripsi** | Wajib diisi, `20–500` karakter setelah spasi tepi dihapus |

## Struktur Aplikasi

Aplikasi menerapkan arsitektur berlapis: **`Activity / Fragment` → `ViewModel` → `Repository` → `DAO / Room`**, sedangkan `SharedPreferences` digunakan khusus untuk menyimpan preferensi urutan daftar.

```text
app/src/main/java/id/antasari/kampuscare/
├── MainActivity.kt                     # Induk Fragment + Bottom Navigation
├── KampusCareViewModelFactory.kt       # Factory injeksi dependensi ViewModel
├── data/
│   ├── local/
│   │   ├── AppDatabase.kt              # Konfigurasi Room Database (singleton)
│   │   ├── CatatanDao.kt               # Operasi CRUD & query terurut
│   │   ├── CatatanEntity.kt            # Definisi tabel catatan_fasilitas
│   │   └── PreferensiManager.kt        # Pengelolaan urutan daftar di SharedPreferences
│   └── repository/
│       └── CatatanRepository.kt        # Validasi input, akses DAO, dan pengelolaan urutan
└── ui/
    ├── beranda/                        # BerandaFragment, BerandaViewModel
    ├── daftar/                         # DaftarFragment, DaftarViewModel, CatatanAdapter
    ├── rincian/                        # RincianFragment, RincianViewModel
    ├── form/                           # FormActivity, FormViewModel
    └── pengaturan/                     # PengaturanFragment, PengaturanViewModel
```

* **Penyimpanan Data:** Seluruh catatan disimpan pada tabel `catatan_fasilitas` (kolom `id`, `judul`, `kategori`, `lokasi`, `deskripsi`, `waktuDibuat`).
* **Skema Room:** Hasil ekspor skema database tersimpan pada direktori `app/schemas/`.

## Ringkasan Hasil Pengujian

Pengujian fungsional dan nonfungsional dilakukan secara manual pada emulator **Pixel 8 (API 34)** mencakup 15 skenario wajib (`U01–U15`) serta uji ulang pascaperubahan batas validasi judul:

| ID | Skenario Pengujian | Hasil |
|---|---|---|
| U01 | Membuka aplikasi tanpa catatan | Lulus |
| U02 | Menyimpan formulir kosong atau tidak valid | Lulus |
| U03 | Menambah catatan valid | Lulus |
| U04 | Menambah lima catatan | Lulus |
| U05 | Memilih item daftar | Lulus |
| U06 | Mengubah catatan | Lulus |
| U07 | Membatalkan penghapusan | Lulus |
| U08 | Mengonfirmasi penghapusan | Lulus |
| U09 | Mengganti urutan daftar | Lulus |
| U10 | *Force stop* setelah operasi selesai, lalu buka ulang | Lulus |
| U11 | Rotasi layar saat mengisi atau menyunting | Lulus |
| U12 | Navigasi dan tombol *Back* | Lulus |
| U13 | Layar sempit, *landscape*, *font* besar, dan *keyboard* | Lulus *(setelah perbaikan)* |
| U14 | Mode pesawat dan ketukan simpan berulang | Lulus |
| U15 | Membuka ID yang tidak ditemukan (skenario terkontrol) | Lulus |

* **Status Keseluruhan:** **15 dari 15 skenario dinyatakan lulus.**
* **Temuan & Perbaikan:** Pada pengujian awal `U13`, *keyboard* pada mode *landscape* membuka editor input layar penuh yang menutupi formulir. Masalah tersebut telah diperbaiki dengan menyesuaikan konfigurasi *input method* pada layout formulir, dan uji ulang `U13` dinyatakan lulus.
* **Perubahan Kecil & Uji Ulang:** Batas minimum validasi kolom **Judul** pada `CatatanRepository.kt` diturunkan dari `5–100` menjadi `3–100` karakter dan telah diuji ulang menggunakan judul 4 karakter (`Wifi`) dengan hasil tersimpan dengan baik.

## Keterbatasan

* Data catatan hanya tersimpan secara lokal di satu perangkat, belum mendukung pencadangan (*backup*) maupun sinkronisasi *cloud*.
* Belum tersedia fitur pencarian catatan, filter berdasarkan kategori, maupun lampiran foto.
* Pengurutan daftar hanya mendukung dua opsi (*Terbaru* dan *Terlama*).
* Pengujian dilakukan secara manual pada satu konfigurasi emulator (Pixel 8, API 34); pengujian otomatis (*instrumented test*) maupun pengujian langsung pada perangkat fisik belum disertakan.

## Catatan Tambahan

Folder `KampusCare/` pada repositori ini juga menyertakan salinan berkas database (`kampuscare_database.db` beserta berkas `-shm` dan `-wal`) serta folder `Screenshots/` sebagai dokumentasi bukti pengujian pada **DB Browser for SQLite** dan laporan UTS.