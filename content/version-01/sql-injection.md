---
date: 2026-12-29T09:00:00+07:00
title: "SQL Injection"
group: "SQL"
sorts: 1
terms: "programming"
owner: Dimas Adikara Syamsuddin 
description: "Penjelasan dan contoh dari SQL Injection"
---

# SQL INJECTION 

SQL injection adalah teknik injeksi kode yang dapat menghancurkan basis data Anda. SQL injection merupakan teknik peretasan web yang umum.

Injeksi SQL terjadi ketika penyerang memasukkan kode SQL berbahaya ke dalam kolom input pengguna, dan dengan cara ini dapat membaca, memodifikasi, atau menghapus data sensitif dalam basis data.

Serangan SQL injection biasanya terjadi ketika Anda meminta input dari pengguna, seperti nama pengguna/ID pengguna, dan alih-alih memberikan nama/ID, penyerang memasukkan perintah SQL yang mengeksekusi sesuatu di basis data Anda.

Perhatikan contoh berikut yang membuat SELECTpernyataan dengan menambahkan variabel (txtUserId) ke string pilihan. Variabel tersebut diambil dari input pengguna (getRequestString):

## Contoh
```
txtName = getRequestString("StudentName");
txtSQL = "SELECT * FROM Students WHERE Name = '" + txtName + "'";
```

Bagian selanjutnya dari bab ini menjelaskan potensi bahaya penggunaan input pengguna dalam pernyataan SQL.

Bab-bab selanjutnya menunjukkan metode paling efektif untuk **mencegah injeksi SQL**, menggunakan [Parameter SQL](https://www.w3schools.com/sql/sql_parameterized_queries.asp) dan [Pernyataan SQL yang Disiapkan](https://www.w3schools.com/sql/sql_prepared_statements.asp) .

## SQL Injection Berdasarkan 1=1 Selalu Benar

Perhatikan kembali contoh di atas. Tujuan asli dari kode SQL tersebut adalah untuk memilih pengguna dengan ID pengguna tertentu.

Jika tidak ada yang mencegah pengguna memasukkan input yang "salah", pengguna dapat memasukkan input yang "cerdas" seperti ini:

UserId:
```
105 OR 1=1
```

Kemudian, pernyataan SQL akan terlihat seperti ini:
```
SELECT * FROM Products WHERE ProductId = 10 OR 1=1;
```

SQL di atas valid dan akan mengembalikan SEMUA baris dari tabel "Users", karena **OR 1=1** selalu BENAR.

Apakah contoh di atas terlihat berbahaya? Bagaimana jika tabel "Pengguna" berisi nama dan kata sandi?

Seorang peretas dapat mengakses semua nama pengguna dan kata sandi dalam sebuah basis data hanya dengan memasukkan 105 ATAU 1=1 ke dalam kolom input.

## Injeksi SQL Berdasarkan OR ""="" Selalu Benar
Berikut adalah contoh proses login pengguna di sebuah situs web:

Nama pengguna:
```
John Doe
```

Kata sandi:
```
myPass
```

## Contoh
```
uName = getRequestString("username");
uPass = getRequestString("userpassword");

sql = 'SELECT * FROM Users WHERE Name ="' + uName + '" AND Pass ="' + uPass + '"'
```

## Hasil 
```
SELECT * FROM Users WHERE Name ="John Doe" AND Pass ="myPass"
Seorang peretas dapat mengakses nama pengguna dan kata sandi dalam basis data hanya dengan memasukkan " ATAU ""=" ke dalam kotak teks nama pengguna atau kata sandi:
```

Nama Pengguna:
```
" or ""="
```

Kata sandi:
```
" or ""="
```

Pernyataan SQL sekarang akan terlihat seperti ini:

## Hasil 
```
SELECT * FROM Users WHERE Name ="" or ""="" AND Pass ="" or ""=""
```

SQL di atas valid dan akan mengembalikan SEMUA baris dari tabel "Users", karena OR ""="" selalu TRUE.

## Injeksi SQL dari Pernyataan SQL yang Diproses Secara Berkelompok

Pernyataan SQL yang dikelompokkan adalah kumpulan dua atau lebih pernyataan SQL, yang dipisahkan oleh titik koma.

Pernyataan SQL di bawah ini akan mengembalikan semua baris dari tabel "Users", kemudian menghapus tabel "Suppliers".

## Contoh
```
SELECT * FROM Users; DROP TABLE Suppliers;
```

Perhatikan contoh berikut:

## Contoh
```
txtUserId = getRequestString("UserId");
txtSQL = "SELECT * FROM Users WHERE UserId = " + txtUserId;
```

Dan masukan berikut ini:

ID pengguna:
105; DROP TABLE Suppliers

Pernyataan SQL yang valid akan terlihat seperti ini:

## Hasil
```
SELECT * FROM Users WHERE UserId = 105; DROP TABLE Suppliers;
```
https://www.w3schools.com/sql/sql_injection.asp
