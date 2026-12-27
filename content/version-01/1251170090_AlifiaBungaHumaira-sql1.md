---
date: 2026-12-24T09:00:00+07:00
title: "SQL SELECT INTO dan INSERT INTO SELECT"
group: "SQL"
sorts: 1
terms: "programing"
owner: Alifia Bunga Humaira
description: "content description"
---

## GENERAL
SQL 'SELECT INTO' digunakan untuk membuat tabel baru dan mengisinya dengan data dari tabel yang sudah ada. Berguna untuk membuat cadangan atau tabel sementara untuk keperluan analisis. 

SQL 'INSERT INTO SELECT' digunakan untuk menyalin data dari tabel yang sudah ada dan memasukannya ke dalam tabel lain yang sudah ada. Sehingga mensyaratkan bahwa tipe data dalam tabel sumber dan tabel target harus sesuai.

## Attribute
SQL 'SELECT INTO'
- SELECT: Memilih kolom yang akan disalin
- INTO: Menentukan tabel baru
- FROM: Menentukan tabel sumber
- WHERE: Kondisi

SQL 'INSERT INTO SELECT'
- INSERT INTO: Mengambil dan memfilter data spesifik
- SELECT: Memilih kolom yang akan disalin
- FROM: Menentukan tabel sumber
- WHERE: Kondisi

## Example
**SQL SELECT INTO**
###  Membuat tabel cadangan 
Membuat tabel cadangan dengan menyalin semua kolom dan data ke tabel baru
```
SELECT * INTO MahasiswaBackup
FROM Mahasiswa;
```
### Membuat salinan cadangan di database lain
Membaut salinan cadangan tabel "Mahasiswa" di database lain ('Backup.mdb')
```
SELECT * INTO MahasiswaBackup2026 IN 'Backup.mdb'
FROM Mahasiswa;
```
###  Menyalin beberapa kolom
Menyalin beberapa kolom dari tabel "Mahasiswa" ke tabel baru
```
SELECT Cinderella, Belle INTO MahasiswaAkhir
FROM Mahasiswa;
```
###  Menambahkan data ke tabel yang sudah ada
Menambahkan data mahasiswa ke tabel yang sudah ada (tabel alumni) namun data lama tidak berubah
```
INSERT INTO Alumni (nama, program studi)
SELECT nama, program studi
FROM Mahasiswa;
```
###  Hanya menyalin salah satu data
Salin hanya mahasiswa Ilmu perpustakaan ke anggota himpunan
```
INSERT INTO AnggotaHimpunan (nama, NIM, semester)
SELECT nama, NIM, semester FROM Mahasiswa
WHERE Prodi = 'Ilmu Perpustakaan'
```

## Security and Privacy

Jangan merangkai query dengan meng-escape input secara manual dan beri seriap akun database hak akses seminimal mungkin, sepeti akses bisa dibatasi sampai tingkat tabel, kolom, atau baris.

## Technical Summary
SELECT INTO bekerja dengan menggabungkan dua operasi dalam satu perintah. Seperti menyusun struktur tabel baru dari metadata kueri, lalu langsung menyisipkan (insert) baris datanya tanpa menampilkan hasil ke layar pengguna.

INSERT INTO SELECT bekerja dengan mengambil baris, lalu hasilnya dimasukkan ke tabel yang sudah ada. Jumlah, urutan, dan tipe data kolom harus sesuai.

## Spesifications

ISO/IEC 9075 Database Language, dengan versi terbaru yang disebut SQL:2023.

## Compability

SQL Server, MySQL, MariaDB, SQLite

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1: W3Schools. *SQL INSERT INTO SELECT*, *SQL SELECT INTO* (https://www.w3schools.com/sql/default.asp)
- ref 2: PosgresSQL Global Development Group. *SELECT INTO*, *SQL conformance* (https://www.postgresql.org/docs/18/features.html)
- ref 3: OWASP Fondation. Database Security cheat sheet (https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html)


