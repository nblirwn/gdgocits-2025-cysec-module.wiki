# Keperluan Dasar yang Digunakan dalam Web Bug Hunting

Web bug hunting akan lebih efisien jika dilengkapi dengan beberapa tools yang mendukung. Seperti Burp Suite, yang menjadi andalan untuk melakukan proxy interception, scanning, dan fuzzing pada aplikasi web. Selain itu, juga terdapat Browser Developer Tools untuk menganalisa elemen-elemen halaman web, melacak interaksi API, serta menyelidiki request dan response yang mungkin menyembunyikan potensi celah yang dapat dimanfaatkan. Terakhir, sistem operasi Linux, khususnya Kali Linux yang sangat fleksibel untuk mendukung kegiatan bug hunting dengan berbagai tools yang sudah disediakan.

## Burp Suite
### Pengertian
Burp Suite adalah salah satu alat yang sangat populer, digunakan dalam web bug hunting dan penetration testing untuk mengidentifikasi kerentanan dalam aplikasi web. Burp Suite memiliki beberapa fitur yang paling sering digunakan untuk pengujian aplikasi web. Beberapa fitur tersebut adalah:
- Proxy: Fitur ini memungkinkan pengguna untuk mengintersep dan memodifikasi lalu lintas HTTP/HTTPS yang dikirim antara browser dan server. Ini memungkinkan pengujian aplikasi web secara langsung untuk melihat bagaimana data dikirim dan diterima. Pengguna dapat memodifikasi permintaan dan respons, menganalisis header, cookie, dan data lainnya.

- Intruder: Fitur ini digunakan untuk mengotomatisasi serangan brute force atau pencarian kerentanannya dengan mencoba berbagai input atau parameter untuk mengeksploitasi kelemahan dalam aplikasi. Intruder dapat digunakan untuk melakukan tes uji coba kata sandi, parameter manipulasi, atau serangan brute force terhadap aplikasi.

- Repeater: Alat ini memungkinkan pengguna untuk mengulang dan memodifikasi permintaan HTTP untuk memeriksa respons yang berbeda, membantu memverifikasi dan eksploitasi kerentanannya.

### Instalasi
Sebelum menginstall Burp Suite, perhatikan system requirements:
https://portswigger.net/burp/documentation/desktop/getting-started/system-requirements

#### 1. Install Burp Suite Community Edition

[![How to Install Burp Suite Community Edition](https://img.youtube.com/vi/VK3n5xgPB20/0.jpg)](https://www.youtube.com/watch?v=VK3n5xgPB20)

#### 2. Integrate Burp Suite CE with Firefox (Optional) 

[![How to Integrate Burp Suite CE with Firefox](https://img.youtube.com/vi/GjA6_CwLhAk/0.jpg)](https://www.youtube.com/watch?v=GjA6_CwLhAk)

#### 3. Quick Learn about Burp Suite
https://portswigger.net/burp/documentation/desktop/getting-started/intercepting-http-traffic