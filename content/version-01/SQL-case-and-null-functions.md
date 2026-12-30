---
date: 2026-12-27T05:00:00+07:00
title: "SQL CASE and SQL Null Functions"
group: 3C
sorts: 37
terms: "database"
owner: Meta Prihatini Nurdin (1251170092)
description: Transliterasi dan 5 contoh penggunaan SQL CASE Expression dan SQL NULL Functions"
---

## General

### 1. Ekspresi SQL CASE 
Ekspresi 'CASE' digunakan untuk menentukan hasil yang berbeda berdasarkan kondisi yang ditentukan dalam pernyataan SQL.
Ekspresi 'CASE' memeriksa kondisi-kondisi secara berurutan dan berhenti pada kecocokan pertama seperti pernyataan *if-then-else*. Jadi, begitu satu kondisi bernilai *true*, pemrosesan berhenti dan hasilnya langsung dikembalikan. Jika tidak ada kondisi yang benar, nilai di dalam klausa *'ELSE'* yang akan dikembalikan. Jika tidak ada klausa *'ELSE'* dan tidak ada kondisi yang benar, hasilnya adalah *'NULL'*.

### 2. Fungsi SQL NULL
Operasi yang melibatkan nilai *'NULL'* terkadang dapat menghasilkan hasil yang tidak terduga. Nilai *'NULL'* merepresentasikan data yang tidak diketahui atau hilang dalam suatu field database. *'NULL'* bukanlah nilai itu sendiri, melainkan penanda (*placeholder*) yang menunjukan tidak adanya data.

SQL memiliki beberapa fungsi bawaan untuk menangani nilai *'NULL'* :
- 'COALESCE()' - Standar yang paling direkomendasikan (berfungsi di MySQL, SQL Server, dan Oracle).
- 'IFNULL()' - (MySQL)
- 'ISNULL()' - (SQL Server)
- 'NVL()' - (Oracle)
- 'IsNull()' dan 'IIf()' - (MS Access)

  ## Attribute
  Berikut sintaks dan komponen utama yang digunakan pada *'CASE'* dan *'NULL Functions'* :

  - **Sintaks 'CASE' :**
  - ```sql 
    CASE
         WHEN condition1 THEN result1
         WHEN condition2 THEN result2
         WHEN conditionN THEN resultN
         ELSE default_result
     END;
     ```
-  **Sintaks 'COALESCE()':** 'COALESCE(val1, val2, ..., val_n)' - mengembalikan nilai pertama yang tidak bernilai 'NULL' dari daftar nilai.
-  **Sintaks 'IFNULL()' (MySQL):** 'IFNULL(expr, alt)' - mengganti 'NULL' dengan nilai alternatif.
-  **Sintaks 'ISNULL()' (SQL Server):** 'ISNULL(expr, alt)' -  mengganti 'NULL' dengan nilai alternatif.
-  **Sintaks 'NVL()' (Oracle):** 'NVL(expr, alt)' - mengganti 'NULL' dengan nilai alternatif.
-  **Sintaks 'IsNull()' & 'IIf()' (MS Access):** 'IsNull(expr)' mengembalikan 'TRUE' jika bernilai 'NULL', dipasangkan dengan 'IIf(expr, truepart, falsepart)'.

**Demo Database ('Products'):**
| PId | ProductName | Price | InStock | InOrder |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Jarlsberg | 10.45 | 16 | 15 |
| 2 | Mascarpone | 32.56 | 23 | *null* |
| 3 | Gorgonzola | 15.67 | 9 | 20 |

## Example
### code snipet 1
Mengelompokkan kategori harga produk (`PriceCategory`) menggunakan ekspresi `CASE` dari tabel `Products`:

```sql
SELECT ProductName, Price,
CASE
    WHEN Price < 20 THEN 'Low Cost'
    WHEN Price BETWEEN 20 AND 50 THEN 'Medium Cost'
    ELSE 'High Cost'
END AS PriceCategory
FROM Products;
```

### code snipet 2
Menentukan level harga (PriceLevel) cengan CASE: bernilai 'Cheap' jika harga di bawah 20 dan 'Expensive' jika sebaliknya:

