---
date: 2026-12-24T09:00:00+07:00.
title: "SQL Alter Table"
group: "SQL"
sorts: 54
terms: "Database"
owner: Mutia Irzaini Rahma
description: "Cara mengubah struktur tabel yang sudah ada dengan perintah ALTER TABLE"
---

## General

`ALTER TABLE` adalah perintah SQL untuk mengubah tabel yang sudah ada. Perintah ini dapat menambah, menghapus, mengganti nama, atau mengubah kolom, serta mengatur constraint dan nama tabel.

## Attribute

| Operasi | Kegunaan |
|---|---|
| `ADD` | Menambah kolom |
| `DROP COLUMN` | Menghapus kolom |
| `RENAME COLUMN` | Mengganti nama kolom |
| `ALTER COLUMN` / `MODIFY` | Mengubah tipe data, ukuran, atau aturan kolom |
| `ADD CONSTRAINT` | Menambah aturan pada tabel |
| `RENAME TO` | Mengganti nama tabel |

## Example

Contoh berikut memakai sintaks MySQL dan dijalankan berurutan. Siapkan tabel latihan:

```sql
CREATE TABLE anggota (
  id INT PRIMARY KEY,
  nama VARCHAR(100),
  umur INT
);
```

### code snipet 1

**Menambah kolom**

```sql
ALTER TABLE anggota
ADD email VARCHAR(255);
```

### code snipet 2

**Mengubah ukuran kolom dan mewajibkan isinya**

```sql
ALTER TABLE anggota
MODIFY email VARCHAR(100) NOT NULL;
```

Di SQL Server gunakan `ALTER COLUMN email VARCHAR(100) NOT NULL`. Jika tabel sudah berisi data, pastikan tidak ada nilai `NULL` atau teks yang melebihi ukuran baru.

### code snipet 3

**Mengganti nama kolom**

```sql
ALTER TABLE anggota
RENAME COLUMN nama TO nama_lengkap;
```

### code snipet 4

**Menambah constraint**

```sql
ALTER TABLE anggota
ADD CONSTRAINT chk_umur CHECK (umur >= 18);
```

### code snipet 5

**Menghapus kolom**

```sql
ALTER TABLE anggota
DROP COLUMN email;
```

## Security and Privacy

- Berikan hak `ALTER` hanya kepada akun yang memerlukan.
- Buat backup sebelum menghapus kolom atau mengubah tipe data karena data bisa hilang.
- Kolom baru yang menyimpan data pribadi perlu diatur hak aksesnya.

## Technical Summary

- `ALTER TABLE` termasuk Data Definition Language (DDL).
- Kolom baru tanpa `DEFAULT` umumnya berisi `NULL` pada baris lama.
- Pada tabel besar, perubahan struktur dapat memakan waktu dan mengunci tabel.
- Uji perubahan di database latihan sebelum diterapkan di produksi.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | SQL |
| Kategori | DDL |
| Objek | Tabel |
| Hak akses | Izin `ALTER` atau yang setara |

## Compability

| Database | Ubah kolom | Ganti nama kolom | Ganti nama tabel |
|---|---|---|---|
| MySQL | `MODIFY` | `RENAME COLUMN` (8.0 ke atas) | `RENAME TO` |
| PostgreSQL | `ALTER COLUMN ... TYPE` | `RENAME COLUMN` | `RENAME TO` |
| SQL Server | `ALTER COLUMN` | `sp_rename` | `sp_rename` |
| Oracle | `MODIFY` | `RENAME COLUMN` | `RENAME TO` |
| SQLite | Sangat terbatas | `RENAME COLUMN` | `RENAME TO` |

## Reference

- MySQL. (n.d.). *ALTER TABLE statement*. MySQL 8.4 reference manual. https://dev.mysql.com/doc/refman/8.4/en/alter-table.html
- PostgreSQL Global Development Group. (n.d.). *ALTER TABLE*. PostgreSQL documentation. https://www.postgresql.org/docs/current/sql-altertable.html
- W3Schools. (n.d.). *SQL ALTER TABLE statement*. Retrieved December 29, 2026, from https://www.w3schools.com/sql/sql_alter.asp
