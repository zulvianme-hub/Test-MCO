Test - Eky Muhamad Zulvian - Mobile Application

Rancangan aplikasi mobile pinjaman online untuk PT. XYZ, disiapkan dari sisi nasabah (mobile app) maupun sisi bank/pemberi pinjaman ( backoffice ).

1. Pemetaan Requirement (RTM)
Berikut pemetaan dari user story pada soal ke aturan bisnis, layar, endpoint API, dan tabel DB:

| ID | User Story | Rules | Layar | Endpoint API | Tabel DB |
| EMZ-SK-01 | Registrasi data diri, email, No. HP, dan upload foto + KTP | Email, No. HP, NIK unik; foto JPG/PNG maks 5 MB; NIK & file KTP dienkripsi | Register Step 1 & 2 | POST /api/v1/auth/register | users, user_kyc |
| EMZ-SK-02 | Login pakai password atau biometrik (kalau HP mendukung) | Password di-hash; biometrik pakai sensor bawaan perangkat | Splash, Login, Biometric Prompt | POST /api/v1/auth/login, POST /api/v1/auth/biometric/* | users, user_devices |
| EMZ-SK-03 | Lihat sisa hutang dan tagihan bulanan (kalau ada) | Tampilkan sisa hutang & tagihan bulan berjalan; kalau belum ada pinjaman tampilkan info kosong | Home, Detail Jadwal Cicilan | GET /api/v1/loans/summary, GET /api/v1/loans/{id}/installments | loans, loan_installments, repayment_transactions |
| EMZ-SK-04 | Pinjam uang maks Rp 12.000.000, tenor maks 1 tahun | Batas nominal 100rb - 12jt; tenor 1 - 12 bulan | Form Pengajuan, Konfirmasi | GET /api/v1/loans/simulate, POST /api/v1/loans/apply | loans |
| EMZ-SK-05 | Proses pengajuan menghasilkan Diterima atau Ditolak | Evaluasi kredit menghasilkan status ACTIVE (disetujui) atau REJECTED beserta alasannya | Status Pengajuan | POST /api/v1/loans/apply | loans, loan_status_logs |
| EMZ-SK-06 | Notifikasi lewat email dan No. HP kalau pinjaman diterima | Dikirim asinkron lewat message broker ke Email & SMS Gateway (ada retry jika gagal) | Status Pengajuan | Event loan.approved / loan.disbursed | notifications |
| EMZ-SK-07 | Tidak bisa pinjam lagi kalau masih ada pinjaman yang belum lunas | Ditolak (409) kalau ada status PENDING, DISBURSING, ACTIVE, atau OVERDUE; dijaga juga pakai unique index di DB | Home (tombol terkunci), Form Pengajuan | POST /api/v1/loans/apply | loans (uq_active_or_pending_loan_per_user) |
| EMZ-SK-08 | Bank memantau portofolio dan menyetujui/menolak pengajuan | Web backoffice pakai RBAC (CREDIT_ANALYST, RISK_ADMIN, FINANCE_OPS) | Bank Dashboard, Review KYC | GET /api/v1/admin/dashboard/metrics, POST /api/v1/admin/loans/{id}/decision | admin_users, loans, user_kyc |
| EMZ-SK-09 | Pencairan dana ke rekening nasabah & bayar cicilan via VA/QRIS | Pencairan lewat Disbursement Gateway + webhook; bayar cicilan lewat VA/QRIS | Home (Status Pencairan), Layar Bayar VA | POST /api/v1/loans/{id}/repayments, POST /api/v1/webhooks/payment-gateway | bank_accounts, disbursement_transactions, repayment_transactions |