# Dasar-dasar Keamanan Informasi

## A. Terminologi
### Vulnerability (Kerentanan)
Kerentanan adalah kelemahan dalam sistem, perangkat lunak, atau proses yang dapat dieksploitasi oleh pihak yang tidak berwenang untuk mendapatkan akses atau merusak data.

### Threat (Ancaman)
Ancaman adalah potensi bahaya yang dapat memanfaatkan kerentanan untuk merusak sistem atau mencuri data.

### Risk (Risiko)
Risiko adalah kemungkinan suatu ancaman mengeksploitasi kerentanan dan menyebabkan kerugian.

### Exploit (Eksploitasi)
Eksploitasi adalah tindakan memanfaatkan kerentanan untuk mendapatkan akses tidak sah ke sistem atau data.

## B. Model Keamanan Informasi

### Model CIA (Confidentiality, Integrity, Availability)
- **Confidentiality (Kerahasiaan):** Melindungi informasi dari akses yang tidak sah.
- **Integrity (Integritas):** Menjamin bahwa data tidak diubah tanpa izin.
- **Availability (Ketersediaan):** Memastikan sistem dan data selalu tersedia bagi pengguna yang sah.

### Model AAA (Authentication, Authorization, Accounting)
- **Authentication (Otentikasi):** Memverifikasi identitas pengguna sebelum memberikan akses.
- **Authorization (Otorisasi):** Menentukan hak akses pengguna setelah otentikasi.
- **Accounting (Akuntabilitas):** Mencatat aktivitas pengguna untuk audit dan keamanan.

## C. Protokol Keamanan

### SSL/TLS
- **SSL (Secure Sockets Layer)** dan **TLS (Transport Layer Security)** adalah protokol enkripsi yang melindungi komunikasi data di internet.
- TLS merupakan versi yang lebih aman dan merupakan standar pengganti SSL.

### HTTPS vs HTTP
- **HTTP (Hypertext Transfer Protocol):** Protokol komunikasi standar untuk mengakses web.
- **HTTPS (HTTP Secure):** Versi aman HTTP yang menggunakan TLS untuk mengenkripsi data.
- HTTPS lebih aman karena melindungi data dari serangan Man-in-the-Middle (MITM).

## D. Standar dan Kerangka Kerja Keamanan

### OWASP Top Ten
OWASP (Open Web Application Security Project) merilis daftar sepuluh ancaman keamanan aplikasi web yang paling umum:
1. **Broken Access Control** – Kesalahan dalam kontrol akses yang memungkinkan pengguna tidak sah mengakses data atau fitur.
2. **Cryptographic Failures** – Kesalahan dalam enkripsi yang dapat membocorkan data sensitif.
3. **Injection** – Serangan yang memungkinkan eksekusi perintah berbahaya melalui input pengguna.
4. **Insecure Design** – Desain sistem yang lemah dari aspek keamanan.
5. **Security Misconfiguration** – Pengaturan keamanan yang salah atau tidak dikonfigurasi dengan baik.
6. **Vulnerable and Outdated Components** – Komponen perangkat lunak yang usang dan memiliki kerentanan.
7. **Identification and Authentication Failures** – Kesalahan dalam proses identifikasi dan otentikasi pengguna.
8. **Software and Data Integrity Failures** – Kegagalan dalam memastikan integritas data dan perangkat lunak.
9. **Security Logging and Monitoring Failures** – Kurangnya pemantauan dan pencatatan kejadian keamanan.
10. **Server-Side Request Forgery (SSRF)** – Serangan yang memanfaatkan kelemahan dalam pemrosesan permintaan dari server.
