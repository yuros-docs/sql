---
date: 2026-12-24T09:00:00+07:00
title: "date functions"
group: "sql"
sorts: "37"
terms: "database"
owner: Aston Kelana Untara
description: "dokumentasi date functions"
---

## General

1. CURRENT_TIMESTAMP
   Mengembalikan tanggal dan waktu saat ini dalam format 'YYYY-MM-DD hh:mm:ss.mmm'
   (setara dengan GETDATE()).

2. DATEADD
   Menambahkan interval waktu/tanggal tertentu (tahun, bulan, hari, dll.) ke 
   suatu nilai tanggal, lalu mengembalikan tanggal baru.

3. DATEDIFF
   Mengembalikan selisih waktu antara dua tanggal berdasarkan interval tertentu 
   (misalnya selisih hari, bulan, atau tahun).

4. DATEFROMPARTS
   Mengembalikan nilai tanggal (date) dari bagian-bagian integer tahun, bulan, 
   dan hari yang ditentukan.

5. DATENAME
   Mengembalikan bagian tertentu dari suatu tanggal dalam bentuk string karakter 
   (misalnya nama bulan seperti 'December' atau nama hari).

6. DATEPART
   Mengembalikan bagian tertentu dari suatu tanggal dalam bentuk bilangan bulat 
   (integer).

7. DAY
   Mengembalikan nilai hari dalam sebulan (1 hingga 31) dari suatu tanggal.

8. GETDATE
   Mengembalikan tanggal dan waktu sistem saat ini dari server database.

9. GETUTCDATE
   Mengembalikan tanggal dan waktu saat ini dalam standar waktu UTC (Coordinated 
   Universal Time).

10. ISDATE
    Memeriksa apakah suatu ekspresi merupakan nilai tanggal/waktu yang valid. 
    Mengembalikan 1 jika valid, dan 0 jika tidak valid.

11. MONTH
    Mengembalikan nilai bulan (1 hingga 12) dari suatu tanggal.

12. SYSDATETIME
    Mengembalikan tanggal dan waktu sistem saat ini dengan presisi fraksi detik 
    yang lebih tinggi (tipe data datetime2) dibandingkan GETDATE().

13. YEAR
    Mengembalikan nilai tahun (4 digit integer) dari suatu tanggal.

## Attribute

SQL SERVER DATE FUNCTIONS (13 FUNGSI)

Format: Nama Fungsi | Kategori | Tipe Return | Deterministik
```
1.  CURRENT_TIMESTAMP | Waktu Sistem      | Datetime | Tidak
2.  DATEADD           | Kalkulasi Tanggal | Sesuai input tanggal | Ya
3.  DATEDIFF          | Kalkulasi Tanggal | Integer  | Ya
4.  DATEFROMPARTS     | Konstruksi        | Date     | Ya
5.  DATENAME          | Ekstraksi String  | Nvarchar | Tidak (tergantung bahasa)
6.  DATEPART          | Ekstraksi Angka   | Integer  | Ya (kecuali weekday)
7.  DAY               | Ekstraksi Angka   | Integer  | Ya
8.  GETDATE           | Waktu Sistem      | Datetime | Tidak
9.  GETUTCDATE        | Waktu Sistem      | Datetime | Tidak
10. ISDATE            | Validasi          | Integer (1 atau 0) | Tidak (tergantung set)
11. MONTH             | Ekstraksi Angka   | Integer  | Ya
12. SYSDATETIME       | Waktu Sistem      | Datetime2| Tidak
13. YEAR              | Ekstraksi Angka   | Integer  | Ya
```
## Example

CURRENT_TIMESTAMP
```
SELECT CURRENT_TIMESTAMP;
```
DATEADD
```
SELECT DATEADD(year, 1, '2026-12-28') AS DateAdd;
```
DATEDIFF
```
SELECT DATEDIFF(day, '2026-01-01', '2026-12-28') AS DateDiff;
```
DATEFROMPARTS
```
SELECT DATEFROMPARTS(2026, 12, 28) AS DateFromParts;
```
DATENAME
```
SELECT DATENAME(month, '2026-12-28') AS DateName;
```
## Security and Privacy

1. Information Disclosure via User/System Functions:
   Fungsi seperti CURRENT_USER, SYSTEM_USER, SESSION_USER, dan USER_NAME() dapat 
   membocorkan informasi akun login atau struktur izin database jika dapat 
   dieksekusi melalui celah SQL Injection (penyerang sering menggunakannya pada 
   tahap reconnaissance/pengintaian).

