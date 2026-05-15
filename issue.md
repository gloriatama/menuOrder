# Implementasi UI: Splash Screen & Login Screen (Aplikasi Android MenuOrder)

## Deskripsi Tugas
Tugas ini adalah membangun antarmuka pengguna (UI) awal untuk aplikasi Android **MenuOrder** menggunakan **Kotlin** dan **Jetpack Compose**. Target dari tugas ini adalah mengimplementasikan dua layar utama sesuai dengan desain yang telah disediakan:
1. **Splash Screen**
2. **Login Screen**

**PENTING**: Fokus pada akurasi visual (pixel-perfect) berdasarkan mockup desain, termasuk warna, tipografi, dan margin.

## Teknologi & Dependensi Utama
- **Bahasa**: Kotlin
- **UI Framework**: Jetpack Compose (Material Design 3)
- **Navigasi**: Jetpack Navigation Compose (`androidx.navigation:navigation-compose`)
- **Icons**: Material Icons Extended (`androidx.compose.material:material-icons-extended`)

---

## Tahapan Implementasi

### 1. Persiapan Proyek (Project Setup)
- [ ] Inisialisasi proyek Android Studio baru dengan template **Empty Compose Activity**.
- [ ] Sesuaikan package name (misal: `com.example.menuorder`).
- [ ] Tambahkan dependensi `navigation-compose` dan `material-icons-extended` di `build.gradle.kts` (app level).
- [ ] Siapkan **Tema & Warna (Color Palette)** di file `ui/theme/Color.kt`:
  - `PrimaryOrange` = `#FF6827` (Sesuaikan dengan desain).
  - `BackgroundWhite` = `#FFFFFF`.
  - `TextDark` = `#333333`.
  - `TextGray` = `#888888`.
- [ ] Siapkan **Tipografi** kustom jika diperlukan (misalnya menggunakan font yang modern dan clean agar mirip dengan desain).
- [ ] Ekspor/Siapkan aset gambar (simpan di folder `res/drawable`):
  - `ic_logo.xml` atau `.png` (Logo Garpu & Pisau).
  - `img_delivery.png` (Ilustrasi Kurir Motor).
  - `ic_google.xml` & `ic_facebook.xml` (Ikon Sosial Media).
  - Background pattern burger tipis (opsional, untuk background splash screen).

### 2. Implementasi Splash Screen (Screen 1)
- [ ] Buat file baru: `SplashScreen.kt`.
- [ ] Buat composable function `SplashScreen(onNavigateToLogin: () -> Unit)`.
- [ ] Gunakan `Box` atau `Column` dengan background warna `PrimaryOrange`.
- [ ] Di bagian tengah layar:
  - Tampilkan logo di dalam box putih bersudut membulat (`RoundedCornerShape`).
  - Teks **"MenuOrder"** (Warna putih, Bold, ukuran besar).
  - Teks **"Pesan Makanan Favoritmu"** (Warna putih, ukuran reguler).
- [ ] Di bagian bawah layar:
  - Tampilkan `LinearProgressIndicator` (warna track agak transparan, warna progress putih solid).
  - Teks **"MEMUAT LEZATNYA..."** (Warna putih, All Caps, ukuran kecil).
- [ ] Tambahkan `LaunchedEffect` yang memberikan *delay* sekitar 2-3 detik sebelum memanggil fungsi `onNavigateToLogin()`.

### 3. Implementasi Login Screen (Screen 2)
- [ ] Buat file baru: `LoginScreen.kt`.
- [ ] Buat composable function `LoginScreen()`.
- [ ] Gunakan `LazyColumn` atau `Column` dengan modifier `verticalScroll` agar tampilan aman jika *keyboard* ponsel muncul.
- [ ] **Bagian Header:**
  - Tampilkan ilustrasi kurir motor di bagian atas menggunakan `Image`.
  - Teks judul **"MenuOrder"** (Warna oranye utama, Bold, di tengah).
  - Teks subjudul **"Selamat datang kembali! Silakan masuk ke akun Anda."** (Warna abu-abu gelap).
- [ ] **Bagian Form Input:**
  - Field **Email**: Gunakan `OutlinedTextField` dengan *leading icon* surat (mail) dan *placeholder* "nama@email.com".
  - Field **Kata Sandi**: 
    - Buat Layout sedemikian rupa agar ada label "Kata Sandi" di kiri dan *link* **"Lupa Sandi?"** (Warna oranye) di kanan atas inputan.
    - Gunakan `OutlinedTextField` dengan *leading icon* gembok (lock), *trailing icon* mata (visibility toggle), dan *visual transformation* untuk menyembunyikan/menampilkan teks sandi.
- [ ] **Bagian Tombol Aksi:**
  - Tombol **"Masuk"**: Gunakan `Button` dengan background warna oranye penuh, teks putih, *modifier.fillMaxWidth()*, dan sudut membulat.
- [ ] **Bagian Alternatif Login:**
  - Buat elemen pemisah (Divider) dengan teks di tengah: **"Atau masuk dengan"**.
  - Buat `Row` berisi dua tombol `OutlinedButton`: **Google** dan **Facebook** (lengkap dengan ikon visual masing-masing).
- [ ] **Bagian Footer:**
  - Teks *clickable* **"Belum punya akun? Daftar"** (Ubah styling kata "Daftar" agar berwarna oranye dan dapat ditekan).
  - Teks Syarat dan Ketentuan di bagian paling bawah dengan font kecil berwarna abu-abu terang ("Dengan melanjutkan, Anda menyetujui Ketentuan Layanan...").

### 4. Implementasi Navigasi
- [ ] Buat file `AppNavigation.kt`.
- [ ] Gunakan `NavHost` untuk mengatur rute halaman.
- [ ] Daftarkan dua rute: `"splash"` dan `"login"`.
- [ ] Atur agar `startDestination` rute awal adalah `"splash"`.
- [ ] Ketika navigasi berpindah dari `"splash"` ke `"login"`, pastikan untuk **menghapus "splash" dari *backstack*** menggunakan `popUpTo("splash") { inclusive = true }` agar pengguna tidak bisa menekan tombol *back* untuk kembali ke Splash Screen.
- [ ] Set `AppNavigation()` sebagai komponen UI utama (entri point) pada `MainActivity.kt`.

---

## Kriteria Penerimaan (Acceptance Criteria)
1. Aplikasi dapat di-build dan berjalan dengan lancar tanpa *crash* di emulator maupun *physical device*.
2. **Splash Screen** muncul pertama kali saat aplikasi dibuka, dan akan berpindah ke layar login secara otomatis setelah 2-3 detik.
3. Tombol navigasi **Back** bawaan ponsel tidak mengembalikan user ke Splash Screen setelah berada di layar Login.
4. **Login Screen** dibangun dengan rasio margin dan *padding* yang rapi sesuai dengan referensi gambar UI (responsif).
5. Tombol *visibility toggle* (ikon mata) pada input password berfungsi dengan benar dan me-render ulang UI tanpa bug.
6. Tampilan form dapat di-*scroll* secara dinamis ketika keyboard muncul, sehingga tombol "Masuk" tidak tertutup keyboard.
