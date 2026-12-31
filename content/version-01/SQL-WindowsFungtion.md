---
date: 2026-12-25T09:00:00+07:00
title: "SQL Window Function"
group: "SQL"
sorts: 1
terms: "database"
owner: Nabila Zahra
description: "Penjelasan dan contoh window function pada SQL"
---

## General

*Window function* menghitung sesuatu dari sekumpulan baris, yang disebut *window* (jendela). Berbeda dengan `GROUP BY`, baris tidak digabung. Semua baris tetap tampil dan hasil hitungan muncul sebagai kolom tambahan.

## Attribute

### Sintaks

```sql
SELECT column_name(s),
  function() OVER (
    PARTITION BY column_name
    ORDER BY column_name
  )
```

**Penjelasan**

**1. `SELECT column_name(s),`**

`SELECT` adalah perintah untuk mengambil data. `column_name(s)` diganti dengan nama kolom yang ingin ditampilkan, boleh satu atau beberapa (dipisahkan koma). Koma di akhir memisahkan kolom-kolom itu dengan kolom hasil window function.

**2. `function()`**

Bagian ini diganti dengan fungsi yang menentukan **apa yang dihitung**. Jenisnya antara lain:

- Fungsi agregat, seperti `SUM()`, `AVG()`, `COUNT()`, `MIN()`, dan `MAX()`.
- Fungsi peringkat, seperti `ROW_NUMBER()`, `RANK()`, dan `DENSE_RANK()`.
- Fungsi nilai, seperti `LAG()`, `LEAD()`, dan `FIRST_VALUE()`.

**3. `OVER ( )`**

`OVER` membuat fungsi bekerja sebagai window function. Isi kurungnya mengatur **baris mana yang dihitung dan bagaimana urutannya**. Hasilnya ditampilkan di setiap baris, tanpa menggabungkan baris-baris tersebut.

**4. `PARTITION BY column_name`**

Bagian ini membagi baris menjadi beberapa kelompok berdasarkan nilai suatu kolom. Baris dengan nilai yang sama masuk ke kelompok yang sama, dan fungsi dihitung terpisah di tiap kelompok. Jika tidak ditulis, semua baris dianggap satu kelompok.

**5. `ORDER BY column_name`**

Bagian ini menentukan urutan baris di dalam tiap kelompok. Urutan penting untuk peringkat dan untuk mengambil baris sebelum atau sesudahnya. Pada fungsi agregat seperti `SUM()`, penambahan `ORDER BY` umumnya membuat hasilnya dihitung secara bertahap.

**Catatan:** kode ini masih berupa kerangka. Agar bisa dijalankan, ganti `column_name` dan `function()` dengan nama yang sebenarnya, lalu tambahkan `FROM nama_tabel` setelah kurung tutup.

### Fungsi yang umum

| Fungsi | Kegunaan |
|---|---|
| `ROW_NUMBER()` | Nomor urut unik |
| `RANK()` | Peringkat, nilai sama mendapat nomor sama, lalu nomor dilompati |
| `DENSE_RANK()` | Peringkat tanpa lompatan nomor |
| `LAG()` | Mengambil nilai baris sebelumnya |
| `LEAD()` | Mengambil nilai baris sesudahnya |
| `FIRST_VALUE()` | Mengambil nilai baris pertama di window |
| `SUM()`, `AVG()`, `COUNT()`, `MIN()`, `MAX()` | Fungsi agregat yang dipakai bersama `OVER` |

## Example

**Data latihan**

**Jalankan bagian ini terlebih dahulu (cukup sekali)** agar tabel `karyawan` dan `penjualan` tersedia. Tanpa langkah ini, query contoh akan error.

```sql
CREATE TABLE karyawan (
    id INT PRIMARY KEY,
    nama VARCHAR(50),
    divisi VARCHAR(20),
    gaji INT
);

INSERT INTO karyawan (id, nama, divisi, gaji) VALUES
(1, 'Andi', 'IT', 9000000),
(2, 'Budi', 'IT', 12000000),
(3, 'Citra', 'IT', 9000000),
(4, 'Dewi', 'HR', 7000000),
(5, 'Eka', 'HR', 8000000),
(6, 'Fajar', 'HR', 6000000);

CREATE TABLE penjualan (
    bulan INT PRIMARY KEY,
    total INT
);

INSERT INTO penjualan (bulan, total) VALUES
(1, 100), (2, 150), (3, 120), (4, 180);
```

Isi tabel setelah perintah di atas dijalankan:

Tabel `karyawan`:

| id | nama | divisi | gaji |
|---|---|---|---|
| 1 | Andi | IT | 9000000 |
| 2 | Budi | IT | 12000000 |
| 3 | Citra | IT | 9000000 |
| 4 | Dewi | HR | 7000000 |
| 5 | Eka | HR | 8000000 |
| 6 | Fajar | HR | 6000000 |

Tabel `penjualan`:

| bulan | total |
|---|---|
| 1 | 100 |
| 2 | 150 |
| 3 | 120 |
| 4 | 180 |

###  code snipet 1

**Rata-rata gaji per divisi**