2. SQL Injection & Error-Based Leakage:
   Penggunaan CAST dan CONVERT pada input pengguna tanpa validasi dapat memicu 
   error konversi tipe data yang sering dimanfaatkan penyerang pada teknik 
   Error-Based SQL Injection untuk mengekstrak data sensitif dari pesan error.

3. Validasi Input (ISDATE & ISNUMERIC):
   Fungsi ISNUMERIC() di SQL Server memiliki kelemahan terkenal karena 
   menganggap simbol mata uang ($, €), tanda tambah/kurang, atau koma sebagai 
   numerik yang valid, yang dapat menyebabkan error saat dikonversi. Untuk 
   keamanan dan keandalan yang lebih baik, gunakan TRY_CAST() atau TRY_CONVERT().

4. Sinkronisasi Waktu & Audit Log (GETUTCDATE vs GETDATE):
   Untuk pencatatan log keamanan dan audit privasi (misalnya waktu akses data 
   pribadi), selalu gunakan GETUTCDATE() agar catatan waktu konsisten lintas 
   zona waktu dan tidak dapat dimanipulasi oleh perbedaan pengaturan lokal server.

## Technical Summary

- Date Functions (13 fungsi):
  Terdiri dari fungsi pengambilan waktu sistem (GETDATE, GETUTCDATE, 
  SYSDATETIME, CURRENT_TIMESTAMP), ekstraksi komponen tanggal (YEAR, MONTH, DAY, 
  DATEPART, DATENAME), kalkulasi & konstruksi tanggal (DATEADD, DATEDIFF, 
  DATEFROMPARTS), serta validasi (ISDATE).

## Spesifications
```
Runtime  : SQL Server / T-SQL
Mesin    : SQL Server Database Engine (Query Processor & Scalar/Date/System Evaluators).
Bahasa   : Transact-SQL (T-SQL), juga SQL query standar untuk bagian referensi umum.
Standar  : ANSI/ISO SQL (bagian dasar); ekstensi proprietary T-SQL untuk fungsi spesifik SQL Server.
Ukuran   : Numerik (INT, BIGINT, DECIMAL/NUMERIC, FLOAT, MONEY); Date (DATE, TIME, DATETIME, DATETIME2, DATETIMEOFFSET); Advanced (SQL_VARIANT, INT, NVARCHAR, bit).
Stream   : Evaluasi berbasis set/rowset (bukan streaming I/O seperti Transform/Writable di Node.js); mendukung cursor/batch execution dan windowed/aggregate pipelines.
```
## Compability

| Aspek | Cakupan / Detail | Catatan Versi |
| --- | --- | --- |
| SQL Server (On-Premises & Cloud) | Sebagian besar fungsi didukung penuh sejak SQL Server 2008 hingga versi terbaru (SQL Server 2022/2025) serta Azure SQL Database | - |
| Pengecualian versi | `DATEFROMPARTS` dan `IIF` | Baru diperkenalkan mulai SQL Server 2012 |

| Kategori / Fungsi SQL Server | MySQL | PostgreSQL | Oracle | Catatan |
| --- | --- | --- | --- | --- |
| Standar ANSI SQL (`CAST`, `COALESCE`, `NULLIF`, `CURRENT_TIMESTAMP`, `CURRENT_USER`, `SESSION_USER`) | Portabel | Portabel | Portabel | Kompatibel lintas RDBMS |
| `GETDATE()` | `NOW()` | `NOW()` | `SYSDATE` | Memerlukan penyesuaian |
| `ISNULL(a, b)` | `IFNULL(a, b)` | `COALESCE(a, b)` | `NVL(a, b)` | Memerlukan penyesuaian |
| `IIF(cond, a, b)` | `IF(cond, a, b)` | `CASE WHEN` | `CASE WHEN` | Memerlukan penyesuaian |
| `DATEADD` / `DATEDIFF` | Berbeda | Berbeda | Perlu penyesuaian | Sintaks dan urutan parameter berbeda signifikan di MySQL & PostgreSQL |

## Reference

W3Schools. (n.d.). *SQL Server Functions*. https://www.w3schools.com/sql/sql_ref_sqlserver.asp
