---
date: 2026-12-28
title: SQL WHERE AND ORDER BY
group: SQL
sorts: 6
terms: programming
owner: SITI NUR HANIFAH
description: Dokumentasi mengenai penggunaan operator WHERE dan ORDER BY dalam SQL
---

## General
SQL WHERE adalah sebuah operator yang digunakan untuk memilih data yang didasarkan pada kondisi atau tipe tertentu, dengan cara mengambil baris data yang sudah ditentukan. sedangkan SQL ORDER BY adalah sebuah operator yang  dipakai untuk mengurutkan hasil query berdasarkan satu kolom atau lebih, baik naik maupun turun.

### 2. Sintaks SQL WHERE AND ORDER BY
```
SELECT column1 and column2 ...
FROM table_name
WHERE condition

SELECT kolom1, kolom2, ...
FROM nama_tabel
ORDER BY kolom1, kolom2, ... ASC|DESC;
```
Keterangan:
- SELECT : digunakan untuk menentukan kolom yang ingin ditampilkan
- FROM : digunakan untuk menentukan tabel yang akan dicari
- WHERE : digunakan untuk memberikan kondisi pencarian

## Attribute
Ada beberapa hal yang bisa diperhatikan dalam penggunaan operator WHERE:

1. operator WHERE bisa digunakan untuk memilih databerdasarkan tabel yang didasarkan oleh kondisi
2. menuliskan unsur WHERE hanya pada data yang sudah sesuai dengan data yang diccari
3. operator WHERE bisa digunakan untuk membandingkan nilai, kaya `=`, `>`, `<`.
4. operator WHERE bisa juga digabung sama OR dan AND

ada beberapa hal yang harus di perhatikan dalam penggunaan operator ORDER BY:
1. Operator ORDER BY biasanya digunakan untuk memilih kolom acuan pengurutan data.
2. ASC (Ascending) digunakan untuk mengurutkan data dari nilai yang terkecil hingga terbesar, atau teks dari A ke Z.
3. DESC (Descending) berfungsi untuk mengurutkan data dari nilai yang terbesar hingga ke terkecil, atau teks dari Z ke A.
4. Multiple Columns digunakan untuk mengurutkan berdasarkan dua kolom atau lebih. 
5. Column Name  digunakan untuk menulis nama serta kolom tabel yang akan digunakan sebagai acuan urutan.
6. Column Position digunakan untuk menulis nomor posisi kolom dalam SELECT.
7. WHERE digunakan untuk menyaring data menggunakan operator WHERE lalu mengurutkan hasilnya menggunakan operator ORDER BY.
8. LIMIT Digunakan untuk membatasi jumlah baris yang tampil setelah ORDER BY mengurutkan data.
## Example

###  Contoh 1
```
Mengambil data mahasiswa yang berasal dari Bandung, lalu mengambil mahasiswa dengan nilai minimal 85.

```sql
-- Filter teks (pakai petik tunggal)
SELECT nama, kota, nilai
FROM mahasiswa
WHERE kota = 'Bandung';

-- Filter angka (tanpa petik)
SELECT nama, kelas, nilai
FROM mahasiswa
WHERE nilai >= 85;
```

###  Contoh 2
```
-- Nilai antara 75 sampai 90 (inklusif)
SELECT nama, nilai
FROM mahasiswa
WHERE nilai BETWEEN 75 AND 90;

-- Nama yang huruf awalnya 'A'
SELECT nama, kota
FROM mahasiswa
WHERE nama LIKE 'A%';

-- Mahasiswa dari Jakarta atau Surabaya
SELECT nama, kota
FROM mahasiswa
WHERE kota IN ('Jakarta', 'Surabaya');

-- Mahasiswa selain kelas 3C
SELECT nama, kelas
FROM mahasiswa
WHERE kelas <> '3C';
```
###  Contoh 3
```
-- Nilai tertinggi ke terendah
SELECT nama, kelas, nilai
FROM mahasiswa
ORDER BY nilai DESC;

-- Nama dari A ke Z (ASC boleh tidak ditulis)
SELECT nama, kota, nilai
FROM mahasiswa
ORDER BY nama ASC;
```
###  Contoh 4
```
```sql
SELECT nama, kota, nilai
FROM mahasiswa
ORDER BY kota ASC, nilai DESC;
```
###  Contoh 5
Mengurutkan hasil yang sudah disaring
```
SELECT CustomerName, City
FROM Customers
WHERE Country = 'Brazil'
ORDER BY CustomerName;
```
## Security and Privacy
operator WHERE  digunakan untuk menyaring data berdasarkan beberapa kondisi. Tapi, tidak mengatur hak akses database. 
operator ORDER BY digunakan untuk mengatur urutan tampilan tanpa mengubah atau menghapus data, dengan menyusun query secara benar, mengakses serta mengurutkan data sesuai hak akses. untuk mencegah SQL injection dengan memvalidasi input memakai daftar kolom dan arah urutan yang diizinkan, serta tidak menampilkan atau mengurutkan informasi pribadi jika tidak perlu.

## Spesifications
tidak ada spesifikasi khusus

## Compability
Operator WHERE adalah bagian dari SQL standar, jadi operator tersebut bisa dipakai di MySQL, PostgreSQL, SQL Server, Oracle, dan SQLite.
Operator ORDER BY dapat digunakan dalam berbagai macam sistem manajemen database

## Reference
1. [SQL WHERE Clause (W3Schools)](https://www.w3schools.com/sql/sql_where.asp)
2. [SQL ORDER BY Keyword (W3Schools)](https://www.w3schools.com/sql/sql_orderby.asp)

