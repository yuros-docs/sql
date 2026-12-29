---
date: 2026-12-24T09:00:00+07:00
title: SQL SUM()
group: SQL
sorts: 12
terms: query language
owner: Aliffia Fitri Syaqillah
description: Menjumlahkan nilai numerik dengan fungsi SUM() pada SQL
---

## General
Fungsi SUM() pada SQL: SUM() adalah fungsi SQL yang digunakan untuk menjumlahkan seluruh nilai dalam sebuah kolom yang berisi angka (numerik).

Sintaks SUM():
```sql
SELECT SUM(column_name)
FROM table_name
WHERE condition;
```
- Menggunakan WHERE: WHERE digunakan untuk menentukan kondisi atau memilih data tertentu yang ingin dijumlahkan.
- Menggunakan AS (Alias): AS digunakan untuk memberikan nama pada hasil penjumlahan agar lebih mudah dipahami.
- SUM() dengan GROUP BY: GROUP BY digunakan untuk mengelompokkan data yang memiliki kategori sama, kemudian SUM() menjumlahkan nilai dalam setiap kelompok.
- SUM() dengan Expression: Expression adalah operasi matematika yang dilakukan pada nilai sebelum dijumlahkan.

## Attribute

| Informasi | Penjelasan |
| --- | --- |
| Nilai NULL | Fungsi SUM() akan mengabaikan nilai NULL dalam kolom yang dihitung. |

## Example
## code snipet 1: SUM()
Contoh: universitas punya daftar biaya kuliah mahasiswa dan ingin mengetahui total seluruh biaya kuliah. Maka, universitas tidak perlu menjumlahkan satu persatu secara manual karena bisa menggunakan SUM(). Berikut tabel daftar biaya kuliah mahasiswa:

| StudentID | StudentName | Major | Semester | TuitionFee | City |
| --- | --- | --- | --- | --- | --- |
| 1 | Lippi | Informatika | 1 | 2500000 | Jakarta |
| 2 | Bunga | Manajemen | 5 | 3000000 | Bogor |
| 3 | Mutia | Informatika | 3 | 2750000 | Depok |
| 4 | Wafa | Akuntansi | 7 | 3500000 | Jakarta |
| 5 | Laras | Manajemen | 5 | 3250000 | Tangerang |

Keterangan:
- StudentID = ID mahasiswa.
- StudentName = Nama mahasiswa.
- Major = Program studi.
- Semester = Semester mahasiswa.
- TuitionFee = Biaya kuliah.
- City = Kota asal mahasiswa.

Maka kode SUM() yang digunakan untuk menjumlahkan seluruh biaya kuliah yaitu:
```sql
SELECT SUM(TuitionFee)
FROM Students;
```
Hasil:

| SUM(TuitionFee) |
| --- |
| 15000000 |

Jadi, total biaya kuliah adalah 15.000.000.

## code snipet 2: WHERE
Contoh: universitas ingin menjumlahkan biaya kuliah mahasiswa yang memiliki StudentID = 1. Maka, kode SUM() yang digunakan yaitu:
```sql
SELECT SUM(TuitionFee)
FROM Students
WHERE StudentID = 1;
```
Hasil:

| SUM(TuitionFee) |
| --- |
| 2500000 |

Hasil dari kode tersebut adalah 2500000.

## code snipet 3: AS (Alias)
Berikut kode SUM() yang digunakan yaitu:
```sql
SELECT SUM(TuitionFee) AS total
FROM Students;
```
Hasil:

| total |
| --- |
| 15000000 |

Maka hasilnya adalah total 15000000

## code snipet 4: GROUP BY
Contoh: universitas ingin mengetahui total biaya kuliah berdasarkan program studi maka kode SUM() yang digunakan yaitu:
```sql
SELECT Major, SUM(TuitionFee) AS [Total Tuition Fee]
FROM Students
GROUP BY Major;
```
Hasil:

| Major | Total Tuition Fee |
| --- | --- |
| Akuntansi | 3500000 |
| Informatika | 5250000 |
| Manajemen | 6250000 |

Hasil yang didapat adalah Informatika 5250000, Manajemen 6250000, Akuntansi 3500000.

## code snipet 5: Expression
Contoh: universitas ingin mengalikan setiap biaya kuliah dengan 2, kemudian menjumlahkan hasilnya. Maka kode SUM() yang digunakan yaitu:
```sql
SELECT SUM(TuitionFee * 2)
FROM Students;
```
Hasil:

| SUM(TuitionFee * 2) |
| --- |
| 30000000 |

Jadi, hasil yang didapat adalah 30.000.000, di mana setiap TuitionFee dikalikan 2 lalu dijumlahkan.

## Security and Privacy
SQL SUM() hanya menjumlahkan nilai dan tidak mengubah isi tabel. Namun, data seperti nama mahasiswa, kota asal, dan biaya kuliah merupakan data yang perlu dilindungi, sehingga akses terhadap tabel sebaiknya dibatasi hanya untuk pengguna yang berwenang.

## Technical Summary
SQL SUM() tidak memiliki ringkasan teknis khusus, karena hanya digunakan untuk menjumlahkan nilai numerik.

## Spesifications
SQL SUM() tidak memiliki spesifikasi teknis khusus, karena mengikuti sistem database yang digunakan.

## Compability
SQL SUM() dapat digunakan pada berbagai sistem database, seperti MySQL, MariaDB, PostgreSQL, SQL Server, dan SQLite. Penulisan alias dengan tanda `[ ]` dapat digunakan di SQL Server dan SQLite, sedangkan MySQL dan MariaDB umumnya menggunakan backtick, dan PostgreSQL menggunakan tanda kutip ganda.

## Reference
W3Schools. (n.d.). *SQL SUM() function*. https://www.w3schools.com/sql/sql_sum.asp
