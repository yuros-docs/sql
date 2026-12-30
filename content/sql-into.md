---
date: 2026-12-24T09:00:00+07:00
title: "SQL INTRO"
group: "Database Programming"
sorts: 2
terms: "database"
owner: "Ideta Aicida Nurhaliza"
description: "Dokumentasi sejarah standar ANSI/ISO SQL, kemampuan utama, konsep RDBMS, integrasi situs web, serta contoh DDL dan DML."
---

## General
SQL (*Structured Query Language*) adalah bahasa standar untuk mengakses dan memanipulasi basis data, yang menjadi standar ANSI pada tahun 1986 dan ISO pada tahun 1987. Meskipun memiliki berbagai dialek, implementasi yang sesuai standar mendukung perintah inti seperti `SELECT`, `INSERT`, `UPDATE`, `DELETE`, dan `WHERE`.

SQL dapat menjalankan kueri, mengambil, menyisipkan, memperbarui, dan menghapus data; membuat basis data, tabel, prosedur tersimpan, serta *view*; dan mengatur izin akses. Untuk menampilkan data di situs web, umumnya dibutuhkan RDBMS, bahasa *scripting* sisi server (seperti PHP atau ASP), kueri SQL, serta HTML/CSS.

### RDBMS
*Relational Database Management System* (RDBMS) adalah fondasi sistem basis data modern (seperti MS SQL Server, IBM DB2, Oracle, MySQL, dan Microsoft Access). Data disimpan dalam tabel berisi kolom (entitas vertikal) dan baris/*record* (entitas horizontal).

## Attribute
- **Standarisasi:** ANSI (1986), ISO (1987)
- **Model Data:** Relasional (RDBMS — tabel, kolom, baris)
- **Perintah Inti:** `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `WHERE`, `CREATE`
- **Integrasi Web:** RDBMS + *server-side scripting* + SQL + HTML/CSS

## Example

### code snippet 1
Membuat basis data baru bernama `Perpustakaan`.
```
CREATE DATABASE Perpustakaan;
```

### code snippet 2Membuat tabel Buku dengan tiga kolom.

```
CREATE TABLE Buku (
  ID_Buku INT,
  Judul VARCHAR(100),
  Penulis VARCHAR(50)
);
```

### code snippet 3
Memasukkan data buku ke dalam tabel Buku.

```
INSERT INTO Buku (ID_Buku, Judul, Penulis)
VALUES (1, 'Hujan', 'Tere Liye');
```

### code snippet 4
Memperbarui nama penulis berdasarkan ID buku.

```
UPDATE Buku
SET Penulis = 'Tere Liye'
WHERE ID_Buku = 1;
```

### code snippet 5
Menghapus data buku dengan ID 1.

```
DELETE FROM Buku
WHERE ID_Buku = 1;
```

## Security and Privacy
- Selalu sertakan klausa WHERE yang spesifik pada UPDATE dan DELETE agar tidak mengubah atau menghapus seluruh baris secara tidak sengaja.
- Pisahkan kredensial koneksi basis data dari kode sumber publik dan terapkan enkripsi koneksi (TLS) saat berkomunikasi dengan server RDBMS.

## Technical Summary
Perintah dibagi menjadi kelompok definisi struktur (seperti ```CREATE DATABASE``` dan ```CREATE TABLE```) dan manipulasi data (```INSERT INTO, UPDATE, DELETE```). Pada definisi kolom ```CREATE TABLE```, setiap definisi kolom dipisahkan koma (```,```).

## Specifications
|Aspek|Spesifikasi|
|---------|--------|
|Standar|ANSI / ISO SQL|
|Tipe Kolom Contoh|```INT, VARCHAR(100), VARCHAR(50)```|
|Struktur RDBMS|Tabel, kolom (vertikal), baris/record (horizontal)|
|Operasi CRUD|```INSERT, SELECT, UPDATE, DELETE```

## Compatibility
|Teknologi / Lingkungan|Status|Catatan|
|----------|---------|----------|
|MySQL / MariaDB|Didukung penuh|Mendukung DDL/DML standar|
|PostgreSQL|Didukung penuh|Mendukung tipe ```INT``` dan ```VARCHARSQL```|
|SQL Server / IBM DB2 / Oracle|Didukung penuh|Variasi tipe data/izin mengikuti dialek|
|PHP / ASP (Server-Side)|Didukung|Umum dipakai untuk integrasi web + SQL|

## Reference
- International Organization for Standardization. (2023). Information technology — Database languages — SQL (ISO/IEC 9075). ISO. https://www.iso.org/standard/76583.html
- W3Schools. (2024). SQL Introduction. Refsnes Data. https://www.w3schools.com/sql/sql_intro.asp
