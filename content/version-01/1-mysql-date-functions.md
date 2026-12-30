---
date: 2026-12-24T09:00:00+07:00
title: "MySQL Date Functions"
group: "SQL"
sorts: 1
terms: "programming"
owner: An Nissa Aulia Hidayat
description: "Fungsi tanggal dan fungsi lanjutan MySQL dari ADDDATE hingga VERSION"
---

## General

Materi ini membahas fungsi MySQL untuk mengolah tanggal dan waktu serta fungsi lanjutan.

## Attribute

Bahasa dokumen: Indonesia. Tingkat: pemula. Topik: MySQL Date Functions.

## Example

### Current Date and Time

Kelompok fungsi ini mengambil tanggal dan waktu yang sedang berjalan di server.

#### CURDATE

```sql
SELECT CURDATE();
```

> Penjelasan: Tanggal hari ini.

#### CURRENT_DATE

```sql
SELECT CURRENT_DATE();
```

> Penjelasan: Tanggal hari ini, sama dengan CURDATE.

#### CURRENT_TIME

```sql
SELECT CURRENT_TIME();
```

> Penjelasan: Waktu saat ini.

#### CURRENT_TIMESTAMP

```sql
SELECT CURRENT_TIMESTAMP();
```

> Penjelasan: Tanggal dan waktu saat ini.

#### CURTIME

```sql
SELECT CURTIME();
```

> Penjelasan: Waktu saat ini.

#### LOCALTIME

```sql
SELECT LOCALTIME();
```

> Penjelasan: Tanggal dan waktu saat ini, sama dengan NOW.

#### LOCALTIMESTAMP

```sql
SELECT LOCALTIMESTAMP();
```

> Penjelasan: Tanggal dan waktu saat ini, sama dengan NOW.

#### NOW

```sql
SELECT NOW();
```

> Penjelasan: Tanggal dan waktu saat pernyataan mulai dijalankan.

#### SYSDATE

```sql
SELECT SYSDATE();
```

> Penjelasan: Tanggal dan waktu saat fungsi dieksekusi.

### Date Calculation

Kelompok fungsi ini dipakai untuk operasi hitung pada tanggal, waktu, dan periode.

#### ADDDATE

```sql
SELECT ADDDATE('2026-12-30', INTERVAL 10 DAY);
```

> Penjelasan: Menambah 10 hari.

#### ADDTIME

```sql
SELECT ADDTIME('09:00:00', '01:30:00');
```

> Penjelasan: Menambah waktu.

#### DATE_ADD

```sql
SELECT DATE_ADD('2026-12-30', INTERVAL 1 MONTH);
```

> Penjelasan: Menambah 1 bulan.

#### DATE_SUB

```sql
SELECT DATE_SUB('2026-12-30', INTERVAL 7 DAY);
```

> Penjelasan: Mengurangi 7 hari.

#### SUBDATE

```sql
SELECT SUBDATE('2026-12-30', INTERVAL 1 YEAR);
```

> Penjelasan: Mengurangi 1 tahun.

#### SUBTIME

```sql
SELECT SUBTIME('10:00:00', '00:15:00');
```

> Penjelasan: Mengurangi waktu.

#### DATEDIFF

```sql
SELECT DATEDIFF('2026-12-30', '2026-12-01');
```

> Penjelasan: Selisih hari antara dua tanggal.

#### TIMEDIFF

```sql
SELECT TIMEDIFF('12:00:00', '09:30:00');
```

> Penjelasan: Selisih antara dua waktu.

#### PERIOD_ADD

```sql
SELECT PERIOD_ADD(202612, 2);
```

> Penjelasan: Menambah bulan pada periode YYYYMM.

#### PERIOD_DIFF

```sql
SELECT PERIOD_DIFF(202612, 202601);
```

> Penjelasan: Selisih bulan antara dua periode.

### Date Parts

Kelompok fungsi ini mengambil bagian tertentu dari sebuah tanggal.

#### DATE

```sql
SELECT DATE('2026-12-30 09:00:00');
```

> Penjelasan: Mengambil bagian tanggal.

#### DAY

```sql
SELECT DAY('2026-12-30');
```

> Penjelasan: Tanggal dalam bulan.

#### DAYNAME

```sql
SELECT DAYNAME('2026-12-30');
```

> Penjelasan: Nama hari.

#### DAYOFMONTH

