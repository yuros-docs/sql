---
date: 2026-12-27T09:00:00+07:00
title: "SQL Dates"
group: "SQL"
sorts: 63
terms: "query language"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh Dates pada SQL"
---

## General
### SQL Dates
- SQL Dates adalah cara menyimpan dan mengolah tanggal serta waktu. Format tanggalnya adalah YYYYMMDD.

## Attribute
- `IDENTITY(1,1):` Nomor otomatis
- `SCOPE_IDENTITY()`: ID terakhir pada scope yang sama
- `DBCC CHECKIDENT:` Mengatur ulang nomor identity
- `GETDATE()` Tanggal dan waktu sekarang
- `DATEADD() / DATEDIFF()`: Menambah dan menghitung selisih tanggal
- `FORMAT()`: Mengubah tampilan tanggal
- `CREATE OR ALTER VIEW`: Membuat atau mengubah view
- `DROP VIEW`: Menghapus view
- `GO`: Pemisah antar kelompok perintah

## Example


### SQL Dates
#### Code Snipet 1: Membuat tabel acara
```
CREATE TABLE acara (nama VARCHAR(50), tanggal DATE);
```
#### Code Snipet 2: Memasukkan tanggal
```
INSERT INTO acara VALUES ('Ujian','20261228'), ('Libur','20270101');
SELECT * FROM acara;
```
#### Code Snipet 3: Mencari berdasarkan tanggal
```
SELECT * FROM acara WHERE tanggal = '20261228';
```
#### Code Snipet 4: Mengambil tahun dan mengubah tampilan tanggal
```
SELECT nama, YEAR(tanggal) AS tahun,
       FORMAT(tanggal, 'dd-MM-yyyy') AS tampilan
FROM acara;
```
#### Code Snipet 5: Menambah hari dan menghitung selisih
```
SELECT nama,
       DATEADD(day, 7, tanggal) AS minggu_depan,
       DATEDIFF(day, '20261227', tanggal) AS selisih_hari
FROM acara;
```

## Security and Privacy

- ID yang berurutan mudah ditebak, jadi aplikasi tetap harus memeriksa hak akses.
- Tanggal lahir termasuk data pribadi. Gunakan parameter query untuk tanggal dari pengguna.
- View bisa menyembunyikan kolom sensitif, asalkan hak akses ke tabel asli juga dibatasi.

## Technical Summary
- Satu tabel hanya boleh punya satu kolom IDENTITY.
- IDENTITY tidak menjamin keunikan, disarankan untuk gunakan PRIMARY KEY atau UNIQUE.
- Di kolom DATETIME, perbandingan dengan tanggal saja hanya cocok dengan jam 00:00.
- View biasa tidak menyimpan salinan data.


## Spesifications
- Bahasa: SQL

## Compability
Kebutuhan | SQL Server | MySQL |
| --- | --- | --- |
| Nomor otomatis | IDENTITY(1,1) | AUTO_INCREMENT |
| Tambah hari | DATEADD | DATE_ADD |
| Format tanggal | FORMAT | DATE_FORMAT |
| Ubah view | CREATE OR ALTER VIEW | CREATE OR REPLACE VIEW |
		

## Reference
- W3Schools. (n.d.). SQL working with dates. https://www.w3schools.com/sql/sql_dates.asp

