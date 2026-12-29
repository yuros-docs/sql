---
date: 2026-12-27 T09:00:00+07:00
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


### SQL Views 
#### Code Snipet 1: Menyiapkan tabel dan membuat view
```
CREATE TABLE murid (id INT PRIMARY KEY, nama VARCHAR(50), nilai INT);
INSERT INTO murid VALUES (1,'Budi',60), (2,'Sari',90);
GO
CREATE VIEW daftar_nama AS SELECT nama FROM murid;
GO
```
#### Code Snipet 2: Menampilkan isi view
```
SELECT * FROM daftar_nama;
```
#### Code Snipet 3: View dengan syarat tertentu
```
CREATE VIEW nilai_lulus AS SELECT * FROM murid WHERE nilai >= 75;
GO
SELECT * FROM nilai_lulus;
```
#### Code Snipet 4: Mengubah view
```
CREATE OR REPLACE VIEW daftar_nama AS SELECT id, nama FROM murid;
GO
SELECT * FROM daftar_nama;
```
#### Code Snipet 5: Menghapus view
```
DROP VIEW nilai_lulus;
```
## Security and Privacy
- View bisa menyembunyikan kolom sensitif, asalkan hak akses ke tabel asli juga dibatasi.

## Technical Summary
- View biasa tidak menyimpan salinan data.


## Spesifications

## Compability
Kebutuhan | SQL Server | MySQL |
| --- | --- | --- |
| Nomor otomatis | IDENTITY(1,1) | AUTO_INCREMENT |
| Tambah hari | DATEADD | DATE_ADD |
| Format tanggal | FORMAT | DATE_FORMAT |
| Ubah view | CREATE OR ALTER VIEW | CREATE OR REPLACE VIEW |
		

## Reference
- W3Schools. (n.d.). SQL CREATE VIEW keyword. https://w3schools.com/Sql/sql_ref_create_view.asp

