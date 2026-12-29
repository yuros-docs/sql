---
Date: 2026-12-28
Title: "SQL In"
Group: "SQL"
Sorts: 23
Terms: "Programing"
Owner: Mohandes Faiz Ezzati
Description: "Dokumentasi penggunaan operator SQL IN dan NOT IN untuk memfilter data berdasarkan daftar nilai atau subquery."
---

## General
Operator `IN` dalam SQL digunakan untuk menentukan beberapa nilai sekaligus di dalam klausa `WHERE`. Operator ini berfungsi sebagai bentuk penulisan yang lebih singkat dan rapi untuk menggantikan penggunaan beberapa kondisi `OR` yang berulang pada kolom yang sama.

## Attribute
Beberapa komponen dan variasi utama dalam modul SQL IN meliputi:<br>
• IN (nilai1, nilai2, ...): Memilih baris data yang nilai kolomnya cocok dengan salah satu nilai di dalam daftar.<br>
• NOT IN (nilai1, nilai2, ...): Memilih baris data yang nilai kolomnya tidak cocok dengan seluruh nilai yang disebutkan di dalam daftar.<br>
• IN (SELECT ...): Menggunakan hasil kueri bersarang (*subquery*) sebagai daftar nilai pembanding secara dinamis.<br>

## Example

Conain of example of code

### Contoh 1

![SQL-In 1](https://github.com/fais-lib/remed-algo/blob/main/sql/images/sql-in1.png)

### Contoh 2
![SQL-In 2](https://github.com/fais-lib/remed-algo/blob/main/sql/images/sql-in2.png)

### Contoh 3
![SQL-In 3](https://github.com/fais-lib/remed-algo/blob/main/sql/images/sql-in3.png)

### Contoh 4
![SQL-In 4](https://github.com/fais-lib/remed-algo/blob/main/sql/images/sql-in4.png)

### Contoh 5
![SQL-In 5](https://github.com/fais-lib/remed-algo/blob/main/sql/images/sql-in5.png)

## Technical Summary
• Sifat Inklusif: Operator `IN` memeriksa kesetaraan nilai secara eksak (`=`) terhadap setiap elemen di dalam daftar.<br>
• Optimasi Eksekusi: Mesin basis data modern umumnya mengurutkan daftar konstanta di dalam `IN` dan memanfaatkan indeks kolom (*index seek*) untuk mempercepat pencarian.

## Spesifications
• ISO/IEC 9075 (SQL Standard) — Mendefinisikan predikat `IN` dan `NOT IN` sebagai bagian resmi dari spesifikasi bahasa kueri terstruktur.<br>
• ANSI SQL-92 — Menetapkan dukungan penuh penggunaan daftar konstanta maupun *subquery* di dalam predikat `IN`.

## Compability

| Sistem Basis Data (RDBMS) | Dukungan | Keterangan |
| :--- | :---: | :--- |
| MySQL / MariaDB | Didukung Penuh | Mendukung `IN`, `NOT IN`, dan *subquery* pada semua versi. |
| PostgreSQL | Didukung Penuh | Mendukung `IN` beserta optimasi pencarian larik dan *subquery*. |
| SQL Server | Didukung Penuh | Didukung penuh dalam T-SQL pada seluruh versi modern. |
| SQLite | Didukung Penuh | Mendukung `IN` dan `NOT IN` sesuai standar SQL. |
| Oracle Database | Didukung Penuh | Mendukung hingga 1.000 elemen dalam satu daftar `IN` statis. |

## Reference
• Refsnes Data. (2026). SQL IN Operator. W3Schools. w3schools.com<br>