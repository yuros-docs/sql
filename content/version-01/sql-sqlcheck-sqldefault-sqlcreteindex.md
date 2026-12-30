# SQL CHECK, SQL DEFAULT, SQL CREATE INDEX 
| Properti | Nilai |
| :--- | :--- |
| date | 2026-12-27 T09: 00 : 00+07 : 00 |
| title | SQL CHECK, SQL DEFAULT, SQL CREATE INDEX |
| group | 3C |
| sorts | 60, 61, 62 |
| terms | query languange |
| owner | Sabrina Aulia Hafazah |
| description | Dokumentasi penjelasan SQL CHECK, DEFAULT, dan CREATE INDEX |

---

## General
SQL mempunyai beberapa fitur yang dapat digunakan untuk mengatur data dalam sebuah database. Selain perintah untuk menambahkan, mengubah, dan menghapus data, SQL juga menyediakan constraint dan index yang membantu pengelolaan tabel. Pada materi ini terdapat tiga pembahasan, yaitu SQL CHECK, SQL DEFAULT, dan SQL CREATE INDEX. 

**SQL CHECK** digunakan untuk memberikan batasan terhadap data yang dimasukkan ke dalam tabel.

**SQL Default** berfungsi memberikan nilai secara otomatis apabila pengguna tidak menentukann nilai pada kolom tertentu.

**SQL CREATE INDEX** digunakan untuk membuat indeks agar pencarian data dalam tabel dapat dilakukan dengan lebih cepat. 

## Attribute
**1.SQL CHECK**

SQL CHECK memiliki beberapa karakteristik dalam penggunannya, yaitu: 

-digunakan untuk membatasi nilai yang dapat dimasukkan ke dalam kolom

-memiliki kondisi tertentu yang haru dipenuhi oleh data

-bisa diterapkan pada satu kolom maupun beberapa kolom sekaligus

-dapat ditambahkan ketika membuat tabel menggunakan CREATE TABLE.

-bisa ditambahkan atau dihapus pada tabel yang sudah ada menggunakan ALTER TABLE 

**2.SQL DEFAULT**

SQL DEFAULT memiliki beberapa karakteristik yaitu : 

-memberikan nilai secara otomatis ketika pengguna tidak menentukan nilai suatu kolom

-nilai default dapat berupa teks, angka, maupun tanggal.

-bisa digunakann ketika membuat tabel baru

-bisa ditambahkan atau diubah pada tabel yang sudah dibuat

-setiap database mempunyai aturan sintaks yang mungkin berbeda dalam mengatur DEFAULT. 

**3.SQL CREATE INDEX**

Mempunyai karakteristik berikut :

-digunakan untuk membantu mempercepat pencarian data

-indeks dapat dibuat berdasarkan satu kolom atau gabungan beberapa kolom

-memiliki jenis non-unique index dan unique index

-membutuhkan ruang penyimpanan tambahan 

-dapat mempengaruhi kecepatan proses, penambahan, perubahan, dan penghapusan data karena indeks, juga perlu diperbarui 

## Example

Berikut 5 contoh penggunaan SQL Check, SQL Default, dan SQL Create Index 

###  code snipet 1 -- CHECK CONSTRAINT pada CREATE TABEL 

Pada contoh ini cara membuat CHECK Constraint ketika tabel dibuat. Pada contoh ini, kolom 'Age' mempuunyai batasan usia mahasiswa harus minimal 19 tahun 

        CREATE TABLE Mahasiswa 

                ID int PRIMARY KEY, 

                Name varchar(100) NOT NULL, 

                Age int CHECK (Age >= 19)

        );        

###  code snipet 2 -- DEFAULT Constraint pada CREATE TABLE

Contoh dibawah ini membuat tabel Mahasiswa dengan nilai default aktif pada kolom Status. Kalau pengguna tidak memasukkan nilai status ketika menambahkan data, sistem akan menggunakan nilai aktif 

        CREATE TABLE (

                ID int PRIMARY KEY, 

                Name varchar(100) NOT NULL, 

                Umur int, 

                Status varchar(50) DEFAULT 'Aktif'

        );