```sql
SELECT ProductName, Price,
CASE
    WHEN Price < 20 THEN 'Cheap'
    ELSE 'Expensive'
END AS PriceLevel
FROM Products;
```

### code snipet 3
Menghitung total nilai stok dengan mengganti nilai 'NULL' pada kolom In0rder menjadi 0 menggunakan COALESCE() (standar SQL):

```sql
SELECT ProductName, Price * (InStock + COALESCE(InOrder, 0)) AS TotalNilai
FROM Products;
```
### code snipet 4
Mengganti nilai NULL pada kolom In0rder menjadi 0 menggunakan IFNULL() (MySQL):

```sql
SELECT ProductName, Price * (InStock + IFNULL(InOrder, 0)) AS TotalNilai
FROM Products;
```

### code snipet 5
Mengganti nilai NULL pada kolom City dengan teks default 'Kota belum diisi' menggunakan ISNULL() (SQL Server):

```sql
SELECT CustomerName, ISNULL(City, 'Kota belum diisi') AS Kota
FROM Customers;
```

## Security and Privacy
- **Validasi Input & SQL Injection:** Nilai yang dimasukkan ke dalam kondisi `WHEN` pada `CASE` maupun parameter fungsi `NULL` sebaiknya menggunakan *parameterized query* (*prepared statements*) saat dihubungkan ke aplikasi untuk mencegah serangan SQL Injection.
- **Integritas & Privasi Data:** Penggunaan fungsi pengganti `NULL` (seperti `COALESCE` atau `IFNULL`) perlu hati-hati agar tidak secara tidak sengaja menyamarkan data sensitif yang hilang atau mengembalikan informasi default yang keliru bagi pengguna yang tidak berwenang.

## Technical Summary
- Ekspresi `CASE` bekerja dengan evaluasi berurutan dari atas ke bawah (*short-circuit evaluation*) dan langsung berhenti begitu menemukan kondisi pertama yang bernilai `TRUE`.
- Dalam operasi aritmatika SQL (seperti `Price * (InStock + InOrder)`), jika salah satu kolom bernilai `NULL`, maka seluruh hasil perhitungan akan menjadi `NULL`.
- `COALESCE()` menjadi standar utama lintas DBMS dibanding fungsi spesifik seperti `IFNULL()`, `ISNULL()`, atau `NVL()` karena portabilitasnya yang lebih luas.

## Spesifications
- Kategori: SQL Conditional Expression & SQL NULL Handling Functions.
- Dialek SQL: Standar ANSI SQL (untuk `CASE` dan `COALESCE()`), serta ekstensi spesifik DBMS (`IFNULL()` di MySQL, `ISNULL()` di SQL Server, `NVL()` di Oracle, `IsNull()`/`IIf()` di MS Access).
- Nilai kembalian: Tipe data menyesuaikan ekspresi atau nilai alternatif yang didefinisikan di dalam klausa `THEN`, `ELSE`, atau parameter `alt`.

## Compatibility

| Fitur | MySQL | PostgreSQL | SQL Server | Oracle | SQLite |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CASE` Expression | Ya | Ya | Ya | Ya | Ya |
| `COALESCE()` | Ya | Ya | Ya | Ya | Ya |
| `IFNULL()` / `ISNULL()` / `NVL()` | `IFNULL()` | `COALESCE()` | `ISNULL()` | `NVL()` | `IFNULL()` |
```[cite: 9]
```
## Reference
- W3Schools. (2026). *SQL Case Expression*. Diambil 27 Desember 2026, dari [https://www.w3schools.com/sql/sql_case.asp]
- W3Schools. (2026). *SQL NULL Functions*. Diambil 27 Desember 2026, dari  [https://www.w3schools.com/sql/sql_isnull.asp]
- TutorialsPoint. (2026). *SQL - NULL Functions*. Diambil 27 Desember 2026, dari [https://www.tutorialspoint.com/sql/sql-null-functions.htm]
- geeksforgeeks. (2026). *SQL Case Statement*. Diambil 27 Desember 2026, dari [https://www.geeksforgeeks.org/sql/sql-case-statement/]

  









     
         
