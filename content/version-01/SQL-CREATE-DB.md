---
date: 2026-12-24T09:00:00+07:00
title: "SQL Create DB"
group: "SQL"
sorts: 1
terms: "database"
owner: Salsabila Lutfiyah Azizah 
description: "Transliterasi dan 5 contoh penggunaan pernyataan SQL CREATE DATABASE"
---

## General
`CREATE DATABASE` adalah pernyataan yang digunakan untuk membuat database SQL baru, ini membutuhkan hak admin (admin privilege) sebelum membuat database.

## Attribute
- `CREATE DATABASE nama_database;`
- `IF NOT EXISTS` (pengecekan aman di MySQL/MariaDB)
- `CHARACTER SET` (menentukan *character set*, misalnya `utf8mb4`)
- `COLLATE` (menentukan *collation*, misalnya `utf8mb4_unicode_ci`)

## Example
###  code snipet 1
Membuat database standar 
 ```
CREATE DATABASE db_toko_online;
```
###  code snipet 2
Membuat database dengan pengecekan IF NOT EXISTS (MySQL/MariaDB) 
```
CREATE DATABASE IF NOT EXISTS db_akademik;
```
###  code snipet 3
Membuat database dengan menentukan character set UTF-8   
```
CREATE DATABASE db_perpustakaan CHARACTER SET utf8mb4;
```
###  code snipet 4
Membuat database dengan character set dan collation  
```
CREATE DATABASE db_blog
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```
###  code snipet 5
Membuat database untuk sistem inventaris 
```
CREATE DATABASE db_inventaris_gudang;
```
## Security and Privacy
Hak akses CREATE DATABASE harus dibatasi hanya kepada administrator database (DBA) agar pembuatan database tetap terkontrol dan tidak disalahgunakan.

## Technical Summary
`CREATE DATABASE` merupakan perintah DDL (Data Definition Language) tingkat database yang mengalokasikan skema/ruang penyimpanan baru untuk tabel, view, dan objek lainnya.

## Spesifications
- Standar/Dialek: ANSI SQL / MySQL / MariaDB / SQL Server
- Kategori: DDL (Data Definition Language)

## Compability

| Fitur / Pernyataan | SQL Server | MySQL / MariaDB | PostgreSQL |
| :--- | :--- | :--- | :--- |
| `CREATE DATABASE` | Didukung | Didukung | Didukung |
| `IF NOT EXISTS` | Tidak langsung (pakai `IF DB_ID(...)`) | Didukung | Tidak didukung |
| `CHARACTER SET` / `COLLATE` | Sintaks `COLLATE` saja | Didukung penuh | `ENCODING` / `LC_COLLATE` |

## Reference
SQL CREATE DATABASE Statement. (t.t.). W3Schools. Diambil 26 Desember 2026, dari https://www.w3schools.com/sql/sql_create_db.asp
