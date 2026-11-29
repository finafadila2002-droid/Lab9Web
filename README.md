# Lab9Web
LAPORAN PRAKTIKUM 9

Praktikum ini membahas pembuatan aplikasi PHP modular dengan konsep pemisahan bagian website agar kode lebih rapi dan mudah dikelola.

Berdasarkan README, ada empat konsep utama yang dipelajari:
1. Penggunaan header.php sebagai bagian tampilan yang digunakan bersama.
2. Penggunaan footer.php sebagai bagian bawah halaman yang digunakan bersama.
3. Pemisahan konten setiap halaman ke file masing-masing.
4. Penggunaan require_once untuk memanggil file yang dibutuhkan tanpa menyalin kode berulang kali.

1. Memahami konsep aplikasi PHP modular
PHP modular adalah teknik membagi kode website menjadi beberapa file berdasarkan fungsinya.
Tujuannya:
- Membuat kode lebih terstruktur.
- Memudahkan pengelolaan website.
- Menghindari penulisan kode yang sama berulang kali.
- Memudahkan perbaikan jika terjadi kesalahan.

2. Membuat file header.php
File header.php digunakan untuk menampilkan bagian atas website.

3. Membuat file footer.php
File footer.php digunakan untuk menampilkan bagian bawah website.

4. Membuat file konten halaman
Setiap halaman mempunyai file tersendiri karena informasi yang ditampilkan berbeda.
Contohnya:
- Dashboard untuk halaman utama.
- Home untuk halaman beranda.
- Tentang untuk informasi aplikasi.
- Kontak untuk informasi kontak.
- Data Barang untuk menampilkan data.
- Tambah Barang untuk memasukkan data baru.

5. Menghubungkan File Menggunakan require_once
Setelah file header, footer, dan konten dibuat, langkah berikutnya adalah menghubungkan semuanya.

Analisis Hasil
1. Bagian mana yang digunakan bersama oleh semua halaman?

Bagian yang digunakan bersama oleh semua halaman adalah header.php dan footer.php. Header berisi judul dan menu navigasi, sedangkan footer berisi informasi bagian bawah halaman.

2. Apa yang terjadi jika teks navigasi diubah pada header.php?

Jika teks navigasi diubah pada header.php, maka perubahan tersebut akan otomatis muncul di semua halaman yang menggunakan file header tersebut.

3. Mengapa konten halaman tidak diletakkan seluruhnya di header.php?

Karena setiap halaman memiliki isi dan informasi yang berbeda. Header hanya digunakan untuk bagian yang sama, sedangkan konten diletakkan pada file masing-masing agar lebih rapi dan mudah dikelola.

4. Apa manfaat menggunakan require_once dibanding menyalin kode header ke setiap halaman?

require_once membuat file cukup dipanggil satu kali sehingga tidak perlu menyalin kode header berulang kali. Selain itu, kode menjadi lebih singkat, mudah diperbaiki, dan mengurangi kemungkinan kesalahan.


Percobaan Function
<img width="409" height="140" alt="Screenshot 2026-11-29 162037" src="https://github.com/user-attachments/assets/fd491551-5917-4120-a0cb-815995374748" />

<img width="179" height="53" alt="Screenshot 2026-11-29 162047" src="https://github.com/user-attachments/assets/1c330373-9cf3-4b18-9c81-e31f4bbab644" />

<img width="175" height="78" alt="Screenshot 2026-11-29 162139" src="https://github.com/user-attachments/assets/7390492c-2cd5-4993-9b4c-067b38e93919" />

<img width="210" height="136" alt="Screenshot 2026-11-29 162105" src="https://github.com/user-attachments/assets/47d981a9-8ac4-4a6e-8a9c-746a56456134" />

<img width="959" height="464" alt="Screenshot 2026-11-29 162232" src="https://github.com/user-attachments/assets/5bdc3c84-5369-4902-87e2-ba0166ab9d9a" />

<img width="953" height="470" alt="Screenshot 2026-11-29 162252" src="https://github.com/user-attachments/assets/b2c5c28c-7130-488b-9b8f-2a8eca374a69" />

<img width="956" height="457" alt="Screenshot 2026-11-29 162329" src="https://github.com/user-attachments/assets/81454927-9bcb-4f62-850a-c595d6d4f743" />

<img width="954" height="192" alt="Screenshot 2026-11-29 175720" src="https://github.com/user-attachments/assets/e281253a-6063-4e09-ad18-d6a723ed5f13" />


Percobaan Routing
<img width="959" height="172" alt="Screenshot 2026-11-29 180047" src="https://github.com/user-attachments/assets/5841923c-6f1e-4ff2-8884-ed284f5ad67d" />

<img width="959" height="155" alt="Screenshot 2026-11-29 180210" src="https://github.com/user-attachments/assets/beedace6-42ca-4b8f-9b23-cf84009db0c3" />

<img width="959" height="185" alt="Screenshot 2026-11-29 180356" src="https://github.com/user-attachments/assets/7300004b-8035-4d50-a3df-8d516525b60b" />

<img width="959" height="176" alt="Screenshot 2026-11-29 181014" src="https://github.com/user-attachments/assets/ffb8ed56-f643-436b-879d-1a193f87ccf3" />

<img width="959" height="162" alt="Screenshot 2026-11-29 181133" src="https://github.com/user-attachments/assets/f40b1e07-4bfa-4bfb-bad9-67caec3283fc" />

<img width="959" height="155" alt="Screenshot 2026-11-29 185233" src="https://github.com/user-attachments/assets/22a97137-920d-4c8d-9bd7-9fe912f35946" />

<img width="958" height="287" alt="Screenshot 2026-11-29 205016" src="https://github.com/user-attachments/assets/acf8110a-93dc-411b-97e8-9098bedcc6d6" />

<img width="958" height="293" alt="Screenshot 2026-11-29 214156" src="https://github.com/user-attachments/assets/a981e342-91fd-49cc-9047-a3fb7f375c73" />

<img width="959" height="285" alt="Screenshot 2026-11-29 214206" src="https://github.com/user-attachments/assets/bfa147f9-14ec-4453-9181-179820450b95" />

<img width="959" height="295" alt="Screenshot 2026-11-29 214217" src="https://github.com/user-attachments/assets/4caec978-68de-4320-a753-29eec32c351f" />

<img width="959" height="365" alt="Screenshot 2026-11-29 214231" src="https://github.com/user-attachments/assets/610fb42c-d69e-4ae6-b6e4-53c5ebada08a" />

<img width="959" height="257" alt="Screenshot 2026-11-29 214242" src="https://github.com/user-attachments/assets/36a0d8c7-8730-4f16-9e1a-4e7aed085746" />















