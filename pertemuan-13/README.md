## B.1 Pemeriksaan Artefak Baseline P12 
- Direktori sumber: `pertemuan-12/` 
- Status aplikasi: Dapat dijalankan 
- Tampilan profil dan navigasi: Berfungsi 
- Formulir Kontak: Dapat ditampilkan 
- Fitur READ: Data kontak berhasil ditampilkan 
- Fitur CREATE: Data kontak baru berhasil disimpan 
 
Catatan hasil pemeriksaan: 
Aplikasi P12 dapat dijalankan melalui localhost. Data kontak dari tabel `tbl_kontak_nim` berhasil 
ditampilkan. Formulir tambah juga dapat digunakan untuk menyimpan data kontak baru. 
 
Status pemeriksaan: Berhasil 
 
Catatan kendala: 
[Tidak ada]

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan 

**Lokasi direktori proyek:** 
`C: \laragon \www\pwd\0344300002-PWD-TI1A-2627O\pertemuan-13\` 
 
**Hasil pemeriksaan struktur direktori:** 
 - `index.php`: [Sesuai] 
 - `fungsi.php`: [Tersedia] 
 - `koneksi.php`: [Tersedia] 
 - `script.js`: [Tersedia] 
 - `style.css`: [Tersedia] 
 - `README.md`: [Tersedia] 
 - `db_pwd_nim.sql`: [Tersedia] 
 - Direktori `img/` dan berkas `foto-profil.jpg`: [Tersedia] 
 
**Hasil pemeriksaan layanan:** 
 - Apache: [Berjalan] 
 - MySQL: [Berjalan] 
 
**Alamat aplikasi P13:** 
 
`http://localhost/pwd/0344300002-PWD-TI1A-2627O/pertemuan-13/` 
 
**Hasil pengujian aplikasi:** 
 - Halaman utama: [Dapat diakses] 
 - Tampilan profil dan navigasi: [Sesuai] 
 - Formulir Kontak: [Dapat ditampilkan] 
 - Penyajian data kontak: [Data berhasil ditampilkan] 
 
**Catatan hasil pemeriksaan:** 
 
Struktur direktori pertemuan-13 telah diperiksa dan seluruh berkas yang diperlukan tersedia, meliputi index.php, fungsi.php, koneksi.php, script.js, style.css, README.md, berkas database SQL, serta direktori img beserta gambar profil.

Layanan Apache dan MySQL pada Laragon berhasil dijalankan. Aplikasi P13 berhasil diakses melalui localhost menggunakan direktori pertemuan-13. Halaman utama dapat ditampilkan dengan baik, navigasi dan formulir Kontak tersedia, serta data kontak dari database berhasil ditampilkan melalui operasi READ.
 
**Status pemeriksaan:** [Berhasil] 
 
**Catatan kendala:** 
 
[Tidak ada.] 

## B.3 Pemeriksaan Basis Data dan Tabel Kontak 
- Nama basis data: db_pwd_2622500007
- Nama tabel: tbl_kontak_2622500007 
- Atribut primary key: id 
- Tipe data id: INT 
- AUTO_INCREMENT: Ya 
- Jumlah record saat pemeriksaan: 2 Record, 1 sudah di hapus 
- Record yang tersedia untuk pengujian: ID 1 

Hasil pemeriksaan: 
- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya 
- Primary key dan AUTO_INCREMENT sesuai: Ya
- Record kontak tersedia: Ya

Catatan: [Tidak ada] 

## D.3 Pengujian Tautan Edit dan Pengiriman Primary Key 
 
**Hasil pemeriksaan tautan Edit:** 
 
| ID Record | Tautan Edit | Parameter ID pada URL | Hasil | 
|---|---|---|---| 
| 1 | Dipilih | `id=1` | [Sesuai] | 

**Contoh URL yang dihasilkan:** 
 - Record ID 1: `index.php?id=1#contact`  
 
**Catatan hasil pengujian:** 
 
Pengujian tautan Edit berhasil dilakukan pada data kontak yang tersedia. Ketika tautan Edit dipilih, parameter ID pada URL berhasil menampilkan identitas record sesuai dengan data yang dipilih. Pengujian pada record dengan ID 1 menghasilkan parameter URL yang berbeda sesuai primary key masing-masing. Tampilan browser juga berhasil diarahkan ke bagian formulir Kontak menggunakan fragment #contact.
 
**Status pengujian:** [Berhasil] 
 
**Catatan kendala:** 
 
[Tidak ada] 

## E.4 Pengujian Penerimaan dan Validasi Primary Key melalui GET 
 
**Hasil pengujian:** 
 
| Parameter ID | Kondisi yang Diuji       | Hasil Aktual             | 
| ------------ | ------------------------ | ------------------------ | 
| `1`          | Bilangan bulat positif   | [Lolos validasi] | 
| `abc`        | Bukan bilangan bulat     | [Ditolak]       | 
| `0`          | Di bawah batas minimal 1 | [Ditolak]       | 
 
**Contoh URL yang diuji:** 
 - ID valid: `index.php?id=9#contact` 
 - ID tidak valid: `index.php?id=abc#contact` 
 - ID tidak valid: `index.php?id=0#contact` 
 
**Catatan hasil pengujian:** 
 
Pengujian penerimaan dan validasi primary key melalui GET berhasil dilakukan. ID berupa bilangan bulat positif lolos validasi dan tidak menampilkan pesan kesalahan. Sementara itu, nilai abc dan 0 ditolak serta menampilkan pesan ID data tidak valid.

**Status pengujian:** [Berhasil] 
 
**Catatan kendala:** 
 
[Tidak ada]