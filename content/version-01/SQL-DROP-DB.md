---
date: 2026-12-24T09:00:00+07:00
title: "SQL DROP DATABASE"
group: "SQL"
sorts: 2
terms: "database"
owner: Salsabila Lutfiyah Azizah (1251170094-3C)
description: "Transliterasi dan 5 contoh penggunaan pernyataan SQL DROP DATABASE"
---

## General
`DROP DATABASE` adalah pernyataan yang digunakan untuk menghapus database SQL yang sudah ada beserta seluruh isinya secara permanen (tabel, view, stored procedure, dan data).

## Attribute
- `DROP DATABASE nama_database;`
- `IF EXISTS` (mencegah *error* jika database tidak ditemukan)
- `DROP SCHEMA` (sinonim `DROP DATABASE` di MySQL/MariaDB)_ci`)

## Example
###  code snipet 1
Menghapus database secara langsung 
```
DROP DATABASE db_toko_online;
```
###  code snipet 2
Menghapus database dengan aman menggunakan IF EXISTS agar tidak error) 
```
DROP DATABASE IF EXISTS db_testing_lama;
```
###  code snipet 3
Menghapus database sementara (staging)   
```
DROP DATABASE db_staging_2025;
```
###  code snipet 4
Menghapus database arsip yang sudah tidak digunakan  
```
DROP DATABASE IF EXISTS db_arsip_lama;
```
###  code snipet 5
Menghapus skema database (sinonim di MySQL/MariaDB)  
```
DROP SCHEMA IF EXISTS db_latihan;
```
## Security and Privacy
Penghapusan database bersifat permanen dan tidak dapat dibatalkan tanpa cadangan (backup). Batasi hak akses `DROP DATABASE` hanya untuk admin dan pastikan backup terbaru sudah tersedia sebelum dijalankan.

## Technical Summary
`DROP DATABASE` termasuk perintah DDL yang langsung menghapus metadata dan seluruh objek di dalam database target.

## Spesifications
- Standar/Dialek: ANSI SQL / MySQL / MariaDB / SQL Server
- Kategori: DDL (Data Definition Language)

## Compability

| Fitur | SQL Server | MySQL / MariaDB | PostgreSQL |
| :--- | :--- | :--- | :--- |
| `DROP DATABASE` | Didukung | Didukung | Didukung |
| `IF EXISTS` | Didukung (SQL Server 2016+) | Didukung | Didukung |
| `DROP SCHEMA` / `COLLATE` | Berbeda (`SCHEMA` ≠ `DATABASE`) | Sinonim `DROP DATABASE` | Berbeda (`SCHEMA` ≠ `DATABASE`) |

## Reference
SQL DROP DATABASE Statement. (t.t.). W3Schools. Diambil 26 Desember 2026, dari https://www.w3schools.com/sql/sql_drop_db.asp
