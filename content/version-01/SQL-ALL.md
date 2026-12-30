---
date: 2026-12-24T09:00:00+07:00
title: "SQL ANY"
group: "SQL"
sorts: 39
terms: "database"
owner: Muhamad Zulfi Alfa Rhizzi
description: "Penjelasan umum, sintaks, contoh penerapan, keamanan, dan kompatibilitas operator SQL ANY."
---

## General
Operator ANY pada SQL membandingkan satu nilai ekspresi di sisi kiri dengan setiap nilai hasil subquery di sisi kanan secara satu per satu. Kondisi bernilai TRUE jika minimal satu perbandingan memenuhi syarat, dan wajib dipasangkan dengan operator perbandingan standar (=, <>, !=, >, >=, <, <=).
#### Sintaks Dasar
``` 
SELECT nama_kolom FROM nama_tabel
WHERE nama_kolom operator ANY (subquery);
```

- SELECT, ini buat nampilin kolom apa yang di mau.
- FROM, from ini maksudnya datanya diambil dari tabel yang mana.
- WHERE, bagian ini buat nyaring data sesuai syaratnya
- Operator, ini tanda buat ngebandingin kayak: = (sama), <> atau != (tidak sama), > (lebih besar), < (lebih kecil), >= / <= (lebih besar/kecil atau sama).
- ANY, bagian ini cukup minimal satu aja nilai di daftar yang cocok, jadi kalau cocok bisa langsung lolos.
- (subquery), bagian dimana perintah SELECT kecil di dalam kurung yang jalan duluan buat nyiapin daftar pembandingnya.

## Attribute
| Komponen | Jenis | Peran dalam dokumentasi | Keterangan |
|---|----|-----|------|
|nama_kolom|Nilai|Menentukan data mana yang dicek dan ditampilkan|Harus konsisten tipe datanya dengan hasil subquery|
|operator|Tanda Pembanding|Menentukan relasi perbandingan =, <>, !=, >, >=, <, <=|Wajib ada di sebelah kiri `ANY`|
|ANY|Kata Kunci|Syarat lolos kalau minimal satu data aja cocok|Mirip kayak `SOME` di SQL|
|Subquery|Perintah SELECT di dalam kurung|Menyiapkan daftar nilai buat dibandingin|Biasanya cuma ngambil satu kolom|

## Example
Lima contoh penerapan berikut disusun ulang dari skenario Products dan OrderDetails pada materi W3Schools.
### Code snippet 1
```
SELECT ProductName
FROM Products
WHERE ProductID = ANY (
  SELECT ProductID FROM OrderDetails WHERE Quantity = 10
);
```
Subquery ngehasilin 42, tapi di tabel Products cuma ada ID 1–4 aja, jadi hasilnya kosong (bukan error)
### Code snippet 2
```
SELECT ProductName
FROM Products
WHERE ProductID = ANY (
  SELECT ProductID FROM OrderDetails WHERE Quantity >= 9
);
```
Subquery ngambil ID 11, 42, 14. Hasilnya tetap kosong  karena ID 1–4 tidak ada yang masuk daftar tadi
### Code snippet 3
```
SELECT ProductName, Price
FROM Products
WHERE Price > ANY (
  SELECT Price FROM Products WHERE ProductID IN (1, 2, 3)
);
```
Harga di ID 1–3 itu 18.00, 19.00, 10.00. Syarat > ANY artinya lebih besar dari yang terkecil (10.00), jadi Chais (18.00), Chang (19.00), dan Chef Anton's Cajun Seasoning (22.00) muncul.
### Code snippet 4
```
SELECT ProductName, Price
FROM Products
WHERE Price < ANY (
  SELECT Price FROM Products WHERE ProductID IN (1, 2, 3)
);
```
Lebih kecil dari minimal salah satu harga di ID 1–3, artinya di bawah 19.00, nilai terbesar di daftar itu, jadi Chais (18.00) dan Aniseed Syrup (10.00) ikut muncul.
### Code snippet 5
```
SELECT ProductName
FROM Products
WHERE ProductID <> ANY (
  SELECT ProductID FROM OrderDetails WHERE Quantity = 10
);
```
Subquery ngehasilin 42, dan semua produk di Products 1–4 tidak sama dengan 42, jadi semuanya muncul.

## Security and Privacy
- Jangan tempel input user langsung: Pakai prepared statement atau parameter biar kueri `ANY` tidak kena SQL injection.
- Batasi izin baca data: Kasih hak `SELECT` secukupnya aja ke tabel yang dipakai biar data sensitif tidak gampang diintip.
- Jaga bocoran dari hasil kueri: Di aplikasi publik, kita harus bedain pesan error/respon seperlunya biar orang luar tidak gampang nebak ID atau data internal.

## Technical Summary
- Cara ngeceknya mirip OR atau ANY dimana ngebandingin satu per satu ke isi kurung,  asal minimal satu cocok, syaratnya lolos.
- Kalau pakai `>` atau `<`, `> ANY` praktisnya ngecek apakah lebih besar dari nilai terkecil di daftar, sedangkan `< ANY` ngecek apakah lebih kecil dari nilai terbesar.
- Hati-hati NULL & daftar kosong. Jadi Kalau hasil di dalam kurung kosong, ANY tidak meloloskan barisnya kalau ada NULL, hasilnya bisa ketahan di WHERE.
- Pengaruh ke kecepatan. Kolom yang sering dipakai ngecek (`ProductID`, `Price`, `Quantity`) idealnya punya indeks biar database tidak muter terlalu berat.

## Specifications

- Sintaks: ekspresi operator ANY (subquery).
- Operator yang dipakai: =, <>, !=, >, >=, <, <=.
- Subquery mengembalikan satu kolom.
- SOME adalah padanan dari ANY.

## Compability
| Sistem/Database |Status | Catatan singkat |
|--- |--- |--- |
| MySQL/MariaDB | Tersedia | Bisa pakai `=`, `>`, `<`, `<>` bareng ANY di dalam kurung |
| PostgreSQL | Tersedia | Bisa pakai kueri di dalam kurung maupun array |
| SQL Server | Tersedia | ANY dan SOME fungsinya sama |
| Oracle | Tersedia | Perlu kueri di dalam kurung (bukan daftar angka langsung) |
| SQLite | Terbatas | Biasanya diganti IN, EXISTS, atau MIN/MAX |

## Reference
- ref 1: W3Schools. (n.d.). *SQL ANY and ALL operators*. W3Schools Online Web Tutorials. https://www.w3schools.com/sql/sql_any_all.asp
