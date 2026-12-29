---
Date: 2026-12-28
Title: "SQL Between"
Group: "SQL"
Sorts: 24
Terms: "Programing"
Owner: Mohandes Faiz Ezzati
Description: "Dokumentasi penggunaan operator SQL BETWEEN dan NOT BETWEEN untuk menyaring data dalam rentang nilai tertentu."
---

## General
Operator `BETWEEN` dalam SQL digunakan untuk memilih nilai yang berada di dalam rentang (*range*) tertentu. Nilai yang dibandingkan dapat berupa angka, teks (berdasarkan urutan alfabet), maupun tipe data tanggal, dan operator ini bersifat inklusif sehingga nilai awal serta nilai akhir ikut disertakan dalam hasil.

## Attribute
Beberapa komponen dan variasi utama dalam modul SQL BETWEEN meliputi:<br>
• BETWEEN nilai_awal AND nilai_akhir: Menyaring baris dengan nilai kolom lebih besar atau sama dengan `nilai_awal` dan lebih kecil atau sama dengan `nilai_akhir`.<br>
• NOT BETWEEN nilai_awal AND nilai_akhir: Menyaring baris yang nilainya berada di luar rentang yang ditentukan.<br>
• Dukungan Tipe Data: Dapat diterapkan pada kolom numerik (`INT`, `DECIMAL`), string (`VARCHAR`, `CHAR`), serta waktu (`DATE`, `DATETIME`).<br>

## Example

Conain of example of code

### Contoh 1

![SQL-Between 1](https://github.com/fais-lib/remed-algo/blob/main/sql/images/sql-beetwen1.png)

### Contoh 2
![SQL-Between 2](https://github.com/fais-lib/remed-algo/blob/main/sql/images/sql-beetwen2.png)

### Contoh 3
![SQL-Between 3](https://github.com/fais-lib/remed-algo/blob/main/sql/images/sql-beetwen3.png)

### Contoh 4
![SQL-Between 4](https://github.com/fais-lib/remed-algo/blob/main/sql/images/sql-beetwen4.png)

### Contoh 5
![SQL-Between 5](https://github.com/fais-lib/remed-algo/blob/main/sql/images/sql-beetwen5.png)

## Technical Summary
• Kesetaraan Logika: Ekspresi `kolom BETWEEN A AND B` secara internal dievaluasi oleh sistem basis data sebagai `kolom >= A AND kolom <= B`.<br>
• Perilaku Tanggal dengan Jam (`DATETIME`): Jika kolom bertipe `DATETIME` dibandingkan dengan tanggal tanpa jam (misal `'2026-06-30'`), waktu dianggap `00:00:00` sehingga transaksi pada siang hari di tanggal akhir tidak ikut terpilih kecuali disertakan jam `'23:59:59'`.

## Spesifications
• ISO/IEC 9075 (SQL Standard) — Menetapkan aturan evaluasi predikat `BETWEEN` yang bersifat inklusif pada kedua batas nilai.<br>
• ANSI SQL-92 — Menstandarkan penggunaan `BETWEEN ... AND ...` serta negasinya `NOT BETWEEN ... AND ...`.

## Compability

| Sistem Basis Data (RDBMS) | Dukungan | Keterangan |
| :--- | :---: | :--- |
| MySQL / MariaDB | Didukung Penuh | Mendukung `BETWEEN` untuk angka, teks, dan tanggal. |
| PostgreSQL | Didukung Penuh | Mendukung `BETWEEN` serta varian `BETWEEN SYMMETRIC`. |
| SQL Server | Didukung Penuh | Didukung penuh dalam T-SQL pada semua versi. |
| SQLite | Didukung Penuh | Mendukung `BETWEEN` dan `NOT BETWEEN` standar. |
| Oracle Database | Didukung Penuh | Didukung penuh untuk tipe data numerik, karakter, dan `DATE`. |

## Reference
• Refsnes Data. (2026). SQL BETWEEN Operator. W3Schools. w3schools.com<br>