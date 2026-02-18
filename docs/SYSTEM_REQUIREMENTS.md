# Company Internal HR System
## Software Requirement Specification (SRS) v2.0

**Author:** Client (HR Department)
**Developer:** Internal Engineering Team
**Last Updated:** 2026-02-10

---

## 1. Introduction

### 1.1 Project Overview
Pengembangan sistem HR internal berbasis web untuk memusatkan pengelolaan data karyawan dan proses administrasi HR. Sistem ini bertujuan menggantikan proses manual (Excel/kertas) untuk meningkatkan efisiensi dan akurasi data.

### 1.2 Purpose & Scope
Sistem ini digunakan secara internal perusahaan untuk mengelola:
- Database Karyawan Terpusat
- Absensi & Kehadiran (Attendance)
- Manajemen Cuti (Leave Management)
- Penggajian Dasar (Basic Payroll)
- Arsip Dokumen Digital
- Rekrutmen Internal Sederhana
- Pelaporan & Analitik HR

---

## 2. User Roles & Permissions

| Role | Deskripsi | Akses Utama |
| :--- | :--- | :--- |
| **Admin HR** | Pengelola utama sistem | Akses penuh (Create, Read, Update, Delete) ke seluruh modul, Approval tingkat akhir, Manajemen User. |
| **Manager** | Kepala Divisi/Tim | Melihat data tim, Approval Cuti bawahan, Monitoring absensi tim. |
| **Employee** | Seluruh Karyawan | Absensi mandiri, Pengajuan Cuti, Lihat Slip Gaji, Update Profil pribadi. |

---

## 3. Functional Requirements

### 3.1 Authentication & Authorization
**Goal:** Mengamankan akses sistem berdasarkan role.
*   **FR-AUTH-01:** Login menggunakan Email & Password.
*   **FR-AUTH-02:** Support Role-Based Access Control (RBAC).
*   **FR-AUTH-03:** Password Policy: Min 8 karakter.
*   **FR-AUTH-04:** Session management dengan JWT (Access Token & Refresh Token).
*   **FR-AUTH-05:** Mekanisme "Forgot Password" via email reset link.

### 3.2 Employee Management (Core HR)
**Goal:** Database karyawan yang lengkap dan mudah dikelola.
*   **FR-EMP-01:** Admin dapat CRUD data karyawan.
*   **FR-EMP-02:** Import data massal via CSV/Excel template.
*   **FR-EMP-03:** Export data karyawan ke Excel.
*   **FR-EMP-04:** Manajemen status karyawan (Probation, Tetap, Kontrak, Resign).
*   **FR-EMP-05:** **Search & Filter:** Pencarian berdasarkan Nama, NIK, Divisi, Status.
*   **Data Model:** NIK (Unique), Nama, Email, No HP, Alamat, Tgl Masuk, Divisi, Jabatan, Status, Foto Profil, Emergency Contact.

### 3.3 Attendance System (Absensi)
**Goal:** Pencatatan kehadiran yang akurat.
*   **FR-ATT-01:** Employee melakukan Check-in dan Check-out via dashboard web.
*   **FR-ATT-02:** Validation: Tidak bisa Check-out jika belum Check-in hari itu.
*   **FR-ATT-03:** **Business Rule - Keterlambatan:**
    *   Jam Masuk: 09:00 (Configurable).
    *   Telat > 15 menit dianggap "Late".
*   **FR-ATT-04:** **Business Rule - Absent:** Jika tidak Check-in tanpa keterangan Cuti/Sakit = Alpha.
*   **FR-ATT-05:** Admin/Manager dapat melakukan koreksi absensi (Manual Adjustment) dengan alasan wajib.
*   **FR-ATT-06:** (Optional) Capture Geolocation saat absen.

### 3.4 Leave Management (Cuti)
**Goal:** Digitalisasi pengajuan dan persetujuan cuti.
*   **FR-LEV-01:** Employee mengajukan cuti (Tahunan, Sakit, Izin, Unpaid).
*   **FR-LEV-02:** Upload bukti surat dokter untuk Cuti Sakit > 1 hari.
*   **FR-LEV-03:** **Workflow Approval:**
    *   Level 1: Manager Divisi.
    *   Level 2: HR Admin (Final).
*   **FR-LEV-04:** **Leave Balance:**
    *   Sistem otomatis mengurangi kuota cuti tahunan saat diapprove.
    *   Menampilkan sisa cuti di dashboard employee.
