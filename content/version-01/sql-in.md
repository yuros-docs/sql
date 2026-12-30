---
date: 2026-12-28
title: "SQL In"
group: "SQL"
sorts: 23
terms: "Programing"
owner: Mohandes Faiz Ezzati
description: "Dokumentasi penggunaan operator SQL IN dan NOT IN untuk memfilter data berdasarkan daftar nilai atau subquery."
---

## General
Operator `IN` dalam SQL digunakan untuk menentukan beberapa nilai sekaligus di dalam klausa `WHERE` [0.1.20]. Operator ini berfungsi sebagai bentuk penulisan yang lebih singkat dan rapi untuk menggantikan penggunaan beberapa kondisi `OR` yang berulang pada kolom yang sama [0.1.20].

## Attribute
Beberapa komponen dan variasi utama dalam modul SQL IN meliputi:<br>
• IN (nilai1, nilai2, ...): Memilih baris data yang nilai kolomnya cocok dengan salah satu nilai di dalam daftar [0.1.20].<br>
• NOT IN (nilai1, nilai2, ...): Memilih baris data yang nilai kolomnya tidak cocok dengan seluruh nilai yang disebutkan di dalam daftar [0.1.20].<br>
• IN (SELECT ...): Menggunakan hasil kueri bersarang (*subquery*) sebagai daftar nilai pembanding secara dinamis [0.1.20].<br>

## Example

### code snippet 1
```sql
SELECT * FROM Pelanggan
WHERE Kota IN ('Jakarta', 'Bandung', 'Surabaya');
```

### code snippet 2
```sql
SELECT * FROM Pelanggan
WHERE Kota NOT IN ('Jakarta', 'Bandung', 'Surabaya');
```

### code snippet 3
```sql
SELECT * FROM Produk
WHERE KategoriID IN (1, 3, 5);
```

### code snippet 4
```sql
SELECT * FROM Pelanggan
WHERE PelangganID IN (SELECT PelangganID FROM Pesanan);
```

### code snippet 5
```sql
SELECT * FROM Pelanggan
WHERE PelangganID NOT IN (SELECT PelangganID FROM Pesanan);
```

## Security and Privacy
• Pencegahan SQL Injection: Saat daftar nilai di dalam klausa `IN (...)` berasal dari input pengguna, wajib menggunakan *Prepared Statements* atau parameter terikat (*parameterized queries*) agar penyerang tidak dapat menyisipkan perintah SQL berbahaya.<br>
• Penanganan Nilai NULL pada `NOT IN`: Jika hasil *subquery* di dalam `NOT IN` mengandung nilai `NULL`, seluruh hasil kueri dapat mengembalikan baris kosong sehingga berisiko menyebabkan kesalahan logika penyaringan akses data.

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
