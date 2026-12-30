---
date: 2026-12-24T09:00:00+07:00
title: "SQL HOME"
group: "Database Programming"
sorts: 1
terms: "database"
owner: "Ideta Aicida Nurhaliza"
description: "Dokumentasi pengenalan dasar SQL (Structured Query Language), sistem basis data yang mendukung, serta contoh kueri dasar SELECT, INSERT, dan ORDER BY."
---

## General
SQL (*Structured Query Language*) adalah bahasa standar untuk menyimpan, memanipulasi, dan mengambil data dalam basis data. SQL dapat digunakan pada berbagai sistem basis data, seperti MySQL, SQL Server, MS Access, Oracle, PostgreSQL, dan lainnya.

## Attribute
- **Standar Bahasa:** SQL (*Structured Query Language*)
- **Fungsi Utama:** Query, manipulasi, dan pengelolaan data relasional
- **Perintah Contoh:** `SELECT`, `WHERE`, `INSERT INTO`, `ORDER BY`
- **Sistem Pendukung:** MySQL, SQL Server, MS Access, Oracle, PostgreSQL

## Example

### code snippet 1
Menampilkan seluruh kolom dan data dari tabel `Mahasiswa`.

```SELECT * FROM Mahasiswa;```

### code snippet 2
Menampilkan kolom Nama saja dari tabel Mahasiswa.

```SELECT Nama FROM Mahasiswa;```

### code snippet 3
Menampilkan data mahasiswa berdasarkan NIM tertentu.

```
SELECT * FROM Mahasiswa
WHERE NIM = '1251170019';
```

### code snippet 4
Menambahkan satu data mahasiswa ke dalam tabel Mahasiswa.

```
INSERT INTO Mahasiswa (NIM, Nama)
VALUES ('1251170019', 'Ian');
```

### code snippet 5
Mengurutkan data mahasiswa berdasarkan nama dari A sampai Z.

```
SELECT * FROM Mahasiswa
ORDER BY Nama ASC;
```

## Security and Privacy
- Selalu gunakan parameterized queries atau prepared statements saat menjalankan kueri dari input pengguna untuk mencegah serangan SQL injection.
- Batasi hak akses akun basis data sesuai prinsip least privilege agar pengguna baca-saja tidak dapat mengubah atau menghapus tabel.

## Technical Summary
Kueri baca menggunakan ```SELECT ```dan penyaringan ```WHERE```, penyisipan baris menggunakan ```INSERT INTO```, serta pengurutan hasil menggunakan ```ORDER BY ... ASC``. Menambahkan titik koma (```;```) di akhir pernyataan membantu memisahkan perintah saat eksekusi batch.

## Specifications
|Aspek|Spesifikasi|
|--------|--------|
|Bahasa|SQL|
|Paradigma|Deklaratif / Relasional|
|Klausul Contoh|```SELECT, FROM, WHERE, INSERT INTO, VALUES, ORDER BY```|
|Arah Urutan|```ASC`` (menaik / A–Z)|

## Compatibility
|Sistem / Lingkungan|Status|Catatan|
|---------|---------|--------|
|MySQL / MariaDB|Didukung penuh|Sintaks dasar ```SELECT, INSERT```, dan``` ORDER BY ```identik|
|PostgreSQL|Didukung penuh|Kompatibel dengan standar SQL|
|Microsoft SQL Server|Didukung penuh|Kompatibel dengan penyesuaian dialek lanjutan|
|Oracle Database|Didukung penuh|Kompatibel dengan standar kueri dasar|
|MS Access|Didukung|Mendukung kueri standar dengan batasan dialek|

## Reference
- International Organization for Standardization. (2023). Information technology — Database languages — SQL (ISO/IEC 9075). ISO. https://www.iso.org/standard/76583.html
- W3Schools. (2024). SQL Tutorial. Refsnes Data. https://www.w3schools.com/sql/