*   **FR-LEV-05:** Notifikasi status cuti (Approved/Rejected) ke employee.

### 3.5 Payroll (Basic Calculation)
**Goal:** Mempermudah perhitungan gaji bulanan.
*   **FR-PAY-01:** Master Data Komponen Gaji: Gaji Pokok, Tunjangan Tetap, Transport/Makan.
*   **FR-PAY-02:** Generate Slip Gaji bulanan untuk setiap karyawan aktif.
*   **FR-PAY-03:** Perhitungan Otomatis sederhana: (Gapok + Tunjangan) - (Potongan Telat/Unpaid Leave).
*   **FR-PAY-04:** Export rekap transfer bank (Excel).
*   **FR-PAY-05:** Employee dapat download Slip Gaji (PDF) private.

### 3.6 Document Management
**Goal:** Arsip digital berkas kepegawaian.
*   **FR-DOC-01:** Employee upload dokumen wajib: KTP, NPWP, KK, Ijazah.
*   **FR-DOC-02:** Admin verifikasi dokumen (Valid/Invalid).
*   **FR-DOC-03:** File handling: Max size 5MB, format PDF/JPG.
*   **FR-DOC-04:** Storage: Local Server Storage `/uploads/documents/{nik}/`.

### 3.7 Recruitment (Internal)
**Goal:** Database pelamar sederhana.
*   **FR-REC-01:** Admin posting lowongan internal.
*   **FR-REC-02:** Input data pelamar (Manual Input oleh HR atau form public sederhana).
*   **FR-REC-03:** Pipeline Status: Screen -> Interview 1 -> Interview 2 -> Offering -> Hired/Rejected.
*   **FR-REC-04:** Convert "Hired" applicant menjadi "Employee" data secara otomatis.

### 3.8 Audit Logs & Security (NEW)
**Goal:** Tracking perubahan data sensitif.
*   **FR-SEC-01:** Sistem mencatat log aktivitas penting (Who, What, When).
    *   Contoh: "User Admin A mengubah Gaji Pokok User B pada tanggal X".
*   **FR-SEC-02:** Log login gagal berulang (Security Alert).

---

## 4. Dashboard & Reporting

### 4.1 Dashboard
*   **HR/Admin:** Statistik realtime (Total Karyawan, Yang Hadir Hari Ini, Yang Cuti Hari Ini, Pending Approval).
*   **Manager:** Statistik tim (Kehadiran anggota tim hari ini).
*   **Employee:** Summary pribadi (Sisa Cuti, Jam Kerja Bulan Ini, Pengumuman).

### 4.2 Reports
*   **Laporan Absensi Bulanan:** Rekap kehadiran, terlambat, sakit, alpha per karyawan.
*   **Laporan Gaji:** Summary total pengeluaran gaji per bulan.
*   Format Export: **PDF** (untuk arsip) dan **Excel** (untuk olah data).

---

## 5. Non-Functional Requirements (NFR)

*   **NFR-01 Performance:** Load time halaman < 2 detik untuk data < 1000 record.
*   **NFR-02 Security:**
    *   Semua endpoint API diproteksi JWT (kecuali Login).
    *   Password di-hash menggunakan BCrypt/Argon2.
    *   File upload divalidasi tipe MIME-nya (mencegah upload script .php/.exe).
*   **NFR-03 Reliability:** Auto-backup database harian (pukul 00:00).
*   **NFR-04 Compatibility:** Responsive UI (Mobile Web accessible untuk Employee check-in).

---

## 6. Technical Stack Requirements

### Frontend
*   **Framework:** Next.js 14+ (App Router).
*   **UI Library:** Shadcn/UI + Tailwind CSS (untuk konsistensi dan kecepatan dev).
*   **State Management:** Tanstack Query (Server state), Zustand (Client state).
*   **Form Handling:** React Hook Form + Zod Validation.

### Backend
*   **Framework:** NestJS (Modular Architecture).
*   **Language:** TypeScript.
*   **Database:** MySQL.
*   **ORM:** Prisma.
*   **File Storage:** Local Filesystem (Initial Phase), prepared for S3 migration.

---

## 7. Deliverables
1.  **Source Code:** Repository Git (Frontend & Backend).
2.  **Database Migration Scripts:** Prisma migrations.
3.  **API Documentation:** Swagger/OpenAPI auto-generated.
4.  **Admin Manual:** Panduan penggunaan fitur admin.
5.  **Installation Guide:** Cara deploy di server on-premise.

---
**End of Specification**
