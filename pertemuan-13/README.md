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

## F.7 Pengujian Pengambilan Satu Record Menggunakan MySQLi Prepared Statement

### 1. Kueri SELECT 
 
Kueri yang digunakan untuk mengambil satu record berdasarkan primary key: 
 
```sql 
SELECT * FROM tbl_kontak_2622500007 WHERE id = ? 
``` 
 
### 2. Penggunaan MySQLi Prepared Statement 
 - `mysqli_prepare()`: menyiapkan statement SELECT. 
 - `mysqli_stmt_bind_param()`: mengikat parameter ID menggunakan tipe `i` (integer). 
 - `mysqli_stmt_execute()`: menjalankan statement. 
 - `mysqli_stmt_get_result()`: mengambil hasil kueri. 
 - `mysqli_fetch_assoc()`: mengambil satu record dalam bentuk larik asosiatif. 
 - `mysqli_free_result()`: melepaskan hasil kueri. 
 - `mysqli_stmt_close()`: menutup statement. 
 
### 3. Penanganan Kondisi 
 
| Kondisi                   | Pesan aplikasi                           | 
| ------------------------- | ---------------------------------------- | 
| Persiapan statement gagal | Kueri pengambilan data gagal disiapkan.  | 
| Eksekusi kueri gagal      | Kueri pengambilan data gagal dijalankan. | 
| Hasil kueri gagal dibaca  | Hasil pengambilan data gagal dibaca.     | 
| Record tidak ditemukan    | Data dengan ID tersebut tidak ditemukan. | 
| Record ditemukan          | Data berhasil ditemukan.                 | 
 
### 4. Hasil Pengujian 
 
| ID yang Diuji | Kondisi Record        | Pesan Aktual                 | Hasil                 | 
| ------------- | --------------------- | ---------------------------- | --------------------- | 
| 9             | Record tersedia       | [Data berhasil ditemukan]    |              [Sesuai] | 
| 122           | Record tidak tersedia | [Data dengan ID tersebut tidak ditemukan] | [Sesuai] | 
 
### 5. Catatan Hasil Pengujian

Pengujian pengambilan satu record berdasarkan primary key berhasil dilakukan. Aplikasi dapat mengambil data berdasarkan ID yang tersedia dan menampilkan pesan keberhasilan. Ketika menggunakan ID positif yang tidak tersedia dalam database, aplikasi menampilkan pesan bahwa data tidak ditemukan.
 
**Status pengujian:** [Berhasil] 
 
**Catatan kendala:** 
 
[Tidak ada] 

## G. 2 Pengolahan Data Minat untuk Checkbox 
 
**Kode pengolahan:** 
 
```php 
$minatForm = $recordDitemukan 
    ? array_map("trim", explode(",", $dataEdit["minat"])) 
    : ($oldInput["minat"] ?? []); 
``` 
 
**Hasil pemeriksaan kode:** 
 - Sumber data mode edit: `$dataEdit["minat"]` 
 - Pemisah data: koma (`,`) 
 - Fungsi pemisah teks: `explode()` 
 - Fungsi penghapus spasi: `array_map("trim", ...)` 
 - Sumber data mode tambah: `$oldInput["minat"]` 
 
**Contoh perubahan data:** 
 
Data teks: `HTML, CSS` 
 
Hasil larik: `["HTML", "CSS"]` 
 
**Catatan hasil pemeriksaan:** 
 
Kode pengolahan data minat telah ditambahkan pada berkas index.php tepat setelah deklarasi $nilaiForm. Pada mode edit, data minat yang diperoleh dari database diubah menjadi larik menggunakan fungsi explode() dan array_map("trim", ...). Pada mode tambah, data minat tetap menggunakan $oldInput["minat"] atau larik kosong apabila tidak tersedia.

Berdasarkan pemeriksaan kode, penentuan sumber data dan proses pengolahan minat telah sesuai dengan instruksi modul P13. Pemeriksaan tampilan checkbox akan dilakukan pada tahap penerapan elemen checkbox berikutnya.
 
**Status pemeriksaan:** [Sesuai] 
 
**Catatan kendala:** 
 
[Tidak ada]

## G.3 Penerapan Nilai Awal pada Input dan Textarea 
 
**Elemen formulir yang diperbarui:** 
 
| Elemen   | Sumber nilai             | Pengamanan keluaran | 
| -------- | ------------------------ | ------------------- | 
| Nama     | `$nilaiForm["nama"]`     | `bersihkan()`       | 
| Email    | `$nilaiForm["email"]`    | `bersihkan()`       | 
| Semester | `$nilaiForm["semester"]` | `bersihkan()`       | 
| Tanggal  | `$ nilaiForm["tanggal"]`  | `bersihkan()`       | 
| Pesan    | `$nilaiForm["pesan"]`    | `bersihkan()`       | 
 
