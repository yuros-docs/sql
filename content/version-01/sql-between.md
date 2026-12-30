---
date: 2026-12-24T09:00:00+07:00
title: "SQL Between"
group: "SQL"
sorts: 24
terms: "database"
owner: Mohandes Faiz Ezzati
description: "Dokumentasi penggunaan operator SQL BETWEEN dan NOT BETWEEN untuk menyaring data dalam rentang nilai tertentu."
---

## General
Operator `BETWEEN` dalam SQL digunakan untuk memilih nilai yang berada di dalam rentang (*range*) tertentu. Nilai yang dibandingkan dapat berupa angka, teks (berdasarkan urutan alfabet), maupun tipe data tanggal, dan operator ini bersifat inklusif sehingga nilai awal serta nilai akhir ikut disertakan dalam hasil.

## Attribute
Beberapa komponen dan variasi utama dalam modul SQL BETWEEN meliputi:<br>
• BETWEEN nilai_awal AND nilai_akhir: Menyaring baris dengan nilai kolom lebih besar atau sama dengan `nilai_awal` dan lebih kecil atau sama dengan `nilai_akhir`.<br>
• NOT BETWEEN nilai_awal AND nilai_akhir: Menyaring baris yang nilainya berada di luar rentang yang ditentukan.<br>
• Dukungan Tipe Data: Dapat diterapkan pada kolom numerik (`INT`, `DECIMAL`), string (`VARCHAR`, `CHAR`), serta waktu (`DATE`, `DATETIME`).<br>

## Example

###  code snipet 1
```sql
SELECT * FROM Produk
WHERE Harga BETWEEN 10000 AND 50000;
```

###  code snipet 2
```sql
SELECT * FROM Produk
WHERE Harga NOT BETWEEN 10000 AND 50000;
```

###  code snipet 3
```sql
SELECT * FROM Produk
WHERE Harga BETWEEN 10000 AND 50000
AND KategoriID NOT IN (1, 2);
```

###  code snipet 4
```sql
SELECT * FROM Produk
WHERE NamaProduk BETWEEN 'Buku Tulis' AND 'Pensil 2B'
ORDER BY NamaProduk;
```

###  code snipet 5
```sql
SELECT * FROM Pesanan
WHERE TanggalPesanan BETWEEN '2026-01-01' AND '2026-06-30';
```

## Security and Privacy
• Validasi Parameter Rentang: Input batas awal dan batas akhir dari pengguna harus divalidasi tipe datanya dan diproses melalui *parameterized query* untuk mencegah manipulasi kueri (*SQL Injection*) maupun kebocoran data di luar rentang yang diizinkan.<br>
• Konsistensi Zona Waktu (Timezone): Pada penyaringan data log atau transaksi menggunakan `DATETIME`, perbedaan zona waktu antara server aplikasi dan basis data dapat menyebabkan data sensitif pada batas hari ikut terbaca atau terlewat.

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
- Refsnes Data. (2026). SQL BETWEEN Operator. W3Schools. w3schools.com
