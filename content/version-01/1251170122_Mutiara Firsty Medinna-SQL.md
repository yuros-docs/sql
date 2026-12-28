---
date: 2026-12-27 T09:00:00+07:00
title: "SQL Auto Increment, SQL Dates, SQL Views"
group: "SQL"
sorts: 1
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh Auto Increment, Dates, dan Views pada SQL"
---

## General
### SQL Auto Increment
- SQL Auto Increment adalah cara untuk membuat nomor otomatis setiap kali data baru ditambahkan. Pada SQL Server, atribut AUTO_INCREMENT ditulis dengan IDENTITY (awal, kenaikan). IDENTITY (1,1) berarti mulai dari 1 dan naik 1. 

### SQL Dates
- SQL Dates adalah cara menyimpan dan mengolah tanggal serta waktu. Format tanggalnya adalah YYYYMMDD.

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

### SQL Auto Increment
#### Code Snipet 1: Membuat tabel siswa
```
CREATE TABLE siswa (
    id INT IDENTITY (1,1) PRIMARY KEY,
    nama VARCHAR(50)
   
);
```
#### Code Snipet 2: Menambah satu data siswa
```
INSERT INTO siswa (nama) VALUES ('Budi');
SELECT * FROM siswa;
```
#### Code Snipet 3: Menambah beberapa data siswa. 
```
INSERT INTO siswa (nama) VALUES ('Sari'), ('Andi');
SELECT * FROM siswa;
```
#### Code Snipet 4: Menambah nomor berikutnya
```
INSERT INTO siswa (nama) VALUES ('Dina');
SELECT * FROM siswa;
```
#### Code Snipet 5: Mengubah nomor berikutnya
```
INSERT INTO siswa (nama) VALUES ('Rani');
SELECT SCOPE_IDENTITY (); AS id_terakhir
```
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

- ID yang berurutan mudah ditebak, jadi aplikasi tetap harus memeriksa hak akses.
- Tanggal lahir termasuk data pribadi. Gunakan parameter query untuk tanggal dari pengguna.
- View bisa menyembunyikan kolom sensitif, asalkan hak akses ke tabel asli juga dibatasi.

## Technical Summary
- Satu tabel hanya boleh punya satu kolom IDENTITY.
- IDENTITY tidak menjamin keunikan, disarankan untuk gunakan PRIMARY KEY atau UNIQUE.
- Di kolom DATETIME, perbandingan dengan tanggal saja hanya cocok dengan jam 00:00.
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
- W3Schools. (n.d.). SQL AUTO INCREMENT field. https://www.w3schools.com/SQL/sql_autoincrement.asp
- W3Schools. (n.d.). SQL working with dates. https://www.w3schools.com/sql/sql_dates.asp
- W3Schools. (n.d.). SQL CREATE VIEW keyword. https://w3schools.com/Sql/sql_ref_create_view.asp

