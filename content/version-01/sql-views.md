---
date: 2026-12-29T09:00:00+07:00
title: "SQL Views"
group: "SQL"
sorts: 65
terms: "query language"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh Views pada SQL"
---

## General

### SQL Views
- SQL Views adalah tabel virtual dari hasil query SELECT. Datanya tetap berada di tabel asli.

## Attribute
- `CREATE VIEW`: Membuat view baru
- `view_name`:	Nama view
- `AS SELECT`: Query yang menjadi isi view
- `FROM`: Tabel sumber
- `WHERE`: Menyaring baris (opsional)
- `SELECT * FROM view_name`: Membaca data dari view
- `CREATE OR REPLACE VIEW`: Membuat atau mengganti view (misalnya MySQL dan Oracle)
- `ALTER VIEW`: Mengubah view (misalnya SQL Server)
- `DROP VIEW`: Menghapus view
## Example

### SQL Views 
#### Code Snipet 1: View dengan filter WHERE
```
CREATE VIEW pelanggan_jakarta AS
SELECT nama, email
FROM pelanggan
WHERE kota = 'Jakarta';

SELECT * FROM pelanggan_jakarta;
```
#### Code Snipet 2: View dengan subquery: produk dengan harga di atas rata-rata
```
CREATE VIEW produk_di_atas_rata AS
SELECT nama, harga
FROM produk
WHERE harga > (SELECT AVG(harga) FROM produk);

SELECT * FROM produk_di_atas_rata;
```
#### Code Snipet 3: View yang menggabungkan tabel dengan JOIN dan meringkas data
```
CREATE VIEW total_belanja AS
SELECT p.id, p.nama, COUNT(o.id) AS jumlah_pesanan, SUM(o.total) AS total
FROM pelanggan p
JOIN pesanan o ON o.pelanggan_id = p.id
GROUP BY p.id, p.nama;

SELECT * FROM total_belanja;
```
#### Code Snipet 4: Mengubah view
```
CREATE OR REPLACE VIEW pelanggan_jakarta AS
SELECT nama, email, kota
FROM pelanggan
WHERE kota = 'Jakarta';
```
#### Code Snipet 5: Menghapus view
```
DROP VIEW produk_di_atas_rata;
```
## Security and Privacy
- View bisa menyembunyikan kolom sensitif, asalkan hak akses ke tabel asli juga dibatasi.

## Technical Summary
- View biasa tidak menyimpan salinan data.


## Spesifications
- Bahasa: SQL

## Compability
| Database| CREATE VIEW | Cara mengubah view | Materialized view |
| --- | --- | --- | --- |
| MySQL | Ya | CREATE OR REPLACE atau ALTER VIEW | Tidak
| PostgreSQL | Ya | CREATE OR REPLACE | Ya
| Oracle | Ya | CREATE OR REPLACE | Ya
| SQL Server | Ya | ALTER VIEW atau CREATE OR ALTER | Indexed View
| SQLite | Ya | DROP lalu CREATE | Tidak
		

## Reference
- W3Schools. (n.d.). SQL CREATE VIEW keyword. https://w3schools.com/Sql/sql_ref_create_view.asp

