---
date: 2026-12-31
title: "SQL SELF JOIN"
group: "SQL Joins"
sorts: 3
terms: "database"
owner: Alif Aswangga
description: "Dokumentasi dan 5 contoh penggunaan SQL SELF JOIN berdasarkan materi W3Schools."
---

## General

**Artinya:** `SELF JOIN` adalah teknik penggabungan sebuah tabel dengan dirinya sendiri menggunakan *alias* berbeda (bukan kata kunci SQL tersendiri), biasanya dipadukan dengan `INNER JOIN` atau `LEFT JOIN`.

**Untuk apa:** Digunakan untuk memodelkan atau membaca relasi antarbaris di dalam tabel yang sama, seperti struktur organisasi (atasan–bawahan), kategori bertingkat, atau pencarian pasangan data yang mirip.

**Fungsinya:** Memperlakukan satu tabel seolah-olah menjadi dua sumber data terpisah agar mesin SQL dapat membandingkan atau menghubungkan kolom antarbaris secara langsung.

## Attribute

- **Kata kunci**: `JOIN` / `LEFT JOIN` dengan alias berbeda (misalnya `A` dan `B`)
- **Syarat wajib**: Alias tabel untuk menghindari ambiguitas nama kolom
- **Kasus umum**: Struktur atasan-bawahan, hierarki, perbandingan periode, pasangan pelanggan

## Example

### code snipet 1

```sql
SELECT A.CustomerName AS CustomerName1, B.CustomerName AS CustomerName2, A.City
FROM Customers AS A
INNER JOIN Customers AS B
    ON A.CustomerID <> B.CustomerID AND A.City = B.City
ORDER BY A.City;
```

### code snipet 2

```sql
SELECT
    e.EmployeeID,
    e.FullName AS EmployeeName,
    m.FullName AS ManagerName
FROM Employees AS e
LEFT JOIN Employees AS m ON e.ManagerID = m.EmployeeID;
```

### code snipet 3

```sql
SELECT
    e.FullName AS Karyawan,
    m1.FullName AS Supervisor,
    m2.FullName AS KepalaDivisi
FROM Employees AS e
LEFT JOIN Employees AS m1 ON e.ManagerID = m1.EmployeeID
LEFT JOIN Employees AS m2 ON m1.ManagerID = m2.EmployeeID;
```

### code snipet 4

```sql
SELECT
    curr.SaleDate,
    curr.TotalAmount AS TodaySales,
    prev.TotalAmount AS YesterdaySales,
    (curr.TotalAmount - prev.TotalAmount) AS DeltaSales
FROM DailySales AS curr
LEFT JOIN DailySales AS prev
    ON prev.SaleDate = DATE_SUB(curr.SaleDate, INTERVAL 1 DAY);
```

### code snipet 5

```sql
SELECT DISTINCT
    a.UserID AS FirstUserID,
    b.UserID AS SecondUserID,
    a.PhoneNumber
FROM Users AS a
INNER JOIN Users AS b
    ON a.PhoneNumber = b.PhoneNumber AND a.UserID < b.UserID;
```

## Security and Privacy

- **Eksposur struktur internal**: Batasi akses kueri hierarki pegawai agar bagan pelaporan sensitif tidak terbuka ke publik.
- **Risiko beban server (*Cartesian blowup*)**: Kondisi `ON` yang kurang ketat dapat menghasilkan kombinasi pasangan berlebih.
- **Validasi input**: Tetap gunakan parameterisasi pada filter tambahan.

## Technical Summary

Mesin SQL memperlakukan dua alias sebagai dua *scan* terpisah atas tabel yang sama. Untuk hierarki bertingkat dalam, *Recursive CTE* (`WITH RECURSIVE`) lebih efisien dibanding `SELF JOIN` berulang.

## Spesifications

- **Bahasa**: SQL (Structured Query Language)
- **Tipe Operasi**: Regular / Outer Join pada tabel tunggal ber-alias
- **Alternatif untuk Hierarki Dalam**: Recursive Common Table Expressions (`WITH RECURSIVE`)

## Compability

| Teknologi / DBMS | Dukungan `SELF JOIN` | Catatan |
| :--- | :--- | :--- |
| PostgreSQL | Didukung penuh | Mendukung alias & `WITH RECURSIVE` |
| MySQL | Didukung penuh | Mendukung alias & CTE rekursif (8.0+) |
| Microsoft SQL Server | Didukung penuh | Mendukung alias & recursive CTE |
| Oracle Database | Didukung penuh | Mendukung alias, recursive CTE, dan `CONNECT BY` |
| SQLite | Didukung penuh | Mendukung alias & recursive CTE |

## Reference

- W3Schools. (n.d.). *SQL self join*. W3Schools. https://www.w3schools.com/sql/sql_join_self.asp
- Celko, J. (2014). *Joe Celko's trees and hierarchies in SQL for smarties* (2nd ed.). Morgan Kaufmann.
