# A. Definisi Cyber Security
![cyber](https://dicoding-assets.sgp1.cdn.digitaloceanspaces.com/blog/wp-content/uploads/2023/05/Digitalhealth.org_.jpeg)
Keamanan siber (cyber security) adalah praktik melindungi perangkat digital, jaringan, dan data sensitif dari ancaman siber seperti peretasan, malware, dan serangan phishing. Ini melibatkan berbagai strategi, teknologi, dan praktik terbaik yang dirancang untuk mengamankan komputer, jaringan, dan data dari serangan siber.

## Jenis-jenis Cyber Security
Cyber Security terdiri dari beberapa kategori utama:

### 1. Keamanan Jaringan (Network Security)
Melindungi jaringan komputer dari akses tidak sah, pelanggaran data, dan ancaman berbasis jaringan. Teknologi yang digunakan meliputi:
- **Firewall**
- **Sistem deteksi intrusi (IDS)**
- **Virtual Private Network (VPN)**
- **Segmentasi jaringan**

Hindari menggunakan jaringan Wi-Fi gratis di tempat umum karena dapat dimanfaatkan oleh pihak ketiga untuk melacak aktivitas Anda dan mencuri informasi sensitif.

### 2. Keamanan Aplikasi (Application Security)
Menjaga keamanan perangkat lunak dan mencegah eksploitasi kerentanan oleh peretas. Melibatkan:
- **Praktik pengkodean aman**
- **Pembaruan perangkat lunak secara berkala**
- **Firewall aplikasi**

Pastikan hanya mengunduh aplikasi dari platform resmi seperti Google Play Store dan hindari menginstal file APK dari sumber tidak terpercaya.

### 3. Keamanan Informasi atau Data (Information Security)
Melindungi informasi sensitif dari akses, perubahan, atau penghancuran yang tidak sah. Metode yang digunakan meliputi:
- **Enkripsi data**
- **Kontrol akses**
- **Pencegahan kehilangan data (DLP)**

Edukasi pengguna tentang risiko keamanan dan praktik terbaik sangat penting untuk menjaga keamanan informasi.

### 4. Keamanan Cloud (Cloud Security)
Melindungi data, aplikasi, dan infrastruktur yang disimpan di layanan cloud. Menggunakan teknologi seperti:
- **Otentikasi pengguna yang kuat**
- **Enkripsi data dalam penyimpanan dan transmisi**
- **Audit dan kepatuhan keamanan cloud**

### 5. Keamanan Endpoint (Endpoint Security)
Mengamankan perangkat individu seperti laptop, smartphone, dan perangkat IoT dari serangan siber. Melibatkan:
- **Perangkat lunak antivirus dan anti-malware**
- **Sistem pencegahan intrusi (IPS)**
- **Enkripsi perangkat**

Pastikan perangkat selalu diperbarui dengan patch keamanan terbaru untuk mengurangi risiko serangan.

### 6. Keamanan Operasional (Operational Security)
Melindungi data dari ancaman internal dan kesalahan manusia dalam suatu organisasi. Ini mencakup:
- **Kontrol akses berbasis peran**
- **Manajemen risiko**
- **Pelatihan keamanan bagi karyawan**
- **Pemantauan aktivitas mencurigakan**

### 7. Keamanan Internet of Things (IoT Security)
Melindungi perangkat yang terhubung ke internet, seperti gadget rumah pintar dan sensor industri, dari ancaman siber. Teknik yang digunakan:
- **Otentikasi perangkat dan enkripsi data**
- **Pembaruan firmware dan perangkat lunak secara berkala**
- **Segmentasi jaringan untuk membatasi akses**

## Mengapa Cyber Security Penting?
Cyber Security sangat penting karena berbagai organisasi seperti pemerintah, perusahaan, dan institusi medis menyimpan dan mengelola data sensitif dalam jumlah besar. Kebocoran informasi ini dapat menimbulkan konsekuensi serius.

### Ancaman Siber yang Semakin Meningkat
Peretas terus mencari celah keamanan dalam sistem, jaringan, dan perangkat pribadi. Teknik yang digunakan meliputi:
- **Email phishing**
- **Serangan ransomware**
- **Manipulasi sosial (social engineering)**

Kemajuan teknologi, termasuk kecerdasan buatan (AI), semakin memperkuat ancaman siber dan menuntut langkah-langkah keamanan yang lebih ketat.

### Dampak Serangan Siber
Serangan siber dapat menyebabkan dampak serius bagi individu dan bisnis, termasuk:
- **Kehilangan finansial akibat pencurian data atau penipuan**
- **Kehancuran reputasi perusahaan akibat kebocoran data**
- **Gangguan operasional akibat serangan DDoS atau ransomware**
- **Pencurian identitas dan kebocoran data pribadi**

# B. CIA Triad
Ketika membahas keamanan jaringan, model **CIA Triad** adalah salah satu model terpenting yang dirancang untuk membimbing kebijakan keamanan informasi dalam suatu organisasi.
CIA adalah singkatan dari:
- **Confidentiality (Kerahasiaan)**
- **Integrity (Integritas)**
- **Availability (Ketersediaan)**
![cia](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20210623231627/384.png)
## 1. Confidentiality (Kerahasiaan)
Kerahasiaan berarti hanya individu atau sistem yang berwenang yang dapat melihat informasi sensitif atau rahasia. Data yang dikirim melalui jaringan tidak boleh diakses oleh individu yang tidak berwenang. Penyerang mungkin mencoba menangkap data menggunakan berbagai alat yang tersedia di internet untuk mendapatkan akses ke informasi Anda.

Cara utama untuk menghindari ini adalah dengan menggunakan teknik enkripsi untuk melindungi data Anda. Dengan demikian, meskipun penyerang mendapatkan akses ke data Anda, mereka tidak dapat mendekripsinya. Beberapa standar enkripsi yang umum digunakan adalah **AES (Advanced Encryption Standard)** dan **DES (Data Encryption Standard)**.

Cara lain untuk melindungi data adalah dengan menggunakan **VPN (Virtual Private Network)** yang membantu data bergerak dengan aman melalui jaringan.
![1](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20210623231631/559.png)
## 2. Integrity (Integritas)
Integritas memastikan bahwa data tidak diubah atau dimanipulasi. Korupsi data adalah bentuk kegagalan dalam menjaga integritas data. Untuk memeriksa apakah data telah dimodifikasi atau tidak, kita menggunakan fungsi hash.

Dua jenis fungsi hash yang umum digunakan adalah **SHA (Secure Hash Algorithm)** dan **MD5 (Message Digest 5)**. MD5 menghasilkan hash 128-bit, sedangkan SHA-1 menghasilkan hash 160-bit. Terdapat juga varian SHA lainnya seperti SHA-0, SHA-2, dan SHA-3.

Sebagai contoh, jika **Host A** ingin mengirim data ke **Host B**, maka:
1. Fungsi hash dijalankan pada data yang akan menghasilkan nilai hash arbitrer **H1**.
2. Nilai hash **H1** dilampirkan ke data yang dikirim.
3. Saat **Host B** menerima data, ia menjalankan fungsi hash yang sama dan menghasilkan nilai hash **H2**.
4. Jika **H1 = H2**, maka integritas data tetap terjaga dan kontennya tidak dimodifikasi.
![2](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20210623231634/646.png)
## 3. Availability (Ketersediaan)
Ketersediaan berarti bahwa jaringan harus selalu tersedia bagi penggunanya. Ini berlaku baik untuk sistem maupun data. Untuk memastikan ketersediaan, administrator jaringan harus:

- Memelihara perangkat keras secara berkala.
- Melakukan pembaruan sistem secara rutin.
- Memiliki rencana cadangan (failover plan).
- Mencegah kemacetan dalam jaringan (network bottleneck).

Serangan seperti **DoS (Denial-of-Service)** atau **DDoS (Distributed Denial-of-Service)** dapat membuat jaringan tidak tersedia karena sumber daya jaringan terkuras habis. Dampak dari serangan ini dapat sangat merugikan perusahaan dan pengguna yang mengandalkan jaringan sebagai alat bisnis. Oleh karena itu, tindakan pencegahan harus dilakukan untuk menghindari serangan ini.
![3](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20210623231629/454.png)

