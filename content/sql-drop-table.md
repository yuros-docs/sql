---
date: 2026-12-24T09:00:00+07:00.
title: "SQL Drop Table"
group: "SQL"
sorts: 53
terms: "Programing"
owner: Mutia Irzaini Rahma
description: "Cara menghapus tabel dari database dengan perintah DROP TABLE"
---

## General

`DROP TABLE` adalah perintah SQL untuk menghapus tabel secara permanen. Struktur beserta seluruh isinya ikut hilang, sehingga perintah ini harus dipakai dengan hati-hati.

## Attribute

| Atribut | Keterangan |
|---|---|
| `table_name` | Nama tabel yang dihapus |
| `IF EXISTS` | Mencegah error jika tabel tidak ada |
| `TRUNCATE TABLE` | Perintah terkait: menghapus semua baris, struktur tabel tetap ada |

## Example

Gunakan database latihan, karena contoh berikut menghapus data.

### code snipet 1

**Menghapus satu tabel**

```sql
DROP TABLE pelanggan;
```

### code snipet 2

**Menghapus hanya jika tabel ada**

```sql
DROP TABLE IF EXISTS kurir;
```

### code snipet 3

**Menghapus beberapa tabel sekaligus** (MySQL, PostgreSQL, SQL Server)

```sql
DROP TABLE IF EXISTS log_lama, data_sementara;
```

### code snipet 4

**Tabel yang berelasi: hapus tabel anak lebih dahulu**

```sql
DROP TABLE detail_pesanan;  -- memiliki foreign key ke pesanan
DROP TABLE pesanan;
```

### code snipet 5

**Mengosongkan isi tanpa menghapus tabel**

```sql
TRUNCATE TABLE riwayat;
```

## Security and Privacy

- Batasi hak `DROP` hanya untuk akun yang benar-benar memerlukan.
- Buat backup sebelum menghapus tabel.
- Jangan menyusun nama tabel langsung dari input pengguna karena rawan SQL injection.
- Data dalam backup tetap ada setelah tabel dihapus, jadi kelola juga backup yang berisi data pribadi.

## Technical Summary

- `DROP TABLE` termasuk Data Definition Language (DDL).
- Pada umumnya tabel yang dirujuk foreign key tidak bisa dihapus sebelum relasinya dilepas atau tabel anaknya dihapus.
- Di MySQL dan Oracle perintah ini langsung di-commit. Di PostgreSQL dan SQL Server, perintah ini dapat di-rollback jika dijalankan dalam transaksi yang belum di-commit.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | SQL |
| Kategori | DDL |
| Objek | Tabel |
| Hak akses | Izin `DROP` atau yang setara |

## Compability

| Database | `DROP TABLE` | `IF EXISTS` | `TRUNCATE TABLE` |
|---|---|---|---|
| MySQL | Ya | Ya | Ya |
| PostgreSQL | Ya | Ya | Ya |
| SQL Server | Ya | Ya (2016 ke atas) | Ya |
| Oracle | Ya | Tergantung versi (23ai ke atas) | Ya |
| SQLite | Ya | Ya | Tidak, gunakan `DELETE FROM` |

## Reference

- MySQL. (n.d.). *DROP TABLE statement*. MySQL 8.4 reference manual. https://dev.mysql.com/doc/refman/8.4/en/drop-table.html
- PostgreSQL Global Development Group. (n.d.). *DROP TABLE*. PostgreSQL documentation. https://www.postgresql.org/docs/current/sql-droptable.html
- W3Schools. (n.d.). *SQL DROP TABLE statement*. Retrieved December 29, 2026, from https://www.w3schools.com/sql/sql_drop_table.asp
