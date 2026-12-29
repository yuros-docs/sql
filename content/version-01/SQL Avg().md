---
date: 2026-12-24T09:00:00+07:00
title: SQL SUM()
group: SQL
sorts: 13
terms: query language
owner: Aliffia Fitri Syaqillah
description: Menjumlahkan nilai numerik dengan fungsi SUM() pada SQL
---

## General
Fungsi AVG() pada SQL: AVG() adalah fungsi SQL yang digunakan untuk menghitung nilai rata-rata dari angka dalam sebuah kolom.

Sintaks AVG():
```sql
SELECT AVG(column_name)
FROM table_name
WHERE condition;
```
- Menggunakan WHERE: WHERE digunakan untuk menentukan kondisi atau memilih data tertentu yang ingin dihitung rata-ratanya.
- Menggunakan AS (Alias): AS digunakan untuk memberikan nama pada kolom hasil rata-rata agar lebih mudah dipahami.
- AVG() dengan Subquery: Subquery adalah query yang ditulis di dalam query lain. Cara ini dapat digunakan untuk menampilkan data yang nilainya lebih tinggi daripada rata-rata keseluruhan.
- AVG() dengan GROUP BY: GROUP BY digunakan untuk mengelompokkan data yang memiliki kategori sama, kemudian AVG() menghitung rata-rata nilai dalam setiap kelompok.

## Attribute
| Informasi | Penjelasan |
| --- | --- |
| Nilai NULL | Fungsi AVG() akan mengabaikan nilai NULL dalam kolom yang dihitung. |

## Example
## code snipet 1: AVG()
Contoh: Gramedia memiliki daftar harga buku dan ingin mengetahui rata-rata harga seluruh buku. Gramedia tidak perlu menghitungnya secara manual karena bisa menggunakan AVG(). Berikut tabel Books:

| BookID | BookTitle | Author | Category | Year | Price |
| --- | --- | --- | --- | --- | --- |
| 1 | Laskar Pelangi | Andrea Hirata | Novel | 2005 | 85000 |
| 2 | Bumi Manusia | Pramoedya Ananta Toer | Sejarah | 1980 | 95000 |
| 3 | Laut Bercerita | Leila S. Chudori | Novel | 2017 | 90000 |
| 4 | Atomic Habits | James Clear | Pengembangan Diri | 2018 | 120000 |
| 5 | Filosofi Teras | Henry Manampiring | Filsafat | 2018 | 100000 |

Keterangan:

- BookID = ID buku.
- BookTitle = Judul buku.
- Author = Nama pengarang.
- Category = Kategori buku.
- Year = Tahun terbit buku.
- Price = Harga buku.

```sql
SELECT AVG(Price)
FROM Books;
```
Hasil:

| AVG(Price) |
| --- |
| 98000 |

Jadi, rata-rata harga buku adalah 98.000, yaitu total harga 490.000 dibagi 5 buku.

## code snipet 2: WHERE
Contoh: Gramedia ingin menghitung rata-rata harga buku dengan kategori Novel.
```sql
SELECT AVG(Price)
FROM Books
WHERE Category = 'Novel';
```
Hasil:

| AVG(Price) |
| --- |
| 87500 |

Hasilnya 87.500 karena hanya ada dua buku berkategori Novel.

## code snipet 3: AS (Alias)
```sql
SELECT AVG(Price) AS [Average Price]
FROM Books;
```
Hasil:

| Average Price |
| --- |
| 98000 |

Alias mengubah nama kolom hasil menjadi Average Price.

## code snipet 4: Subquery (Higher Than Average)
Contoh: Gramedia ingin mengetahui buku yang harganya lebih tinggi dari rata-rata.
```sql
SELECT *
FROM Books
WHERE Price > (SELECT AVG(Price) FROM Books);
```

Subquery menghitung rata-rata harga (98.000), lalu query utama menampilkan semua kolom dari buku yang harganya di atas nilai tersebut.

Hasil:

| BookID | BookTitle | Author | Category | Year | Price |
| --- | --- | --- | --- | --- | --- |
| 4 | Atomic Habits | James Clear | Pengembangan Diri | 2018 | 120000 |
| 5 | Filosofi Teras | Henry Manampiring | Filsafat | 2018 | 100000 |

## code snipet 5: GROUP BY
Contoh: Gramedia ingin mengetahui rata-rata harga buku berdasarkan kategori.
```sql
SELECT Category, AVG(Price) AS AveragePrice
FROM Books
GROUP BY Category;
```
Hasil:

| Category | AveragePrice |
| --- | --- |
| Filsafat | 100000 |
| Novel | 87500 |
| Pengembangan Diri | 120000 |
| Sejarah | 95000 |

## Security and Privacy
SQL AVG() hanya menghitung rata-rata dan tidak mengubah isi tabel. Namun, `SELECT *` menampilkan semua kolom, sehingga pada tabel yang berisi data sensitif sebaiknya hanya pilih kolom yang diperlukan dan batasi akses untuk pengguna yang berwenang.

## Technical Summary
SQL AVG() tidak memiliki ringkasan teknis khusus.

## Spesifications
Tipe data hasil AVG() mengikuti sistem database yang digunakan. Di SQL Server, AVG() pada kolom bertipe integer menghasilkan integer, sehingga angka di belakang koma dibuang.

## Compability
SQL AVG() dapat digunakan pada berbagai sistem database, seperti MySQL, MariaDB, PostgreSQL, SQL Server, dan SQLite. Penulisan alias dengan tanda `[ ]` dapat digunakan di SQL Server dan SQLite, sedangkan MySQL dan MariaDB umumnya menggunakan backtick, dan PostgreSQL menggunakan tanda kutip ganda.

## Reference
W3Schools. (n.d.). *SQL AVG() function*. https://www.w3schools.com/sql/sql_avg.asp