**Hasil pemeriksaan kode:** 
 - Input nama: [Sesuai] 
 - Input email: [Sesuai] 
 - Input semester: [Sesuai] 
 - Input tanggal: [Sesuai] 
 - Textarea pesan: [Sesuai] 
 
**Catatan hasil pemeriksaan:** 
 
Penerapan nilai awal pada formulir telah dilakukan dengan menggunakan variabel $nilaiForm sebagai sumber data untuk input nama, email, semester, tanggal, dan textarea pesan. Setiap nilai ditampilkan menggunakan fungsi bersihkan() untuk mengamankan keluaran HTML.

Pada elemen input, nilai awal ditampilkan melalui atribut value, sedangkan pada elemen textarea nilai ditampilkan di antara tag pembuka dan penutup. Dengan perubahan ini, formulir dapat menampilkan data lama dari database ketika berada dalam mode edit serta tetap mempertahankan mekanisme old input pada mode tambah.
 
**Status pemeriksaan:** [Sesuai] 
 
**Catatan kendala:** 
 
[Tidak ada]

## G.4 Pengujian Prefill Radio, Checkbox, dan Select 
 
**Data pilihan pada record yang diuji:** 
 - ID record: [1] 
 - Jenis pesan: [Saran] 
 - Minat: [HTML/CSS] 
 - Program studi: [SI] 
 
**Hasil pemeriksaan formulir edit:** 
 
| Elemen               | Data pada record        | Hasil tampilan        | 
| -------------------- | ----------------------- | --------------------- | 
| Radio jenis pesan    | [Nilai record]          | [Sesuai]              | 
| Checkbox HTML        | [Dipilih/Tidak dipilih] | [Sesuai]              | 
| Checkbox CSS         | [Dipilih/Tidak dipilih] | [Sesuai]              | 
| Select program studi | [Nilai record]          | [Sesuai]              | 
 
**Pemeriksaan formulir tambah:** 
 - Radio jenis pesan: [Sesuai] 
 - Checkbox minat: [Sesuai] 
 - Select program studi: [Sesuai] 
 
**Catatan hasil pengujian:** 
 
Pengujian dilakukan untuk memastikan pilihan radio, checkbox, dan select pada formulir edit dapat menampilkan nilai sesuai dengan data yang tersimpan di database. Hasil pemeriksaan menunjukkan bahwa pilihan jenis pesan, topik minat, dan program studi ditampilkan sesuai dengan data record yang dipilih.

Pada formulir tambah, mekanisme old input juga tetap dapat digunakan untuk mempertahankan pilihan sebelumnya apabila terjadi kesalahan validasi. Dengan demikian, penerapan prefill pada formulir edit tidak mengganggu fungsionalitas formulir tambah.
 
**Status pengujian:** [Berhasil] 
 
**Catatan kendala:** 
 
[Tidak ada]

## G.5 Pengujian Mode Formulir Tambah dan Edit 

### 1. Mode Tambah 
- Tombol Kirim: [Ditampilkan] 
- Tombol Batal: [Ditampilkan] 
- Validasi JavaScript: [Berfungsi] 

### 2. Mode Edit 
- Data awal formulir: [Sesuai] 
- Tombol Kirim: [Tidak Ditampilkan] 
- Tombol Batal: [Tidak Ditampilkan] 
- Keterangan penyimpanan perubahan P14: [Ditampilkan] 
- Pengiriman formulir edit: [Dicegah] 

**Catatan hasil pengujian:** 
Pengujian dilakukan untuk memastikan formulir dapat membedakan mode tambah dan mode edit. Pada mode tambah, tombol Kirim dan Batal tetap ditampilkan serta validasi JavaScript tetap berfungsi seperti pada P12.

Pada mode edit, formulir menampilkan data awal sesuai dengan record yang dipilih. Tombol Kirim dan Batal tidak ditampilkan, serta terdapat keterangan bahwa penyimpanan perubahan akan diterapkan pada P14. Pengiriman formulir edit juga dicegah sehingga formulir hanya digunakan untuk menampilkan data awal.

Dengan demikian, fungsionalitas formulir tambah tetap dipertahankan, sedangkan formulir edit mengikuti batas implementasi P13.

**Batas implementasi P13:** 
Formulir edit belum memiliki mekanisme penyimpanan perubahan. Operasi UPDATE akan dikembangkan 
pada P14. 

**Status pengujian:** [Berhasil] 

**Catatan kendala:** 
[Tidak ada] 

