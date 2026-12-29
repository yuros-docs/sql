---
tanggal: 25 Desember 2026
judul: SQL Constraints
kelompok: ""
jenis: 1
ketentuan: pemograman
pemilik: Raisha Robiatus Sholihah
keterangan: Penjelasan SQL Constraints beserta contoh kode
---

#### General ####

SQL Constraints bisa dibilang sebagai "tata tertib" untuk data di dalam tabel. Fungsinya menyaring data yang ingin masuk, supaya isi tabel tetap akurat dan bisa dipercaya. Kalau ada perintah yang melanggar aturan tersebut, database akan menolaknya sehingga perintah itu gagal dijalankan.

Constraints bisa dibuat pada dua kesempatan:

* Sejak awal, bersamaan dengan pembuatan tabel lewat CREATE TABLE.
* Belakangan, saat tabelnya sudah ada, dengan menggunakan ALTER TABLE.

#### Attribute ####
|Atribut|Fungsi|
|-------|------|
|NOT NULL|Kolom wajib diisi, tidak boleh bernilai NULL|
|UNIQUE|Isi kolom tidak boleh kembar antarbaris|
|PRIMARY KEY|Semacam "KTP" tiap baris, harus unik dan tidak boleh NULL|
|FOREIGN KEY|Penghubung antartabel, mencegah hubungan data menjadi rusak|
|CHECK|Data hanya diterima jika memenuhi syarat tertentu|
|DEFAULT|Nilai otomatis jika kolom tidak disebutkan saat menambah data|
|CREATE INDEX|Membuat indeks supaya pencarian data lebih cepat|

Catatan: CREATE INDEX sering dibahas bersama constraints, tetapi secara teknis bukan constraint. Pengecualiannya, CREATE UNIQUE INDEX juga mencegah data kembar.

#### Example ####

Berikut lima contoh penggunaan SQL Constraints.

#### code snipet 1 ####

##### PRIMARY KEY (Data Mahasiswa) #####
```
CREATE TABLE Mahasiswa (
    NIM int PRIMARY KEY,
    Nama varchar(100)
);
```
NIM menjadi identitas tiap mahasiswa, jadi tidak boleh kembar atau kosong.

#### code snipet 2 ####

##### FOREIGN KEY (Data Kelas dan Murid) #####
```
CREATE TABLE Kelas (
    IDKelas int PRIMARY KEY,
    NamaKelas varchar(50)
);

CREATE TABLE Murid (
    IDMurid int PRIMARY KEY,
    Nama varchar(100),
    IDKelas int,
    FOREIGN KEY (IDKelas) REFERENCES Kelas(IDKelas)
);
```
IDKelas menghubungkan murid dengan kelasnya, sehingga murid tidak bisa dimasukkan ke kelas yang tidak terdaftar.

#### code snipet 3 ####

##### CHECK (Data Produk) #####
```
CREATE TABLE Barang (
    NamaBarang varchar(100),
    Harga int CHECK (Harga > 0)
);
```
Harga yang diisi harus lebih dari 0.

#### code snipet 4 ####

##### DEFAULT (Data Pembayaran) #####
```
CREATE TABLE Pembayaran (
    IDBayar int,
    Status varchar(20) DEFAULT 'Belum Lunas'
);
```
Status otomatis berisi 'Belum Lunas' jika tidak disebutkan.

#### code snipet 5 ####

##### CREATE INDEX (Pencarian Nama Siswa) #####
```
CREATE TABLE Siswa (
    NIS int PRIMARY KEY,
    Nama varchar(100)
);
CREATE INDEX idx_nama_siswa
ON Siswa (Nama);
```
Indeks pada kolom Nama membantu mempercepat pencarian siswa.

#### Security and Privacy ####
* Constraints menjaga kebenaran data, tetapi tidak mengatur siapa yang boleh membacanya. Hak akses pengguna tetap perlu diatur.
* Constraints tidak mencegah SQL Injection. Gunakan parameterized query di aplikasi.
* Pesan error database sebaiknya tidak ditampilkan mentah kepada pengguna, karena bisa membocorkan nama tabel, kolom, atau data yang sudah terdaftar.
* Data pribadi seperti NIM, nama, dan nomor HP perlu dibatasi aksesnya dan dikelola sesuai aturan perlindungan data pribadi.
* Cadangkan data sebelum mengubah struktur tabel dengan ALTER TABLE.
  
#### Technical Summary ####
* Constraint pada satu kolom bisa ditulis di samping kolomnya. Constraint yang melibatkan beberapa kolom ditulis terpisah di tingkat tabel.
* Constraint bisa diberi nama dengan kata CONSTRAINT supaya mudah dihapus.
* Satu tabel hanya boleh punya satu PRIMARY KEY, tetapi boleh punya banyak UNIQUE.
* CHECK hanya menolak kondisi yang bernilai salah. Nilai NULL tetap lolos, jadi tambahkan NOT NULL jika kolom wajib diisi.
* Menambahkan constraint ke tabel yang sudah berisi data bisa gagal jika data lama melanggarnya.
* Indeks mempercepat pencarian, tetapi memakai ruang penyimpanan dan menambah beban saat data ditulis.
  
#### Spesifications ####
|Aspek|Keterangan|
|-----|----------|
|Bahasa|SQL (Structured Query Language)|
|Standar|ISO/IEC 9075. CREATE INDEX tidak termasuk dalam standar ini|
|Jenis perintah|DDL (Data Definition Language)|
|Perintah utama|CREATE TABLE, ALTER TABLE, CREATE INDEX|
|Penerapan|Dijalankan oleh sistem database saat data diubah|

#### Compability ####
|Database|Dukungan|Catatan|
|--------|--------|-------|
|MySQL|Didukung|CHECK baru diberlakukan mulai versi 8.0.16|
|SQL Server|Didukung|UNIQUE hanya mengizinkan satu nilai NULL pada satu kolom|
|Oracle|Didukung|Penulisan ALTER TABLE memakai MODIFY untuk mengubah kolom|
|PostgreSQL|Didukung|Mendukung seluruh jenis di dokumen ini|
|SQLite|Didukung dengan batasan|FOREIGN KEY perlu diaktifkan dengan PRAGMA foreign_keys = ON, dan ALTER TABLE terbatas|
|MS Access|Didukung sebagian|DEFAULT lewat DDL hanya bisa dijalankan melalui OLE DB/ADO, bukan tampilan SQL biasa|

#### Reference ####
W3Schools. (t.t.). SQL constraints. Diakses 25 Desember 2026, dari https://www.w3schools.com/sql/sql_constraints.asp