###  code snipet 3 -- SQL CREATE INDEX  pada satu kolom 

Contoh berikut membuat indeks bernama idx_name pada kolom Name dalam tabel Mahasiswa. Indeks ini membantu mempercepat pencarian berdasarkan nama Mahasiswa 

            CREATE INDEX idx_name

            ON Mahasiswa (Name);

    indeks ini termasuk non-unique index sehingga nilai yang sama tetap diperbolehkan.

###  code snipet 4 -- SQL CREATE UNIQUE INDEX 

contoh berikut membuat indeks unik pada kolom NIM. Indeks ini memastikan bahwa setiap mahasiswa memiliki NIM yang berbeda.

        CREATE UNIQUE INDEX idx_NIM

        ON Mahasiswa (NIM) 

###  code snipet 5 --SQL Alter table untuk menambahkan Check dan Default 

contoh berikut menggunakan ALTER TABLE untuk menambahkan constraint pada tabel yang sudah dibuat sebelumnya

        ALTER TABLE Mahasiswa

        ADD CONSTRAINT chk_MahasiswaAge 

        CHECK (Age >= 19);

        ALTER TABLE Mahasiswa 

        ADD CONSTRAINT df_Status

        DEFAULT 'Aktif' FOR Status; 

## Security and Privacy

**SQL CHECK** 

-membantu mencegah masuknya data yang tidak sesuai dengan aturan

-mengurangi kesalahan input, misal salah input umur

-membantu menjaga validitas data yang disimpan 

**SQL DEAFULT**

-menghindari kolom tertentu tidak memiliki nilai ketikan nilai otomatis diperlukan

-membantu menjaga konsistensi data

-nilai default tidak boleh dianggap sebagai pengganti validasi keamanan

**SQL CREATE INDEX**

-indeks bisa meningkatkan efisiensi pencarian data 

-indeks bisa menyimpan salinan nilai kolom dan informasi lokasi baris sehingga membutuhkan ruang penyimpnan tambahan 

-pengaturan hak akses terhadap database tetap diperlukan agar pengguna yang tidak berwenang tidak dapat mengakses atau mengubah data 

## Technical Summary

**SQL CHECK**, memvalidasi data berdasarkan kondisi tertentu 

**SQL DEFAULT**, memberikan nilai otomatis pada kolom

**SQL CREATE INDEX**, mempercepat pencarian dan pengambilan data 

**SQL UNIQUE INDEX**, memastikan nilai indeks tidak duplikat

**SQL ALTER TABLE** mengubah struktur tabel 

**SQL DROP INDEX**, menghapus indeks 

## Spesifications

**1.SQL CHECK**

-menggunakan ekspresi logika untuk memeriksa nilai

-menggunakan operator perbandingan seperti =, >, <, >=, dan <=

-bisa menggabungkan beberapa kondisi menggunakan AND dan OR. 

-bisa diterapkan pada satu atau lebih kolom

**2.SQL DEAFULT**

-mendukung nilai default berupa ngka, teks, dan tanggal sesuai tipe data kolom

-perilaku ketika nilai NULL dimasukkan bergantung pada perintah INSERT dan definisi kolom

**3.SQL CREATE INDEX**

-mendukung indeks satu kolom

-mendukung unique dan no-unique index

- memerlukan ruang penyimpanan tambahan

- -kinerja indeks dipengaruhi oleh jumlah data, struktur indeks, dan pola pencarianl;

## Compability

| fitur | MySQL | SQL Server |
| --- | --- | --- |
| CHECK | didukung | didukung |
| DEFAULT | didukung | didukung |
| CREATE INDEX | didukung | didukung |
| UNIQUE INDEX | didukung | didukung |



## Reference


W3Shools. (n.d). SQL CHECK Constraint. https://www.w3schools.com/sql/sql_check.asp

-W3Schools. (n.d). SQL DEFAULT Constraint. https://www.w3schools.com/sql/sql_default.asp

-W3Schools. (n.d). SQL CREATE INDEX https://www.w3schools.com/sql/sql_create_index.asp


