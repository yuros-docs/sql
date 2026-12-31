---
date: 2026-12-24T09:00:00+07:00
title: "SQL RIGHT JOIN"
group: "SQL Joins"
sorts: 1
terms: "database"
owner: Alif Aswangga Sasikirana Firas
description: "Dokumentasi dan 5 contoh penggunaan SQL RIGHT JOIN berdasarkan materi W3Schools."
---

## General
**Artinya:** `RIGHT JOIN` (atau `RIGHT OUTER JOIN`) adalah jenis penggabungan tabel di SQL yang memprioritaskan tabel di sisi kanan (`table2`) sebagai acuan utama.

**Untuk apa:** Digunakan saat kamu ingin memastikan seluruh data master atau entitas utama di tabel kanan tetap muncul di laporan, meskipun belum memiliki data turunan atau transaksi di tabel kiri.

**Fungsinya:** Mengembalikan seluruh baris dari tabel kanan beserta baris yang cocok (berdasarkan kondisi `ON`) dari tabel kiri; jika tidak ada pasangan yang cocok, kolom dari tabel kiri akan diisi `NULL`.

## Attribute
- **Kata kunci**: `RIGHT JOIN` / `RIGHT OUTER JOIN`
- **Kondisi join**: `ON` atau `USING`
- **Nilai tak cocok**: `NULL` pada sisi tabel kiri
- **Standar acuan**: ANSI SQL-92

## Example

### code snipet 1
```sql
SELECT Orders.OrderID, Employees.LastName, Employees.FirstName
FROM Orders
RIGHT JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
ORDER BY Employees.LastName;
```

### code snipet 2
```sql
SELECT c.CustomerName, s.ShipmentID, s.Status
FROM Shipments AS s
RIGHT JOIN Customers AS c ON s.CustomerID = c.CustomerID;
```

### code snipet 3
```sql
SELECT p.ProductID, p.ProductName, od.OrderID, o.OrderDate
FROM OrderDetails AS od
LEFT JOIN Orders AS o ON od.OrderID = o.OrderID
RIGHT JOIN Products AS p ON od.ProductID = p.ProductID;
```

### code snipet 4
```sql
SELECT d.DepartmentID, d.DepartmentName, e.EmployeeID
FROM Employees AS e
RIGHT JOIN Departments AS d ON e.DepartmentID = d.DepartmentID
WHERE e.EmployeeID IS NULL;
```

### code snipet 5
```sql
SELECT b.BranchName, COUNT(t.TransactionID) AS TotalTransactions
FROM Transactions AS t
RIGHT JOIN Branches AS b ON t.BranchID = b.BranchID
GROUP BY b.BranchID, b.BranchName
ORDER BY TotalTransactions DESC;
```

Security and Privacy

- **Kebocoran metadata / NULL:** Baris tidak berpasangan di sisi kanan dapat mengungkap keberadaan akun atau entitas baru yang belum semestinya tampil.

- **SQL Injection:** Gunakan parameterized query atau prepared statement untuk filter dinamis.

- **Prinsip least privilege:** Batasi kolom SELECT (hindari SELECT *)

Spesifications

- **Bahasa:** SQL (Structured Query Language)

- **Tipe Operasi:** Right-preserving Outer Join

- **Kompleksitas Waktu Tipikal:** O(n + m) dengan hash join / merge join berindeks; O(n * m) pada nested loop tanpa indeks

## Compability

| Teknologi / DBMS | Dukungan `RIGHT JOIN` | Catatan |
| :--- | :--- | :--- |
| PostgreSQL | Didukung penuh | Mendukung `RIGHT JOIN` dan `RIGHT OUTER JOIN` |
| MySQL | Didukung penuh | Mendukung sejak versi lama |
| Microsoft SQL Server | Didukung penuh | Sintaks standar ANSI |
| Oracle Database | Didukung penuh | Sintaks standar ANSI |
| SQLite | Didukung penuh | Tersedia sejak SQLite 3.39.0 |

## Reference

- W3Schools. (n.d.). *SQL RIGHT JOIN keyword*. W3Schools. https://www.w3schools.com/sql/sql_join_right.asp
- Elmasri, R., & Navathe, S. B. (2016). *Fundamentals of database systems* (7th ed.). Pearson.
