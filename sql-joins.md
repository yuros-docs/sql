---
date: 2026-12-28T20:38:00+07:00
title: SQL Joins
group: SQL
sorts: 27
terms: programing
owner: Alisa Andini Berliana Fitri
description: Combining rows from two or more tables using SQL JOIN clauses
---

## General

Klausa `JOIN` digunakan untuk menggabungkan baris dari dua atau lebih tabel berdasarkan kolom yang saling terkait di antara tabel-tabel tersebut.

Jenis-jenis `JOIN` dalam SQL:

- `(INNER) JOIN`: mengembalikan hanya baris yang memiliki nilai cocok di kedua tabel
- `LEFT (OUTER) JOIN`: mengembalikan semua baris dari tabel kiri, dan hanya baris yang cocok dari tabel kanan
- `RIGHT (OUTER) JOIN`: mengembalikan semua baris dari tabel kanan, dan hanya baris yang cocok dari tabel kiri
- `FULL (OUTER) JOIN`: mengembalikan semua baris jika terdapat kecocokan di tabel kiri maupun kanan

### Hubungan antar tabel

Sebuah pesanan di tabel `Pesanan`:

| IDPesanan | IDPelanggan | TanggalPesanan |
| --- | --- | --- |
| 10308 | 2 | 1996-09-18 |

Seorang pelanggan di tabel `Pelanggan`:

| IDPelanggan | NamaPelanggan | NamaKontak | Negara |
| --- | --- | --- | --- |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Meksiko |

Kolom `IDPelanggan` di tabel `Pesanan` mangacu ke kolom `IDPelanggan` di tabel `Pelanggan`. Kolom inilah yang menghubungkan kedua tabel.

### Contoh hasil INNER JOIN

```sql
SELECT Pesanan.IDPesanan, Pelanggan.NamaPelanggan, Pesanan.TanggalPesanan
FROM Pesanan
INNER JOIN Pelanggan ON Pesanan.IDPelanggan = Pelanggan.IDPelanggan;
```

| IDPesanan | NamaPelanggan | TanggalPesanan |
| --- | --- | --- |
| 10308 | Ana Trujillo Emparedados y helados | 1996-09-18 |
| 10365 | Antonio Moreno Taquería | 1996-11-27 |
| 10383 | Around the Horn | 1996-11-15 |
| 10355 | Around the Horn | 1996-12-16 |
| 10278 | Berglunds snabbköp | 1996-12-16 |

## Attribute
---

## Example

### code snipet 1

**INNER JOIN.** Data yang cocok di kedua tabel.

```sql
SELECT Pesanan.IDPesanan, Pelanggan.NamaPelanggan
FROM Pesanan
INNER JOIN Pelanggan ON Pesanan.IDPelanggan = Pelanggan.IDPelanggan;
```

### code snipet 2

**LEFT JOIN.** Semua pesanan (tabel kiri).

```sql
SELECT Pesanan.IDPesanan, Pelanggan.NamaPelanggan
FROM Pesanan
LEFT JOIN Pelanggan ON Pesanan.IDPelanggan = Pelanggan.IDPelanggan;
```

### code snipet 3

**RIGHT JOIN.** Semua pelanggan (tabel kanan).

```sql
SELECT Pesanan.IDPesanan, Pelanggan.NamaPelanggan
FROM Pesanan
RIGHT JOIN Pelanggan ON Pesanan.IDPelanggan = Pelanggan.IDPelanggan;
```

### code snipet 4

**FULL JOIN.** Semua data dari kedua tabel.

```sql
SELECT Pesanan.IDPesanan, Pelanggan.NamaPelanggan
FROM Pesanan
FULL OUTER JOIN Pelanggan ON Pesanan.IDPelanggan = Pelanggan.IDPelanggan;
```

### code snipet 5

**JOIN dengan alias.** Sama seperti contoh 1, tetapi nama tabel disingkat.

```sql
SELECT o.IDPesanan, c.NamaPelanggan
FROM Pesanan AS o
INNER JOIN Pelanggan AS c ON o.IDPelanggan = c.IDPelanggan;
```

## Security and Privacy

---

## Technical Summary

`JOIN` menghubungkan tabel melalui kolom yang saling terkait, misalnya `IDPelanggan`. Jenis `JOIN` yang dipilih menentukan baris mana yang dikembalikan.

## Spesifications

---

## Compability
### Kompatibilitas Dialek SQL
SQL JOIN adalah fitur fundamental dalam SQL yang tersedia di hampir semua sistem manajemen basis data relasional (RDBMS), termasuk namun tidak terbatas pada MySQL, PostgreSQL, Oracle Database, SQL Server, SQLite, IBM Db2, dan MariaDB. Sintaks spesifik serta perilakunya dapat sedikit berbeda di tiap sistem basis data, namun konsep penggabungan tabel bersifat universal dalam SQL.

## Reference

W3Schools. (2025). SQL joins . W3schools.Com. https://www.w3schools.com/sql/sql_join.asp
Hightouch. (29 Desember 2023). SQL join - sintaks, kasus penggunaan, dan contoh . Hightouch.Com. https://hightouch.com/sql-dictionary/sql-join
