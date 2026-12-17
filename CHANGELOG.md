# Changelog

Semua perubahan penting pada proyek **SIMPKN – Prototipe Fitur Pembatalan & CRUD Pendaftaran Magang PKN** akan didokumentasikan dalam berkas ini.

Format pencatatan ini berpedoman pada [Keep a Changelog](https://keepachangelog.com/id/1.0.0/) dan menganut prinsip [Semantic Versioning](https://semver.org/lang/id/).

---

## [1.4.1] - 2026-12-17

### Fixed
- **Perbaikan 404 Routing SPA di Vercel (`vercel.json`)**:
  - Menambahkan berkas `vercel.json` dengan aturan `rewrites` ke `/index.html` sehingga akses langsung, pembukaan tab baru, maupun *refresh* pada route `/mahasiswa` dan `/admin` di Vercel tidak lagi menghasilkan error `404 NOT_FOUND`.
- **Optimasi Navigasi Internal SPA**:
  - Mengganti tautan internal `<a href="...">` pada `PortalHubPage.jsx`, `StudentPortal.jsx`, dan `AdminPortal.jsx` menjadi `<Link to="...">` dari `react-router-dom` untuk transisi antar-halaman di tab yang sama tanpa *reload*.

---

## [1.4.0] - 2026-11-22

### Added
- **Arsitektur Multi-Route Independen (`react-router-dom`)**:
  - Route `/`: Halaman *Portal Hub & Launcher* yang menyediakan pilihan akses portal serta tombol **"Buka Mahasiswa & Admin Sekaligus di 2 Tab Bersebelahan ↗"**.
  - Route `/mahasiswa`: Halaman portal khusus Mahasiswa (`StudentPortal.jsx`).
  - Route `/admin`: Halaman portal khusus Administrator PKN (`AdminPortal.jsx`).
- **Pemisahan Sesi Otentikasi Antar Peran**:
  - Kunci sesi mahasiswa (`simpkn_auth_student_v4`) dan admin (`simpkn_auth_admin_v4`) dipisahkan secara terisolasi di penyimpanan lokal, sehingga pengguna dapat membuka 2 tab browser sekaligus tanpa saling menimpa (*override*) atau menyebabkan *logout*.
- **Sinkronisasi Reaktif Lintas Tab (Cross-Tab Real-time Sync)**:
  - Event listener `window.addEventListener('storage', ...)` untuk memperbarui data secara instan antar tab tanpa perlu *reload* halaman saat mahasiswa mendaftar/membatalkan atau admin menyetujui/menolak.

---

## [1.3.0] - 2026-11-22

### Added
- **Halaman Login Terpadu (`LoginPage.jsx`)**:
  - Form login profesional dengan validasi alamat email dan kata sandi.
  - Kredensial login resmi sistem:
    - Mahasiswa: `mahasiswa@simpkn.ac.id` / `mahasiswa123` (Budi Santoso - NIM 2110511001)
    - Admin PKN: `admin@simpkn.ac.id` / `admin123` (Dra. Sri Wahyuni, M.Kom)
  - Fitur *Quick Fill* (1-klik isi otomatis kredensial) pada form login.
  - Tombol *Show/Hide Password*.
- **Fitur Logout & Kosongkan Data**:
  - Tombol keluar (*Logout*) yang aman pada bilah navigasi.
  - Tombol *Kosongkan Data (Reset)* untuk menghapus seluruh data pendaftaran dan pembatalan kembali ke kondisi awal yang bersih.

### Changed
- **Pembersihan Data Dummy (*Clean State*)**:
  - Menghapus seluruh data pendaftaran awal dan pengajuan dummy (`INITIAL_REGISTRATIONS = []`, `INITIAL_CANCELLATIONS = []`) agar pengguna dapat menguji alur pembuatan data dari awal secara nyata.

---

## [1.2.0] - 2026-11-22

### Added
- **Dua Tab Navigasi Khusus Admin**:
  - Tab 1: **Data Pendaftaran Mahasiswa** untuk memantau seluruh pendaftaran magang dari mahasiswa.
  - Tab 2: **Pengajuan Pembatalan** untuk memeriksa permohonan pembatalan PKN sesuai PRD.
- **Keterhubungan Langsung Status Pembatalan di Tabel Admin**:
  - Kolom khusus yang mendeteksi apakah mahasiswa memiliki pengajuan pembatalan aktif (*Menunggu, Disetujui, Ditolak*) disertai tombol pintas peninjauan.
- **Pemilihan Mahasiswa Saat Admin Menambah Pendaftaran**:
  - Menambahkan *dropdown* pemilihan mahasiswa pada modal pendaftaran jika dibuka dalam mode admin.

### Changed
- **Penyelarasan Format Data Admin & Mahasiswa**:
  - Modal detail pendaftaran di Admin disamakan 100% dengan tampilan yang dilihat oleh mahasiswa.

---

## [1.1.0] - 2026-11-22

### Added
- **Fitur CRUD Pendaftaran Magang PKN**:
  - **Create**: Formulir pendaftaran tempat magang baru (`RegistrationFormModal`) dengan input nama instansi, divisi, periode PKN, alamat, dosen pembimbing kampus, dan pembimbing lapangan.
  - **Read**: Kartu visual pendaftaran aktif, selektor tab jika mahasiswa memiliki lebih dari 1 pendaftaran magang, dan modal rincian lengkap pendaftaran (`RegistrationDetailModal`).
  - **Update**: Fitur ubah data pendaftaran magang yang sudah ada.
  - **Delete**: Fitur hapus pendaftaran magang lengkap dengan modal konfirmasi keamanan (`ConfirmationModal`).
- **Verifikasi Pendaftaran Baru oleh Admin**:
  - Tombol aksi cepat **Terima** dan **Tolak** untuk pendaftaran yang berstatus *Menunggu Verifikasi*.
- **Empty State Mahasiswa**:
  - Antarmuka ramah saat mahasiswa belum memiliki data pendaftaran dengan ajakan tindakan (CTA) untuk mendaftar magang.

---

## [1.0.0] - 2026-11-22

### Added
- **Rilis Awal Prototipe SIMPKN Fitur Pengajuan Pembatalan PKN (Sesuai `PRD SIMPKN.md`)**:
  - **Screen 1**: Halaman Data Pendaftaran PKN (`FR-01`, `FR-02`, `BR-01`, `BR-02`) dengan kartu informasi prosedur resmi pembatalan.
  - **Screen 2**: Formulir Pengajuan Pembatalan (`FR-03`, `FR-04`, `BR-03`) dengan ringkasan otomatis data mahasiswa/instansi dan validasi wajib mengisi alasan pembatalan.
  - **Screen 3**: Layar Konfirmasi Pengajuan Berhasil (`FR-04`, `FR-05`) dengan nomor identitas pengajuan unik dan status *Menunggu*.
  - **Screen 4**: Layar Detail Pengajuan Pembatalan (`FR-05`, `FR-06`, `BR-08`, `BR-10`) dengan stepper alur progres 3 tahap, tanggal pengajuan, serta catatan keputusan admin.
  - **Screen 5**: Layar Dasbor Admin Pengelolaan Pembatalan PKN (`FR-07`) dengan kartu metrik statistik (KPI), pencarian instan, dan filter status pengajuan.
  - **Screen 6**: Layar Tinjauan & Keputusan Pengajuan Admin (`FR-07`, `FR-08`, `BR-05`, `BR-06`, `BR-07`) dengan input catatan keputusan, tombol *Setujui*, tombol *Tolak*, dan modal konfirmasi keputusan.
- **Implementasi 10 Aturan Bisnis (`BR-01` s/d `BR-10`)**:
  - Pembaruan status pendaftaran otomatis (`FR-08`): Disetujui ➔ status pendaftaran berubah menjadi *Dibatalkan*; Ditolak ➔ status pendaftaran tetap *Diterima*.
  - Proteksi pengajuan ganda saat masih berstatus *Menunggu* (`BR-02`).
- **Uji Otomatis Logika Bisnis (`test-logic.js`)**:
  - Skrip pengujian terotomasi untuk memvalidasi seluruh skenario penerimaan dan aturan bisnis.
