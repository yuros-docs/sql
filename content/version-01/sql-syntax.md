---
date: 2026-12-24T09:00:00+07:00
title: "SQL SYNTAX"
group: "Database Programming"
sorts: 3
terms: "database"
owner: "Ideta Aicida Nurhaliza"
description: "Dokumentasi aturan sintaks SQL, kepekaan huruf besar/kecil, penggunaan titik koma, daftar perintah utama, serta contoh pernyataan."
---

## General
Sebagian besar operasi pada basis data dilakukan melalui pernyataan SQL yang tersusun dari kata kunci yang mudah dibaca. Kata kunci SQL tidak sensitif huruf besar/kecil (misalnya `select` dan `SELECT` setara).

Titik koma (`;`) digunakan sebagai pemisah standar antarpernyataan SQL, terutama ketika beberapa pernyataan dikirim dalam satu panggilan ke server.

### Beberapa Perintah SQL Terpenting
- `SELECT` — mengekstrak data dari basis data
- `UPDATE` — memperbarui data dalam basis data
- `DELETE` — menghapus data dari basis data
- `INSERT INTO` — memasukkan data baru ke dalam basis data
- `CREATE DATABASE` — membuat basis data baru
- `ALTER DATABASE` — memodifikasi basis data
- `CREATE TABLE` — membuat tabel baru
- `ALTER TABLE` — memodifikasi tabel
- `DROP TABLE` — menghapus tabel
- `CREATE INDEX` — membuat indeks (kunci pencarian)
- `DROP INDEX` — menghapus indeks

## Attribute
- **Case Sensitivity:** Kata kunci tidak *case-sensitive* (konvensi umum: huruf kapital)
- **Terminator Pernyataan:** Titik koma (`;`)
- **Kelompok Perintah:** DML (`SELECT`, `INSERT INTO`, `UPDATE`, `DELETE`), DDL (`CREATE`, `ALTER`, `DROP`), Indeks

## Example

### code snippet 1
Mengambil seluruh data dari tabel `Buku`.

```
SELECT * FROM Buku;
```

### code snippet 2
Memasukkan data buku ke dalam tabel Buku.

```
INSERT INTO Buku (ID_Buku, Judul, Penulis)
VALUES (2, 'Bumi', 'Tere Liye');
```

### code snippet 3
Mengubah judul buku dengan ID 2.

```
UPDATE Buku
SET Judul = 'Bumi Manusia'
WHERE ID_Buku = 2;
```

### code snippet 4
Menghapus data berdasarkan ID buku.

```
DELETE FROM Buku
WHERE ID_Buku = 2;
```

### code snippet 5
Membuat tabel Anggota dengan tiga kolom.

```
CREATE TABLE Anggota (
  ID_Anggota INT,
  Nama VARCHAR(100),
  Alamat VARCHAR(150)
);
```

## Security and Privacy
- Berhati-hati dengan perintah destruktif seperti``` DROP TABLE ```dan ```DELETE``` tanpa ```WHERE```; pastikan ada pencadangan (backup) dan otorisasi yang ketat.
- Hindari menggabungkan string input pengguna langsung ke dalam teks pernyataan SQL.

## Technical Summary
Konvensi penulisan kapital untuk kata kunci (```SELECT, FROM, WHERE```) meningkatkan keterbacaan kueri meski mesin SQL tidak mewajibkan kapitalisasi. Pastikan setiap definisi kolom pada ```CREATE TABLE``` dipisahkan tanda koma.

## Specifications
|Aspek	|Spesifikasi|
|---------|--------|
|Pemisah Pernyataan|```	;``` (titik koma)|
|Pemisah Kolom DDL|```	,``` (koma)|
|Perintah DDL Contoh|```	CREATE DATABASE, ALTER DATABASE, CREATE TABLE, ALTER TABLE, DROP TABLE```|
|Perintah Indeks|```	CREATE INDEX, DROP INDEX```|

## Compatibility
|Sistem / Lingkungan|	Status	|Catatan|
|----------|---------|--------|
|MySQL / PostgreSQL	|Didukung penuh	|Mengikuti sintaks dasar yang sama|
|SQL Server / Oracle	|Didukung penuh	\Opsi lanjutan ```ALTER/INDEX``` bisa berbeda dialek|
|SQLite|	Didukung	|Mendukung sintaks inti dengan beberapa batasan``` ALTER```|

## Reference
- International Organization for Standardization. (2023). Information technology — Database languages — SQL (ISO/IEC 9075). ISO. https://www.iso.org/standard/76583.html
- W3Schools. (2024). SQL Syntax. Refsnes Data. https://www.w3schools.com/sql/sql_syntax.asp
