---
date: 2026-12-24T09:00:00+07:00
title: "MySQL Advanced Functions"
group: "SQL"
sorts: 2
terms: "programming"
owner: An Nissa Aulia Hidayat
description: "Fungsi tanggal dan fungsi lanjutan MySQL dari ADDDATE hingga VERSION"
---

## General

Materi ini membahas fungsi MySQL untuk mengolah tanggal dan waktu serta fungsi lanjutan.

## Attribute

Bahasa dokumen: Indonesia. Tingkat: pemula. Topik: MySQL Advanced Functions.

## Example

### Advanced Logic and Conversion

Kelompok fungsi ini menangani percabangan, nilai NULL, dan perubahan tipe atau basis data angka.

#### BIN

```sql
SELECT BIN(10);
```

> Penjelasan: Mengubah angka menjadi biner.

#### BINARY

```sql
SELECT BINARY 'abc';
```

> Penjelasan: Mengubah nilai menjadi string biner (usang sejak MySQL 8.0.27).

#### CASE

```sql
SELECT CASE WHEN 80 >= 75 THEN 'Lulus' ELSE 'Remedial' END;
```

> Penjelasan: Percabangan banyak kondisi.

#### CAST

```sql
SELECT CAST('2026-12-30' AS DATE);
```

> Penjelasan: Mengubah tipe data.

#### COALESCE

```sql
SELECT COALESCE(NULL, 'cadangan');
```

> Penjelasan: Nilai pertama yang bukan NULL.

#### CONV

```sql
SELECT CONV(15, 10, 16);
```

> Penjelasan: Mengubah basis bilangan.

#### CONVERT

```sql
SELECT CONVERT('123', SIGNED);
```

> Penjelasan: Mengubah tipe data.

#### IF

```sql
SELECT IF(5 > 3, 'Ya', 'Tidak');
```

> Penjelasan: Memilih nilai berdasarkan kondisi.

#### IFNULL

```sql
SELECT IFNULL(NULL, 0);
```

> Penjelasan: Pengganti jika nilai NULL.

#### ISNULL

```sql
SELECT ISNULL(NULL);
```

> Penjelasan: Menghasilkan 1 jika NULL.

#### NULLIF

```sql
SELECT NULLIF(5, 5);
```

> Penjelasan: Menghasilkan NULL jika kedua nilai sama.

### System Information

Kelompok fungsi ini menampilkan informasi tentang koneksi, pengguna, database, dan server.

#### CONNECTION_ID

```sql
SELECT CONNECTION_ID();
```

> Penjelasan: ID koneksi saat ini.

#### CURRENT_USER

```sql
SELECT CURRENT_USER();
```

> Penjelasan: Akun yang dipakai server untuk otentikasi.

#### DATABASE

```sql
SELECT DATABASE();
```

> Penjelasan: Nama database aktif.

#### LAST_INSERT_ID

```sql
SELECT LAST_INSERT_ID();
```

> Penjelasan: Nilai AUTO_INCREMENT terakhir pada koneksi ini.

#### SESSION_USER

```sql
SELECT SESSION_USER();
```

> Penjelasan: Nama pengguna dan host koneksi.

#### SYSTEM_USER

```sql
SELECT SYSTEM_USER();
```

> Penjelasan: Nama pengguna dan host koneksi.

#### USER

```sql
SELECT USER();
```

> Penjelasan: Nama pengguna dan host koneksi.

#### VERSION

```sql
SELECT VERSION();
```

> Penjelasan: Versi server MySQL.

## Security and Privacy

Berhati-hati menampilkan informasi pengguna, database, dan versi server di aplikasi publik.

## Technical Summary

Fungsi Date mengolah tanggal dan waktu. Fungsi Advanced mencakup logika, konversi, dan informasi sistem.

## Spesifications

MySQL Server dan client SQL.

## Compability

Sebagian fungsi dapat berbeda atau tidak tersedia di database lain.

## Reference

- https://www.w3schools.com/mysql/mysql_ref_functions.asp