```sql
SELECT nama, divisi, gaji,
       AVG(gaji) OVER (PARTITION BY divisi) AS rata_divisi
FROM karyawan
ORDER BY id;
```

| nama | divisi | gaji | rata_divisi |
|---|---|---|---|
| Andi | IT | 9000000 | 10000000 |
| Budi | IT | 12000000 | 10000000 |
| Citra | IT | 9000000 | 10000000 |
| Dewi | HR | 7000000 | 7000000 |
| Eka | HR | 8000000 | 7000000 |
| Fajar | HR | 6000000 | 7000000 |

###  code snipet 2

**Peringkat gaji**

```sql
SELECT nama, gaji,
       ROW_NUMBER() OVER (ORDER BY gaji DESC, id) AS nomor,
       RANK()       OVER (ORDER BY gaji DESC)     AS peringkat,
       DENSE_RANK() OVER (ORDER BY gaji DESC)     AS peringkat_padat
FROM karyawan
ORDER BY nomor;
```

| nama | gaji | nomor | peringkat | peringkat_padat |
|---|---|---|---|---|
| Budi | 12000000 | 1 | 1 | 1 |
| Andi | 9000000 | 2 | 2 | 2 |
| Citra | 9000000 | 3 | 2 | 2 |
| Eka | 8000000 | 4 | 4 | 3 |
| Dewi | 7000000 | 5 | 5 | 4 |
| Fajar | 6000000 | 6 | 6 | 5 |

###  code snipet 3

**Total berjalan (*running total*)**

```sql
SELECT id, nama, gaji,
       SUM(gaji) OVER (ORDER BY id) AS total_berjalan
FROM karyawan
ORDER BY id;
```

| id | nama | gaji | total_berjalan |
|---|---|---|---|
| 1 | Andi | 9000000 | 9000000 |
| 2 | Budi | 12000000 | 21000000 |
| 3 | Citra | 9000000 | 30000000 |
| 4 | Dewi | 7000000 | 37000000 |
| 5 | Eka | 8000000 | 45000000 |
| 6 | Fajar | 6000000 | 51000000 |

###  code snipet 4

**Membandingkan antarbulan**

```sql
SELECT bulan, total,
       LAG(total)  OVER (ORDER BY bulan) AS bulan_lalu,
       LEAD(total) OVER (ORDER BY bulan) AS bulan_depan,
       total - LAG(total) OVER (ORDER BY bulan) AS selisih
FROM penjualan
ORDER BY bulan;
```

| bulan | total | bulan_lalu | bulan_depan | selisih |
|---|---|---|---|---|
| 1 | 100 | NULL | 150 | NULL |
| 2 | 150 | 100 | 120 | 50 |
| 3 | 120 | 150 | 180 | -30 |
| 4 | 180 | 120 | NULL | 60 |

###  code snipet 5

**Gaji tertinggi di tiap divisi**

```sql
SELECT divisi, nama, gaji
FROM (
    SELECT divisi, nama, gaji,
           ROW_NUMBER() OVER (
               PARTITION BY divisi
               ORDER BY gaji DESC
           ) AS nomor
    FROM karyawan
) AS urutan
WHERE nomor = 1
ORDER BY divisi;
```

| divisi | nama | gaji |
|---|---|---|
| HR | Eka | 8000000 |
| IT | Budi | 12000000 |

Jika ada gaji tertinggi yang sama dan semuanya ingin ditampilkan, ganti `ROW_NUMBER()` dengan `RANK()`.

## Security and Privacy

- Jangan menggabungkan input pengguna langsung ke dalam teks query. Gunakan *parameterized query* untuk mencegah SQL injection.
- Nama kolom pada `PARTITION BY` dan `ORDER BY` umumnya tidak bisa dijadikan parameter. Jika dipilih pengguna, cocokkan dengan daftar kolom yang diizinkan.
- Data seperti gaji bersifat sensitif. Batasi hak akses dan gunakan data tiruan saat latihan.

## Technical Summary

- Window function dihitung setelah `WHERE`, `GROUP BY`, dan `HAVING`, sehingga tidak dapat langsung dipakai di `WHERE`. Gunakan subquery atau CTE.
- Jika `OVER` memakai `ORDER BY` tanpa frame, frame bawaan fungsi agregat adalah dari awal partisi sampai baris saat ini (beserta baris yang nilai urutnya sama).
- Perhitungan ini dapat memerlukan pengurutan data. Index pada kolom partisi dan urutan bisa membantu performa.

## Spesifications

- Bahasa: SQL
- Standar: window function diperkenalkan pada SQL:2003
- Klausa utama: `OVER`, `PARTITION BY`, `ORDER BY`, dan frame (`ROWS` atau `RANGE`)

## Compability

| Database | Dukungan mulai versi |
|---|---|
| MySQL | 8.0 |
| MariaDB | 10.2 |
| PostgreSQL | 8.4 |
| SQL Server | 2005 (`LAG`, `LEAD`, dan `FIRST_VALUE` mulai 2012) |
| Oracle | 8i |
| SQLite | 3.25.0 |
| MS Access | Tidak didukung |

## Reference
W3Schools. (n.d.). *SQL window functions*. Retrieved December 28, 2026, from https://www.w3schools.com/sql/sql_window_functions.asp
