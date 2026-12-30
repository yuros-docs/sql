---
date: 2026-12-28 22:11:00 +0700
title: SQL Keywords (G-W)
group: SQL
sorts: 32
terms: Programming
owner: Tazkiya Laila Ramadhani
description: Daftar kata kunci SQL dari GROUP BY - WHERE
---

## General
Keyword adalah kata yang punya arti khusus di SQL. Halaman ini merangkum keyword dari G sampai W, dipakai untuk menyaring, mengurutkan, menggabungkan, dan mengubah data.

## Attribute
- GROUP BY, HAVING: mengelompokkan data
- WHERE, IN, LIKE, IS NULL, IS NOT NULL, NOT, OR: menyaring data
- INNER, LEFT, RIGHT, OUTER JOIN: menggabungkan tabel
- SELECT, SELECT DISTINCT, SELECT INTO, UNION, UNION ALL: mengambil dan menggabungkan hasil
- INSERT INTO, INSERT INTO SELECT, VALUES, UPDATE, SET, TRUNCATE TABLE: mengubah data
- ORDER BY, LIMIT, TOP, SELECT TOP, ROWNUM: mengurutkan dan membatasi
- TABLE, VIEW, INDEX, PROCEDURE: objek database
- PRIMARY KEY, UNIQUE, NOT NULL: aturan kolom
 
## Example
### Code Snippet 1
```sql
SELECT Country, COUNT(*) FROM Customers
GROUP BY Country
HAVING COUNT(*) > 5;
```

### Code Snippet 2
```sql
SELECT c.CustomerName, o.OrderID
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID
ORDER BY c.CustomerName;
```

### Code Snippet 3
```sql
INSERT INTO Customers (CustomerName, City)
VALUES ('Kiya', 'Tanjungpinang');
```

### Code Snippet 4
```sql
UPDATE Customers
SET City = 'Jakarta'
WHERE CustomerID = 1;
```

### Code Snippet 5
```sql
SELECT City FROM Customers
UNION
SELECT City FROM Suppliers;
```

## Security and Privacy
UPDATE tanpa WHERE mengubah semua baris dan TRUNCATE TABLE menghapus seluruh isi tabel. Pakai prepared statement untuk mencegah SQL Injection.

## Technical Summary
Keyword SQL adalah dasar menyusun perintah. Sebagian berbeda penulisannya di tiap database.

## Specifications
Tidak ada spesifikasi khusus

## Compatibility
| Teknologi | Status |
|---|---|
| LIMIT | MySQL, MariaDB, PostgreSQL |
| TOP | SQL Server |
| ROWNUM | Oracle |
| FULL OUTER JOIN | Tidak ada di MySQL dan MariaDB |

## Reference
https://www.w3schools.com/sql/sql_ref_keywords.asp
