---
date: 2026-12-28T20:38:00+07:00
title: "SQL Alias"
group: "SQL"
sorts: 26
terms: "programing"
owner: Alisa Andini Berliana Fitri
description: "Using aliases to give temporary names to columns and tables in SQL"
---

## General

SQL Alias adalah nama sementara untuk kolom atau tabel yang dibuat dengan kata kunci `AS`. Alias sering digunakan agar nama kolom lebih mudah dibaca, dan hanya berlaku selama query tersebut dijalankan.

Alias dapat dipakai pada kolom, pada tabel, dan pada gabungan beberapa kolom. Alias yang mengandung spasi harus diapit kurung siku atau tanda kutip ganda. Pada tabel, alias terasa manfaatnya saat melakukan join karena query menjadi lebih singkat dan mudah dibaca.

Alias berguna ketika:

- Ada lebih dari satu tabel yang terlibat dalam sebuah query
- Fungsi digunakan dalam query
- Nama kolom panjang atau sulit dibaca
- Dua kolom atau lebih digabungkan menjadi satu

**Syntax**

Alias untuk kolom:

```sql
SELECT nama_kolom AS nama_alias
FROM nama_tabel;
```

Alias untuk tabel:

```sql
SELECT nama_kolom(s)
FROM nama_tabel AS nama_alias;
```

## Attribute

### Parameter Values
- `column_name`: Nama kolom yang ingin Anda beri alias.
- `alias_name`: Nama yang ingin Anda tetapkan sebagai alias untuk kolom atau tabel.
- `table_name`: Nama tabel yang sedang Anda kueri.

## Example

### code snipet 1

**Alias untuk kolom.** Mengganti judul kolom pada hasil query.

```sql
SELECT IDPelanggan AS ID, NamaPelanggan AS Pelanggan
FROM Pelanggan;
```

### code snipet 2

**Alias yang mengandung spasi.** Alias diapit tanda kutip ganda.

```sql
SELECT NamaProduk AS "Produk Terbaik Saya"
FROM Produk;
```

### code snipet 3

**Menggabungkan beberapa kolom.** `CONCAT` menyatukan empat kolom menjadi satu kolom bernama `AlamatLengkap`.

```sql
SELECT NamaPelanggan,
CONCAT(Alamat, ', ', KodePos, ' ', Kota, ', ', Negara) AS AlamatLengkap
FROM Pelanggan;
```

### code snipet 4

**Alias untuk tabel.** Nama tabel disingkat menjadi `p`.

```sql
SELECT p.NamaPelanggan, p.Kota
FROM Pelanggan AS p
WHERE p.Negara = 'Meksiko';
```

### code snipet 5

**Alias pada fungsi.** Menghitung jumlah pelanggan di setiap negara.

```sql
SELECT Negara, COUNT(*) AS JumlahPelanggan
FROM Pelanggan
GROUP BY Negara
ORDER BY JumlahPelanggan DESC;
```

## Security and Privacy

---

## Technical Summary

---

## Spesifications

---

## Compability
### Kompatibilitas Dialek SQL
Alias SQL didukung di sebagian besar dialek SQL utama, termasuk namun tidak terbatas pada MySQL, PostgreSQL, SQLite, SQL Server, Oracle, IBM Db2, Teradata, dan lainnya[cite: 1]. Selalu rujuk dokumentasi spesifik dari sistem manajemen basis data (DBMS) SQL yang Anda gunakan untuk mengetahui sintaks unik atau batasan terkait alias[cite: 1].

## Reference
W3Schools. (2019). Alias ​​SQL . W3schools.Com. https://www.w3schools.com/sql/sql_alias.asp
Hightouch. (29 Desember 2023). Alias ​​SQL - sintaks, kasus penggunaan, dan contoh . Hightouch.Com. https://hightouch.com/sql-dictionary/sql-aliases
