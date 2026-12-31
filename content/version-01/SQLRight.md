---
date: 2026-12-31
title: "SQL FULL JOIN"
group: "SQL Joins"
sorts: 2
terms: "database"
owner: Alif Aswangga
description: "Dokumentasi dan 5 contoh penggunaan SQL FULL JOIN berdasarkan materi W3Schools."
---

## General

**Artinya:** `FULL JOIN` (atau `FULL OUTER JOIN`) adalah gabungan simetris dari `LEFT JOIN` dan `RIGHT JOIN` yang memperlakukan kedua tabel secara setara.

**Untuk apa:** Digunakan untuk proses rekonsiliasi data, audit selisih, atau perbandingan dua daftar agar tidak ada catatan yang terlewat dari sisi mana pun.

**Fungsinya:** Mengembalikan seluruh baris dari tabel kiri maupun tabel kanan; baris yang cocok digabungkan dalam satu record, sedangkan yang tidak punya pasangan di sisi lain akan bernilai `NULL`.

## Attribute

- **Kata kunci**: `FULL JOIN` / `FULL OUTER JOIN`
- **Kondisi join**: `ON` atau `USING`
- **Nilai tak cocok**: `NULL` pada sisi kiri maupun kanan yang tidak memiliki pasangan
- **Kegunaan utama**: Rekonsiliasi data dan audit selisih dua sumber tabel

## Example

### code snipet 1
Menampilkan seluruh pelanggan dan pesanan, termasuk yang tidak memiliki pasangan di salah satu tabel.

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
FULL OUTER JOIN Orders ON Customers.CustomerID = Orders.CustomerID
ORDER BY Customers.CustomerName;
```

### code snipet 2
Membandingkan stok gudang dan stok kasir (POS) menggunakan `COALESCE` agar kode SKU tetap terisi.

```sql
SELECT
    COALESCE(w.SkuCode, p.SkuCode) AS SkuCode,
    w.Qty AS WarehouseQty,
    p.Qty AS PosQty
FROM WarehouseStock AS w
FULL OUTER JOIN PosStock AS p ON w.SkuCode = p.SkuCode;
```

### code snipet 3
Mencari email yang hanya ada di salah satu tabel (*unmatched records*).

```sql
SELECT a.Email AS SystemEmail, b.Email AS NewsletterEmail
FROM Users AS a
FULL OUTER JOIN NewsletterSubscribers AS b ON a.Email = b.Email
WHERE a.Email IS NULL OR b.Email IS NULL;
```

### code snipet 4
Alternatif emulasi `FULL OUTER JOIN` untuk DBMS seperti MySQL versi lama menggunakan `UNION`.

```sql
SELECT c.CustomerID, c.CustomerName, o.OrderID
FROM Customers AS c
LEFT JOIN Orders AS o ON c.CustomerID = o.CustomerID
UNION
SELECT c.CustomerID, c.CustomerName, o.OrderID
FROM Customers AS c
RIGHT JOIN Orders AS o ON c.CustomerID = o.CustomerID;
```

### code snipet 5
Audit jadwal shift dan log kehadiran karyawan beserta status kecocokannya.

```sql
SELECT
    COALESCE(s.ShiftDate, a.WorkDate) AS Tanggal,
    s.EmployeeID AS ScheduledEmployee,
    a.EmployeeID AS AttendedEmployee,
    CASE
        WHEN s.EmployeeID IS NULL THEN 'Unscheduled Attendance'
        WHEN a.EmployeeID IS NULL THEN 'Absent / Missing Log'
        ELSE 'Matched'
    END AS StatusAudit
FROM Shifts AS s
FULL OUTER JOIN Attendance AS a
    ON s.EmployeeID = a.EmployeeID AND s.ShiftDate = a.WorkDate;
```

## Security and Privacy

- **Eksposur lintas dataset**: Pastikan kedua tabel berada dalam batas otorisasi yang sama agar tidak mengekspos data terlarang.
- **Ambiguitas `NULL`**: Berhati-hati memakai `COALESCE` pada kunci gabungan agar nilai `NULL` berbeda tidak disatukan.
- **Perlindungan PII**: Gunakan proyeksi kolom eksplisit saat menggabungkan data identitas.

## Technical Summary

`FULL OUTER JOIN` umumnya memakai *hash full outer join* atau *sort-merge join*. Karena mempertahankan seluruh baris kedua sisi, ukuran hasil bisa jauh lebih besar dibanding `INNER JOIN`.

## Spesifications

- **Bahasa**: SQL (Structured Query Language)
- **Tipe Operasi**: Symmetric Outer Join
- **Alternatif Portabel**: `LEFT JOIN UNION RIGHT JOIN`

## Compability

| Teknologi / DBMS | Dukungan `FULL JOIN` | Catatan |
| :--- | :--- | :--- |
| PostgreSQL | Didukung penuh | `FULL JOIN` / `FULL OUTER JOIN` |
| Microsoft SQL Server | Didukung penuh | `FULL JOIN` / `FULL OUTER JOIN` |
| Oracle Database | Didukung penuh | `FULL JOIN` |
| MySQL | Tidak langsung | Gunakan emulasi `LEFT JOIN` + `UNION` + `RIGHT JOIN` |
| SQLite | Didukung penuh | Tersedia sejak SQLite 3.39.0 |

## Reference

- W3Schools. (n.d.). *SQL FULL OUTER JOIN keyword*. W3Schools. https://www.w3schools.com/sql/sql_join_full.asp
- Silberschatz, A., Korth, H. F., & Sudarshan, S. (2020). *Database system concepts* (7th ed.). McGraw-Hill.
