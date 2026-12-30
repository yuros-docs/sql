---
date: 2026-12-24T09:00:00+07:00
title: "numeric functions"
group: "sql"
sorts: "37"
terms: "database"
owner: Aston Kelana Untara
description: "dokumentasi numeric functions sql"
---

## General
1. ABS
   Penjelasan: Mengembalikan nilai absolut (positif) dari suatu angka.

2. ACOS
   Penjelasan: Mengembalikan arc cosine (invers kosinus dalam radian) dari suatu angka.

3. ASIN
   Penjelasan: Mengembalikan arc sine (invers sinus dalam radian) dari suatu angka.

4. ATAN
   Penjelasan: Mengembalikan arc tangent (invers tangen dalam radian) dari suatu angka.

5. ATN2
   Penjelasan: Mengembalikan arc tangent dari dua angka (x dan y) dalam radian.

6. AVG
   Penjelasan: Mengembalikan nilai rata-rata dari suatu ekspresi/kolom (mengabaikan nilai NULL).

7. CEILING
   Penjelasan: Mengembalikan nilai bilangan bulat terkecil yang lebih besar atau sama dengan angka yang diberikan (pembulatan ke atas).

8. COUNT
   Penjelasan: Mengembalikan jumlah baris/rekaman yang dihasilkan oleh query.

9. COS
   Penjelasan: Mengembalikan kosinus (cosine) dari suatu angka (dalam radian).

10. COT
    Penjelasan: Mengembalikan kotangen (cotangent) dari suatu angka (dalam radian).

11. DEGREES
    Penjelasan: Mengonversi nilai sudut dari radian ke derajat.

12. EXP
    Penjelasan: Mengembalikan nilai e (bilangan Euler, ~2.71828) yang dipangkatkan dengan angka yang diberikan.

13. FLOOR
    Penjelasan: Mengembalikan nilai bilangan bulat terbesar yang lebih kecil atau sama dengan angka yang diberikan (pembulatan ke bawah).

14. LOG
    Penjelasan: Mengembalikan logaritma natural (basis e) atau logaritma dengan basis tertentu dari suatu angka.

15. LOG10
    Penjelasan: Mengembalikan logaritma basis 10 dari suatu angka.

16. MAX
    Penjelasan: Mengembalikan nilai maksimum (terbesar) dari sekumpulan nilai/kolom.

17. MIN
    Penjelasan: Mengembalikan nilai minimum (terkecil) dari sekumpulan nilai/kolom.

18. PI
    Penjelasan: Mengembalikan nilai konstanta matematika PI (sekitar 3.14159265358979).

19. POWER
    Penjelasan: Mengembalikan nilai suatu angka yang dipangkatkan dengan angka lain (x^y).

20. RADIANS
    Penjelasan: Mengonversi nilai sudut dari derajat ke radian.

21. RAND
    Penjelasan: Mengembalikan angka acak (float) antara 0 (inklusif) dan 1 (eksklusif).

22. ROUND
    Penjelasan: Membulatkan angka ke sejumlah tempat desimal tertentu.

23. SIGN
    Penjelasan: Mengembalikan tanda dari suatu angka: 1 jika positif, 0 jika nol, dan -1 jika negatif.

24. SIN
    Penjelasan: Mengembalikan sinus (sine) dari suatu angka (dalam radian).

25. SQRT
    Penjelasan: Mengembalikan akar kuadrat dari suatu angka.

26. SQUARE
    Penjelasan: Mengembalikan kuadrat (pangkat dua) dari suatu angka.

27. SUM
    Penjelasan: Menghitung total penjumlahan dari sekumpulan nilai/kolom numerik.

28. TAN
    Penjelasan: Mengembalikan tangen (tangent) dari suatu angka (dalam radian).

## Attribute

