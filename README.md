# 🚩 CTF Challenge Archive

Selamat datang di repositori resmi kumpulan soal **Capture The Flag (CTF)**. Repositori ini berisi berbagai tantangan keamanan siber yang dirancang untuk mengasah kemampuan analisis, pemecahan masalah, dan eksplorasi teknis secara mandiri.

---

## 📂 Daftar Kategori Soal

Tantangan di dalam repositori ini dibagi berdasarkan folder kategori berikut:

| Kategori | Deskripsi Singkat | Folder |
| :--- | :--- | :--- |
| **Cryptography** | Analisis dan pemecahan algoritma enkripsi, *encoding*, serta sandi klasik maupun modern. | `/crypto` |
| **Forensics** | Analisis file, metadata, steganografi, lalu lintas jaringan, dan pemulihan data tersembunyi. | `/forensics` |
| **Reverse Engineering** | Analisis program/biner untuk memahami alur logika tanpa akses ke *source code* asli. | `/reveng` |
| **Web Exploitation** | Eksplorasi celah keamanan pada aplikasi berbasis web *(jika tersedia)*. | `/web` |

---

## 📋 Aturan & Panduan Pengerjaan

1. **Format Flag:** Kecuali disebutkan lain pada deskripsi soal tertentu, seluruh *flag* mengikuti format standar:
   ```text
   CTF{contoh_flag_disini}
   ```
2. **Cara Mengunduh File Soal:**  
   Untuk soal yang menggunakan file gambar, audio, atau arsip, pastikan Anda mengunduhnya menggunakan tombol **"Download raw file"** (atau melakukan `git clone`) agar struktur file dan metadata tidak rusak.
3. **Penggunaan Tools:**  
   Peserta bebas menggunakan alat bantu (*tools*), skrip otomasi, maupun referensi publik apa pun untuk menyelesaikan tantangan.
4. **Dilarang Menyerang Infrastruktur:**  
   Jika terdapat soal yang terhubung ke layanan eksternal, dilarang keras melakukan serangan *Denial of Service* (DoS) atau *bruteforce* agresif yang mengganggu peserta lain.

---

## 🛠️ Peralatan Umum yang Direkomendasikan

Bagi peserta pemula, beberapa *tools* gratis berikut akan sangat berguna selama pengerjaan:
* **Umum & Decoding:** [CyberChef](https://github.io), Python 3
* **Forensics:** `exiftool`, `binwalk`, `steghide`, Wireshark
* **Reverse Engineering:** Ghidra, `strings`, `objdump`, JADX (untuk APK)

---

## 📩 Pengumpulan Flag & Diskusi

* Kirimkan *flag* yang berhasil ditemukan melalui platform/formulir yang telah disediakan penyelenggara.
* Pembahasan resmi (*write-up*) akan dirilis setelah seluruh sesi tantangan berakhir.

*Selamat berburu flag!* 🕵️‍♂️💻
