---
date: 2026-12-28T09:00:00+07:00
title: "MYSQL Numeric Functions"
group: "SQL Functions"
sorts: 1
terms: "query language"
owner: Laras Kinanthi Annanto
description: "Fungsi numerik MySQL dari ABS hingga TRUNCATE"
---

## General
Fungsi numerik MySQL digunakan untuk menghitung dan mengolah angka.
| No | Sintaks | Penjelasan |
| --- | --- | --- |
| 1 |	`ABS(number)` | mengembalikan nilai mutlak (positif) dari sebuah angka |
| 2 | `ACOS(number)` | mengembalikan kosinus busur dari sebuah angka. Jumlah yang ditentukan harus antara -1 hingga 1, jika tidak fungsi ini mengembalikan NULL. |
| 3 |	`ASIN(number)` | mengembalikan sinus busur dari sebuah angka. Jumlah yang ditentukan harus antara -1 hingga 1, jika tidak fungsi ini mengembalikan NULL. |
| 4 |	`ATAN(number)` atau `ATAN(a, b)` | mengembalikan singgungan busur dari satu atau dua angka. |
| 6 |  `AVG(expression)` | mengembalikkan nilai rata-rata dari sebuah ekspresi, **note:** Nilai NULL diabaikan. |
| 7 |  `CEIL(number)` | mengembalikan nilai integer (bilangan bulat) terkecil yang lebih besar dari atau sama dengan suatu bilangan, **note:** fungsi ini sama dengan fungsi CEILING(). |
| 8 |  `CEILING(number)` | Mengembalikan nilai bilangan bulat terkecil yang lebih besar dari atau sama dengan suatu bilangan. |
| 9 |  `COS(number)` | mengembalikan  nilai kosinus dari suatu bilangan. |
| 10 |  `COT(number)` | mengembalikan nilai kotangen dari suatu bilangan. |
| 11 |  `COUNT(expression)` | mengembalikan jumlah catatan yang dikembalikan oleh kueri terpilih **note:** Nilai NULL tidak dihitung. |
| 12 | `DEGREES(number)` | mengubah nilai dalam radian menjadi derajat, **note:** lihat juga funngsi RADIANT() dan PI(). |
| 13 |  `x DIV y` | pembagian bilangan bulat (x dibagi dengan y). Nilai bilangan bulat adalah kembali. |
| 14 | `EXP(number)` | mengembalikan nilai e dipangkatkan dengan bilangan yang ditentukan, lihat juga fungsi LOG(). Konstanta e (2,718281 ...), basis logaritma alami. |
| 15 |  `FLOOR(number)` | mengembalikan nilai bilangan bulat terbesar yang lebih kecil dari atay sama dengan suatu angka (dibulatkan ke bawah, **note:** lihat juga fungsi ROUND(), CEIL(), CEILING(), TRUNCATE(), dan DIV. |
| 16 |  `GREATEST(arg1, arg2, ...)` | mengembalikan nilai terbesar dari daftar argumen, **note:** lihat juga fungsi LEAST(). | 
| 17 |  `LEAST(arg1, arg2, ...)` | Mengembalikan nilai terkecil dari daftar argumen. | 
| 18 |  `LN(number)` | mengembalikan logaritma natural dari sebuah angka, **note:** lihat juga fungsi LOG() dan EXP(). |
| 19 |  `LOG(number)` atau `LOG(base, number)` | mengembalikan logaritma alami dari angka tertentu, atau logaritma dari angka ke basis yang ditentukan, **note:** lihat juga fungsi LN() dan EXP(). |
| 20 |  `LOG10(number)` | mengembalikan logaritma alami dari sebuah bilangan ke basis-10, **note:** lihat juga fungsi LOG(). |
| 21 |  `LOG2(number)` | mengembalikan logaritma alami dari sebuah bilangan ke basis-2, **note:** lihat juga fungsi LOG(). |
| 22 |  `MAX(expression)` | mengembalikan nilai maksimum dalam sekumpulan nilai, **note:** lihat juga fungsi MIN(). |
| 23 | `MIN(expression)` | mengembalikan nilai minimum dalam sekumpulan nilai. |
| 24 | `MOD(x, y)`, `x MOD y`, atau `x % y` |  mengembalikan sisa dari sebuah angka dibagi dengan angka lain jumlah. |
| 27 |  `POWER(x, y)` | mengembalikan nilai angka yang dinaikkan ke pangkat nomor lain **note:** fungsi ini sama dengan fungsi POW(). |
| 28 |  `RADIANS(number)` | mengubah nilai derajat menjadi radian, **note:** lihat juga fungsi DEGREES() dan PI(). |
| 29 |  `RAND(seed)` | mengembalikan angka acak antara 0 (termasuk) dan 1 (ekslusif). |
| 30 | `ROUND(number, decimals)` | membulatkan angka ke sejumlah angka desimal yang ditentukan. |
| 31 |  `SIGN(number)` | Tanda angka: 1 (positif, 0 (nol), atau -1 (negatif). |
| 32 |  `SIN(number)` | mengembalikan sinus dari sebuah angka. |    
| 34 |  `SQRT(number)` | mengembalikan akar kuadrat dari sebuah angka. |
| 36 |  `SUM(expression)` | Menghitung total dari sekumpulan nilai, **note:** nilai NULL diabaikan. |
| 38 | `TAN(number)` | mengembalikan tangen dari sebuah angka. |
| 39 | `TRUNCATE(number, decimals)` | Fungsi TRUNCATE() memotong angka hingga jumlah angka yang ditentukan. |

## Attribute
`number`
`expression`
`decimals`
`x, y`
## Example
###  code snipet 1
ABS
```sql
SELECT ABS(-10);
```
Angka -10 jadi positif
###  code snipet 2
CEIL
```sql
SELECT CEIL(4, 2);
```
Dibulatkan ke atas
###  code snipet 3
FLOOR
```sql
SELECT FLOOR(4, 8);
```
Dibulatkan ke bawah.
###  code snipet 4
MOD
```sql
SELECT MOD(10, 3);
```
10 dibagi 3 sisanya 1
###  code snipet 5
```sql
SELECT ROUND(4.567, 2);
```
Disisakan 2 angka di belakang koma.

## Security and Privacy
Contain of information about security and privacy

## Technical Summary
Contain of information about tecnical things

## Spesifications
Contain of information about technology spesification

## Compability
Fungsi-fungsi ini digunakan di basisdata MySQL.

## Reference
- ref 1 : W3Schools. (n.d.). *MySQL functions*. https://www.w3schools.com/sql/sql_ref_mysql.asp


