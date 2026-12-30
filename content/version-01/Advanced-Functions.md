---
date: 2026-12-24T09:00:00+07:00
title: "advanced functions"
group: "sql"
sorts: "37"
terms: "database"
owner: Aston Kelana Untara
description: "dokumentasi advanced functions"
---

## General

1. CAST
   Mengonversi suatu nilai atau ekspresi dari satu tipe data ke tipe data lain 
   sesuai standar ANSI SQL.

2. COALESCE
   Mengembalikan nilai non-NULL pertama dari daftar ekspresi yang diberikan.

3. CONVERT
   Mengonversi suatu nilai ke tipe data lain dengan opsi parameter format gaya 
   (style), sangat umum digunakan untuk memformat tanggal.

4. CURRENT_USER
   Mengembalikan nama pengguna database saat ini yang sedang menjalankan query.

5. IIF
   Mengembalikan salah satu dari dua nilai berdasarkan apakah suatu kondisi 
   bernilai TRUE atau FALSE (singkatan dari IF-ELSE inline).

6. ISNULL
   Mengembalikan nilai pengganti yang ditentukan jika ekspresi yang diuji 
   bernilai NULL.

7. ISNUMERIC
   Menguji apakah suatu ekspresi merupakan tipe numerik yang valid. 
   Mengembalikan 1 jika valid, dan 0 jika tidak.

8. NULLIF
   Mengembalikan NULL jika dua ekspresi yang dibandingkan bernilai sama; jika 
   tidak sama, mengembalikan ekspresi pertama.

9. SESSION_USER
   Mengembalikan nama pengguna dari konteks sesi database saat ini.

10. SESSIONPROPERTY
    Mengembalikan pengaturan opsi SET untuk suatu sesi (seperti ANSI_NULLS).

11. SYSTEM_USER
    Mengembalikan nama login sistem saat ini yang digunakan untuk terhubung ke 
    SQL Server.

12. USER_NAME
    Mengembalikan nama pengguna database berdasarkan ID pengguna yang diberikan
    (atau pengguna saat ini jika tidak ada ID yang ditentukan).

## Attribute

ATRIBUT: SQL SERVER ADVANCED FUNCTIONS (12 FUNGSI)
Format: Nama Fungsi | Kategori | Tipe Return | Deterministik
```
1.  CAST            | Konversi Tipe Data | Sesuai tipe target | Ya (umumnya)
2.  COALESCE        | Penanganan NULL    | Tipe presedensi tertinggi | Ya (jika argumen det.)
3.  CONVERT         | Konversi Tipe Data | Sesuai tipe target | Ya (kecuali style non-det.)
4.  CURRENT_USER    | Metadata Pengguna  | Sysname / Nvarchar | Tidak
5.  IIF             | Logika Kondisional | Tipe presedensi tertinggi | Ya (jika argumen det.)
6.  ISNULL          | Penanganan NULL    | Tipe ekspresi pertama | Ya (jika argumen det.)
7.  ISNUMERIC       | Validasi           | Integer (1 atau 0) | Ya
8.  NULLIF          | Penanganan NULL    | Tipe ekspresi pertama | Ya (jika argumen det.)
9.  SESSION_USER    | Metadata Pengguna  | Nvarchar           | Tidak
10. SESSIONPROPERTY | Metadata Sesi      | Sql_variant        | Tidak
11. SYSTEM_USER     | Metadata Pengguna  | Nvarchar           | Tidak
12. USER_NAME       | Metadata Pengguna  | Nvarchar           | Tidak
```
## Example
[CAST]
```
SELECT CAST(25.65 AS int); -- Hasil: 25
```

[COALESCE]
```
SELECT COALESCE(NULL, NULL, 'W3Schools.com', 'Example.com'); Hasil: W3Schools.com
```
[CONVERT]
```
SELECT CONVERT(varchar, '2026-12-28', 101);
```
[CURRENT_USER]
```
SELECT CURRENT_USER;
```
[IIF]
```
SELECT IIF(500 < 1000, 'YES', 'NO'); -- Hasil: YES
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

- Advanced Functions (12 fungsi):
  Terdiri dari fungsi konversi tipe data (CAST, CONVERT), penanganan nilai NULL 
  dan logika kondisional (COALESCE, ISNULL, NULLIF, IIF), validasi numerik 
  (ISNUMERIC), serta fungsi konteks metadata sesi/pengguna (CURRENT_USER, 
  SESSION_USER, SYSTEM_USER, USER_NAME, SESSIONPROPERTY).

## Spesifications
```
CRuntime  : SQL Server / T-SQL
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
