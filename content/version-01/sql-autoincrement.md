---
date: 2026-12-27 T09:00:00+07:00
title: "SQL Auto Increment"
group: "SQL"
sorts: 62
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh Auto Increment pada SQL"
---

## General
### SQL Auto Increment
- SQL Auto Increment adalah cara untuk membuat nomor otomatis setiap kali data baru ditambahkan. Pada SQL Server, atribut AUTO_INCREMENT ditulis dengan IDENTITY (awal, kenaikan). IDENTITY (1,1) berarti mulai dari 1 dan naik 1. 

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


