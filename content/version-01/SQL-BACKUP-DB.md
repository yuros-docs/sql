---
date: 2026-12-24T09:00:00+07:00
title: "SQL BACKUP DATABASE"
group: "SQL"
sorts: 3
terms: "database"
owner: Salsabila Lutfiyah Azizah (1251170094-3C)
description: "Transliterasi dan 5 contoh penggunaan pernyataan SQL BACKUP DATABASE"
---

## General
`BACKUP DATABASE` yaitu pernyataan yang digunakan (umumnya di SQL Server) untuk membuat cadangan (backup) penuh dari database yang ada. Tambahkan WITH DIFFERENTIAL untuk backup yang hanya menyimpan perubahan sejak backup penuh terakhir.  

## Attribute
- `BACKUP DATABASE nama_database TO DISK = 'lokasi_file';`
- `WITH DIFFERENTIAL` (backup diferensial)
- `WITH NAME` (memberi nama/deskripsi set backup)
- `WITH COMPRESSION` (mengompresi file backup)
- `WITH INIT` (menimpa file backup lama)

## Example
###  code snipet 1
Backup penuh database ke drive D  
 ```
BACKUP DATABASE db_toko_online
TO DISK = 'D:\backups\db_toko_online.bak';
```
###  code snipet 2
Backup diferensial (hanya perubahan terbaru)
```
BACKUP DATABASE db_toko_online
TO DISK = 'D:\backups\db_toko_online_diff.bak'
WITH DIFFERENTIAL;
```
###  code snipet 3
Backup penuh dengan nama deskripsi (WITH NAME)   
```
BACKUP DATABASE db_akademik
TO DISK = 'C:\sql_backup\akademik_full.bak'
WITH NAME = 'Full Backup Akademik';
```
###  code snipet 4
Backup dengan kompresi untuk menghemat ruang (WITH COMPRESSION)  
```
BACKUP DATABASE db_keuangan
TO DISK = 'E:\backups\keuangan.bak'
WITH COMPRESSION;
```
###  code snipet 5
Backup dengan menimpa file backup lama (WITH INIT)
```
BACKUP DATABASE db_inventaris
TO DISK = 'D:\backups\inventaris.bak'
WITH INIT;
```
## Security and Privacy
File `.bak` hasil pencadangan memuat salinan penuh data sehingga harus disimpan di lokasi yang aman/terenkripsi, dibatasi hak aksesnya, dan tidak diunggah ke repositori publik.

## Technical Summary
Sintaks `BACKUP DATABASE ... TO DISK` merupakan perintah pencadangan native pada SQL Server yang mendukung backup penuh, diferensial, kompresi, dan penimpaan media backup.

## Spesifications
- Dialek Utama: Microsoft SQL Server (T-SQL)
- Format Output Umum: `.bak`

## Compability
| DBMS | `BACKUP DATABASE ... TO DISK` | Alternatif Backup |
| :--- | :--- | :--- |
| SQL Server | Didukung (native) | SQL Server Management Studio (SSMS) |
| MySQL / MariaDB | Tidak didukung sebagai sintaks SQL | `mysqldump` / `mariabackup` |
| PostgreSQL | Tidak didukung sebagai sintaks SQL | `pg_dump` / `pg_basebackup` |

## Reference
SQL BACKUP DATABASE Statement. (t.t.). W3Schools. Diambil 26 Desember 2026, dari https://www.w3schools.com/sql/sql_backup_db.asp