SQL SERVER NUMERIC FUNCTIONS (28 FUNGSI)
Format: Nama Fungsi | Kategori | Tipe Return | Deterministik
```
1.  ABS      | Utilitas Dasar        | Numeric (sama dgn input) | Ya
2.  ACOS     | Trigonometri          | Float                    | Ya
3.  ASIN     | Trigonometri          | Float                    | Ya
4.  ATAN     | Trigonometri          | Float                    | Ya
5.  ATN2     | Trigonometri          | Float                    | Ya
6.  AVG      | Agregat               | Numeric / Float          | Ya
7.  CEILING  | Pembulatan            | Numeric (sama dgn input) | Ya
8.  COUNT    | Agregat               | Integer                  | Ya
9.  COS      | Trigonometri          | Float                    | Ya
10. COT      | Trigonometri          | Float                    | Ya
11. DEGREES  | Konversi Sudut        | Numeric / Float          | Ya
12. EXP      | Eksponensial          | Float                    | Ya
13. FLOOR    | Pembulatan            | Numeric (sama dgn input) | Ya
14. LOG      | Logaritma             | Float                    | Ya
15. LOG10    | Logaritma             | Float                    | Ya
16. MAX      | Agregat               | Sesuai tipe kolom        | Ya
17. MIN      | Agregat               | Sesuai tipe kolom        | Ya
18. PI       | Konstanta / Geometri  | Float                    | Ya
19. POWER    | Eksponensial          | Float / Numeric          | Ya
20. RADIANS  | Konversi Sudut        | Numeric / Float          | Ya
21. RAND     | Utilitas / Acak       | Float                    | Tidak
22. ROUND    | Pembulatan            | Numeric (sama dgn input) | Ya
23. SIGN     | Utilitas Dasar        | Integer / Numeric (-1,0,1)| Ya
24. SIN      | Trigonometri          | Float                    | Ya
25. SQRT     | Eksponensial / Akar   | Float                    | Ya
26. SQUARE   | Eksponensial          | Float                    | Ya
27. SUM      | Agregat               | Numeric / Float          | Ya
28. TAN      | Trigonometri          | Float                    | Ya
```
## Example

ABS
```
SELECT ABS(-243.5);
```
ACOS
```
SELECT ACOS(0.25);
```
ASIN
```
SELECT ASIN(0.25);
```
ATAN
```
SELECT ATAN(2.5);
```
ATN2
```
SELECT ATN2(0.50, 1); 
```
## Security and Privacy

Secara umum, fungsi numerik bawaan SQL Server bersifat deterministik (kecuali RAND) 
dan berjalan secara terisolasi di dalam mesin database (engine), sehingga tidak 
secara langsung memiliki celah keamanan eksekusi kode sistem. Namun, beberapa 
aspek keamanan dan privasi tetap perlu diperhatikan:

- SQL Injection: Jika parameter pada fungsi numerik (misalnya pada ROUND, POWER, 
  atau filter agregat) berasal langsung dari input pengguna tanpa sanitasi atau 
  parameterized queries, penyerang dapat menyuntikkan perintah SQL berbahaya.
- Error Handling & Information Disclosure: Memberikan input di luar domain 
  matematika (misalnya nilai negatif pada SQRT atau LOG, atau di luar rentang 
  -1 hingga 1 pada ACOS/ASIN) akan memicu error aritmatika. Jika pesan error 
  ditampilkan mentah ke pengguna akhir, hal ini dapat membocorkan struktur 
  database atau versi SQL Server.
- Kriptografi & Keacakan (RAND): Fungsi RAND() BUKANlah generator angka acak yang 
  aman secara kriptografis (non-cryptographically secure). Jangan gunakan RAND() 
  untuk membuat token autentikasi, password, OTP, atau kunci enkripsi. Gunakan 
  CRYPT_GEN_RANDOM() untuk kebutuhan keamanan.
- Privasi Data (Inference Attack pada Agregat): Fungsi agregat seperti COUNT, SUM, 
  AVG, MIN, dan MAX dapat disalahgunakan untuk menebak informasi sensitif 
  individu jika query tidak dibatasi (misalnya menghitung rata-rata gaji pada 
  departemen yang hanya berisi 1 orang). Terapkan Row-Level Security (RLS) dan 
  izin akses berbasis peran (RBAC).


## Technical Summary

28 fungsi numerik pada SQL Server ini dapat dikelompokkan ke dalam 4 kategori 
fungsional utama:

1. Fungsi Agregat (5 fungsi):
   AVG, COUNT, MAX, MIN, SUM.
   Digunakan untuk merangkum sekumpulan baris data menjadi satu nilai tunggal. 
   Sangat sering dipadukan dengan klausa GROUP BY dan HAVING.

2. Fungsi Pembulatan & Utilitas Dasar (7 fungsi):
   ABS, CEILING, FLOOR, RAND, ROUND, SIGN, SQUARE.
   Berfungsi untuk memanipulasi besaran nilai, pembulatan angka desimal/bulat, 
   serta menghasilkan angka acak semu (pseudo-random).

3. Fungsi Eksponensial & Logaritma (5 fungsi):
   EXP, LOG, LOG10, POWER, SQRT.
   Digunakan untuk perhitungan pertumbuhan, skala logaritmik, perpangkatan, dan 
   akar kuadrat.

4. Fungsi Trigonometri & Konversi Sudut (11 fungsi):
   ACOS, ASIN, ATAN, ATN2, COS, COT, DEGREES, PI, RADIANS, SIN, TAN.
   Digunakan untuk perhitungan geometri, fisika, pemetaan spasial, dan grafik.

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
