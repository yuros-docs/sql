---
date: 2026-12-24T09:00:00+07:00
title: "SQL SELECT INTO"
group: 3C
sorts: 1
terms: "programing"
owner: Alifia Bunga Humaira
description: "content description"
---

## GENERAL
SQL 'SELECT INTO' digunakan untuk membuat tabel baru dan mengisinya dengan data dari tabel yang sudah ada. Berguna untuk membuat cadangan atau tabel sementara untuk keperluan analisis. 

## Attribute
SQL 'SELECT INTO'
- SELECT: Memilih kolom yang akan disalin
- INTO: Menentukan tabel baru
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
###  Membuat rekap mata kuliah
```
SELECT m.NIM, m.Nama, k.Semester
INTO PesertaBasisData
FROM Mahasiswa m
JOIN KRS k ON m.NIM = k.NIM
WHERE k.MataKuliah = 'Basis Data';
```
###  Membuat tabel angkatan24
```
SELECT NIM, Nama, Prodi
INTO MahasiswaAngkatan2024
FROM Mahasiswa
WHERE Angkatan = 2024;
```

## Security and Privacy

Jangan merangkai query dengan meng-escape input secara manual dan beri seriap akun database hak akses seminimal mungkin, sepeti akses bisa dibatasi sampai tingkat tabel, kolom, atau baris.

## Technical Summary
SELECT INTO bekerja dengan menggabungkan dua operasi dalam satu perintah. Seperti menyusun struktur tabel baru dari metadata kueri, lalu langsung menyisipkan (insert) baris datanya tanpa menampilkan hasil ke layar pengguna.

## Spesifications

ISO/IEC 9075 Database Language, dengan versi terbaru yang disebut SQL:2023.

## Compability

SQL Server, MySQL, MariaDB, SQLite

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1: W3Schools. *SQL INSERT INTO SELECT*, *SQL SELECT INTO* (https://www.w3schools.com/sql/default.asp)
- ref 2: PosgresSQL Global Development Group. *SELECT INTO*, *SQL conformance* (https://www.postgresql.org/docs/18/features.html)
- ref 3: OWASP Fondation. Database Security cheat sheet (https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html)