```sql
SELECT DAYOFMONTH('2026-12-30');
```

> Penjelasan: Tanggal dalam bulan.

#### DAYOFWEEK

```sql
SELECT DAYOFWEEK('2026-12-30');
```

> Penjelasan: Nomor hari, 1 = Minggu.

#### DAYOFYEAR

```sql
SELECT DAYOFYEAR('2026-12-30');
```

> Penjelasan: Hari ke berapa dalam setahun.

#### MONTH

```sql
SELECT MONTH('2026-12-30');
```

> Penjelasan: Nomor bulan.

#### MONTHNAME

```sql
SELECT MONTHNAME('2026-12-30');
```

> Penjelasan: Nama bulan.

#### QUARTER

```sql
SELECT QUARTER('2026-12-30');
```

> Penjelasan: Kuartal dalam setahun.

#### WEEK

```sql
SELECT WEEK('2026-12-30');
```

> Penjelasan: Nomor minggu.

#### WEEKDAY

```sql
SELECT WEEKDAY('2026-12-30');
```

> Penjelasan: Nomor hari, 0 = Senin.

#### WEEKOFYEAR

```sql
SELECT WEEKOFYEAR('2026-12-30');
```

> Penjelasan: Minggu kalender dalam setahun.

#### YEAR

```sql
SELECT YEAR('2026-12-30');
```

> Penjelasan: Tahun.

#### YEARWEEK

```sql
SELECT YEARWEEK('2026-12-30');
```

> Penjelasan: Gabungan tahun dan nomor minggu.

#### LAST_DAY

```sql
SELECT LAST_DAY('2026-12-30');
```

> Penjelasan: Tanggal terakhir pada bulan tersebut.

### Time Parts

Kelompok fungsi ini mengambil bagian dari nilai waktu atau membentuk timestamp.

#### TIME

```sql
SELECT TIME('2026-12-30 09:15:30');
```

> Penjelasan: Mengambil bagian waktu.

#### HOUR

```sql
SELECT HOUR('09:15:30');
```

> Penjelasan: Mengambil jam.

#### MINUTE

```sql
SELECT MINUTE('09:15:30');
```

> Penjelasan: Mengambil menit.

#### SECOND

```sql
SELECT SECOND('09:15:30');
```

> Penjelasan: Mengambil detik.

#### MICROSECOND

```sql
SELECT MICROSECOND('09:15:30.000123');
```

> Penjelasan: Mengambil mikrodetik.

#### EXTRACT

```sql
SELECT EXTRACT(MONTH FROM '2026-12-30');
```

> Penjelasan: Mengambil bagian yang dipilih.

#### TIMESTAMP

```sql
SELECT TIMESTAMP('2026-12-30', '09:15:30');
```

> Penjelasan: Menggabungkan tanggal dan waktu.

### Date Format and Conversion

Kelompok fungsi ini mengatur tampilan dan mengubah bentuk data tanggal atau waktu.

#### DATE_FORMAT

```sql
SELECT DATE_FORMAT('2026-12-30', '%d/%m/%Y');
```

> Penjelasan: Memformat tanggal.

#### TIME_FORMAT

```sql
SELECT TIME_FORMAT('19:30:00', '%h:%i %p');
```

> Penjelasan: Memformat waktu.

#### STR_TO_DATE

```sql
SELECT STR_TO_DATE('30-12-2026', '%d-%m-%Y');
```

> Penjelasan: Mengubah teks menjadi tanggal.

#### MAKEDATE

```sql
SELECT MAKEDATE(2026, 32);
```

> Penjelasan: Membuat tanggal dari tahun dan hari ke-n.

#### MAKETIME

```sql
SELECT MAKETIME(9, 15, 30);
```

> Penjelasan: Membuat waktu dari jam, menit, detik.

#### FROM_DAYS

```sql
SELECT FROM_DAYS(740000);
```

> Penjelasan: Mengubah jumlah hari menjadi tanggal.

#### TO_DAYS

```sql
SELECT TO_DAYS('2026-12-30');
```

> Penjelasan: Mengubah tanggal menjadi jumlah hari.

#### SEC_TO_TIME

```sql
SELECT SEC_TO_TIME(3600);
```

> Penjelasan: Mengubah detik menjadi waktu.

#### TIME_TO_SEC

```sql
SELECT TIME_TO_SEC('01:00:00');
```

> Penjelasan: Mengubah waktu menjadi detik.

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
