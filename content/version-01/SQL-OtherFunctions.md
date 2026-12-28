---
date: 2026-12-26T22:54:00+07:00
title: "Other Functions"
group: SQL
sorts: 75
terms: "programing"
owner: Aulia Destyanazta Khairunnisa
description: Penjelasan fungsi tanggal dan fungsi lainnya di Microsoft Access, dari CurrentUser sampai IsNumeric
---
# Other Functions
 
## General
 
Other Functions adalah fungsi bawaan Microsoft Access untuk mengambil informasi pengguna atau komputer, dan untuk mengecek isi data sebelum diolah.
 
## Attribute
 
| No | Fungsi | Pengertian |
|---|---|---|
| 1 | CurrentUser | Menampilkan nama orang yang sedang memakai database |
| 2 | Environ | Mengambil informasi dari pengaturan komputer, misalnya nama akun Windows |
| 3 | IsDate | Mengecek apakah suatu data bisa dijadikan tanggal |
| 4 | IsNull | Mengecek apakah suatu data kosong |
| 5 | IsNumeric | Mengecek apakah suatu data berupa angka |
 
## Example
 
### Code Snippet 1: Menampilkan nama pengguna database (CurrentUser)
 
```sql
SELECT CurrentUser();
```
 
Hasil: Admin (kalau database tidak diatur dengan akun khusus)
 
**Penjelasan**
 
Query ini digunakan untuk melihat nama orang yang sedang memakai database.
 
### Code Snippet 2: Mengambil informasi komputer (Environ)
 
```sql
SELECT Environ(1);
```
 
Hasil: teks berisi nama dan nilai variabel urutan pertama, isinya berbeda di tiap komputer
 
**Penjelasan**
 
Query ini digunakan untuk mengambil informasi dari pengaturan komputer. Angka `1` artinya mengambil yang urutan pertama. Kalau diblokir karena sandbox mode, jalankan `? Environ(1)` di Immediate Window (tekan Ctrl + G di editor VBA).
 
### Code Snippet 3: Mengecek tanggal (IsDate)
 
```sql
SELECT IsDate("August 25, 2017");
```
 
Hasil: -1 (benar)
 
**Penjelasan**
 
Query ini digunakan untuk mengecek apakah tulisan `August 25, 2017` bisa dianggap tanggal. Karena bisa, hasilnya `-1`, yang artinya benar.
 
### Code Snippet 4: Mengecek data kosong (IsNull)
 
```sql
SELECT IsNull(null);
```
 
Hasil: -1 (benar)
 
**Penjelasan**
 
Query ini digunakan untuk mengecek apakah datanya kosong. Karena yang dicek adalah `null` (tidak ada isinya), hasilnya `-1` atau benar.
 
### Code Snippet 5: Mengecek angka (IsNumeric)
 
```sql
SELECT IsNumeric("1030");
```
 
Hasil: -1 (benar)
 
**Penjelasan**
 
Query ini digunakan untuk mengecek apakah `1030` itu angka. Walaupun ditulis dalam tanda kutip, isinya tetap bisa dibaca sebagai angka, jadi hasilnya `-1` atau benar.
 
## Security and Privacy
 
- `Environ` diblokir di query saat sandbox mode aktif, karena termasuk fungsi yang dianggap tidak aman.
- `CurrentUser()` bukan nama akun Windows. Di file `.accdb` tidak ada keamanan tingkat pengguna, sehingga hasilnya biasanya `Admin` dan tidak cocok untuk mencatat siapa yang mengubah data.
- Informasi dari komputer, seperti nama akun, sebaiknya tidak ditampilkan kalau tidak diperlukan.

## Technical Summary
 
- `IsDate`, `IsNull`, dan `IsNumeric` menghasilkan benar (`-1`) atau salah (`0`).
- `IsNumeric` menghasilkan salah untuk data tanggal.
- `IsNull` hanya mengecek `Null`. Teks kosong (`""`) tidak dianggap `Null`.
 
## Specifications
 
| Item | Keterangan |
|---|---|
| Aplikasi | Microsoft Access |
| Versi | Access 2016, 2019, 2021, 2024, dan Microsoft 365 |
| Sistem operasi | Windows |
| Tempat dipakai | Query, form, report, dan VBA (`Environ` terbatas di query) |
 
## Compatibility
 
| MS Access | MySQL | SQL Server |
|---|---|---|
| `CurrentUser()` | `CURRENT_USER()` | `CURRENT_USER` |
| `Environ()` | Tidak ada padanan langsung | Tidak ada padanan langsung |
| `IsDate()` | Tidak ada padanan langsung | `ISDATE()` |
| `IsNull()` | `ISNULL()` atau `IS NULL` | `IS NULL` |
| `IsNumeric()` | Tidak ada padanan langsung | `ISNUMERIC()` |

## Reference
 
- Microsoft. (n.d.). *Environ function*. Microsoft Support. https://support.microsoft.com/en-us/access/environ-function
- Microsoft. (n.d.). *Functions and properties in Access blocked by sandbox mode*. Microsoft Support. https://support.microsoft.com/en-us/access/functions-and-properties-in-access-blocked-by-sandbox-mode
- Microsoft. (n.d.). *IsNumeric function*. Microsoft Support. https://support.microsoft.com/en-us/access/isnumeric-function
- Microsoft. (n.d.). *What happened to user-level security?*. Microsoft Support. https://support.microsoft.com/en-us/access/what-happened-to-user-level-security
- W3Schools. (n.d.). *MS Access functions*. https://www.w3schools.com/sql/sql_ref_msaccess.asp
