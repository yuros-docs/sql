---
date: 2026-12-24T09:00:00+07:00
title: "SQL-Keyword-A-F"
group: SQL
sorts: 71
terms: "query language"
owner: Selly Chandra Kirana
description: "Dokumentasi dan transliterasi SQL Keywords dari ADD hingga FULL OUTER JOIN"
---

## General
SQL Keywords adalah kata cadangan (reserved words) dalam Structured Query Language (SQL) yang punya fungsi khusus. Kata-kata ini dipakai untuk mengatur struktur basis data, mengolah data, memberi batasan (constraint), menyaring dan mengurutkan hasil kueri, sampai menggabungkan tabel.

Berikut terjemahan 43 SQL Keywords dari ADD sampai FULL OUTER JOIN berdasarkan W3Schools:

| Keyword | Penjelasan (Bahasa Indonesia) |
| :--- | :--- |
| `ADD` | Menambahkan kolom baru ke dalam tabel yang sudah ada |
| `ADD CONSTRAINT` | Menambahkan batasan (*constraint*) setelah tabel selesai dibuat |
| `ALL` | Mengembalikan nilai benar (`true`) jika semua nilai dari *subquery* memenuhi kondisi |
| `ALTER` | Menambahkan, menghapus, atau memodifikasi kolom dalam tabel, maupun mengubah tipe data kolom |
| `ALTER COLUMN` | Mengubah tipe data dari sebuah kolom dalam tabel |
| `ALTER TABLE` | Menambahkan, menghapus, atau memodifikasi kolom dalam tabel |
| `ALTER VIEW` | Memperbarui sebuah *view* |
| `AND` | Hanya menyertakan baris data apabila kedua kondisi sama-sama bernilai benar (`true`) |
| `ANY` | Mengembalikan nilai benar (`true`) jika salah satu nilai dari *subquery* memenuhi kondisi |
| `AS` | Mengganti nama kolom atau tabel sementara dengan nama alias |
| `ASC` | Mengurutkan kumpulan hasil kueri secara menaik (*ascending*, A–Z / kecil ke besar) |
| `BACKUP DATABASE` | Membuat cadangan (*backup*) dari basis data yang sudah ada |
| `BETWEEN` | Memilih nilai yang berada di dalam rentang tertentu |
| `CASE` | Menghasilkan keluaran (*output*) yang berbeda berdasarkan kondisi tertentu |
| `CHECK` | Batasan (*constraint*) yang membatasi nilai yang dapat dimasukkan ke dalam sebuah kolom |
| `COLUMN` | Mengubah tipe data sebuah kolom atau menghapus kolom dalam tabel |
| `CONSTRAINT` | Menambahkan atau menghapus sebuah batasan (*constraint*) |
| `CREATE` | Membuat basis data, indeks, *view*, tabel, atau prosedur baru |
| `CREATE DATABASE` | Membuat basis data SQL baru |
| `CREATE INDEX` | Membuat indeks pada tabel (memperbolehkan nilai duplikat) |
| `CREATE OR REPLACE VIEW` | Memperbarui *view* yang sudah ada atau membuatnya jika belum ada |
| `CREATE TABLE` | Membuat tabel baru di dalam basis data |
| `CREATE PROCEDURE` | Membuat prosedur tersimpan (*stored procedure*) |
| `CREATE UNIQUE INDEX` | Membuat indeks unik pada tabel (tidak memperbolehkan nilai duplikat) |
| `CREATE VIEW` | Membuat *view* berdasarkan hasil dari pernyataan `SELECT` |
| `DATABASE` | Membuat atau menghapus basis data SQL |
| `DEFAULT` | Batasan (*constraint*) yang menyediakan nilai bawaan (*default*) untuk sebuah kolom |
| `DELETE` | Menghapus baris data dari sebuah tabel |
| `DESC` | Mengurutkan kumpulan hasil kueri secara menurun (*descending*, Z–A / besar ke kecil) |
| `DISTINCT` | Memilih hanya nilai yang unik (berbeda/tidak duplikat) |
| `DROP` | Menghapus kolom, *constraint*, basis data, indeks, tabel, atau *view* |
| `DROP COLUMN` | Menghapus sebuah kolom dari tabel |
| `DROP CONSTRAINT` | Menghapus *constraint* `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY`, atau `CHECK` |
| `DROP DATABASE` | Menghapus basis data SQL yang sudah ada |
| `DROP DEFAULT` | Menghapus *constraint* `DEFAULT` |
| `DROP INDEX` | Menghapus indeks dalam sebuah tabel |
| `DROP TABLE` | Menghapus tabel yang sudah ada di dalam basis data |
| `DROP VIEW` | Menghapus sebuah *view* |
| `EXEC` | Menjalankan prosedur tersimpan (*stored procedure*) |
| `EXISTS` | Menguji keberadaan baris data apa pun di dalam sebuah *subquery* |
| `FOREIGN KEY` | Batasan berupa kunci yang digunakan untuk menghubungkan dua tabel |
| `FROM` | Menentukan tabel mana yang datanya akan dipilih atau dihapus |
| `FULL OUTER JOIN` | Mengembalikan semua baris ketika terdapat kecocokan data baik di tabel kiri maupun tabel kanan |

## Attribute
Beberapa catatan tambahan soal penggunaan SQL Keywords (A–F):

• Huruf besar/kecil: SQL sebenarnya nggak mempermasalahkan huruf kapital atau kecil, tapi keyword biasanya ditulis HURUF KAPITAL biar gampang dibedakan dari nama tabel dan kolom.
• Fungsinya terbagi jadi beberapa jenis:
◦ Bikin/ubah/hapus struktur tabel (Data Definition Language): CREATE, ALTER, DROP.
◦ Hapus baris data (Data Manipulation Language): DELETE.
◦ Saring & urutkan data: AND, ALL, ANY, BETWEEN, DISTINCT, EXISTS, ASC, DESC.
◦ Aturan/batasan (Constraint): CHECK, DEFAULT, FOREIGN KEY, ADD CONSTRAINT, DROP CONSTRAINT.
◦ Alias, logika & gabung tabel: AS, CASE, FROM, FULL OUTER JOIN.
• Tempat uji coba: Semua contoh kode di bagian Example pakai tabel bawaan W3Schools SQL Tryit Editor (Products, OrderDetails, Orders), jadi bisa langsung dicoba jalanin di sana.

## Example
Berikut adalah 5 contoh potongan kode menggunakan 5 keyword berbeda dari rentang `ADD` hingga `FULL OUTER JOIN`:

### code snipet 1

Penggunaan keyword **`AND`** untuk menampilkan produk dari kategori nomor 2 (`CategoryID = 2`) yang harganya lebih dari 20:

```sql
SELECT ProductName, CategoryID, Price
FROM Products
WHERE CategoryID = 2 AND Price > 20;
```

**Penjelasan:** Data hanya ditampilkan apabila kedua kondisi bernilai benar sekaligus (`CategoryID = 2` dan `Price > 20`).

### code snipet 2

Penggunaan keyword **`AS`** untuk memberikan nama kolom alias berbahasa Indonesia sekaligus menghitung harga paket isi 10 unit:

```sql
SELECT ProductName AS Nama_Produk,
       Price AS Harga_Satuan,
       Price * 10 AS Harga_Paket_10
FROM Products;
```

**Penjelasan:** Keyword `AS` hanya mengubah judul kolom pada hasil tampilan tanpa mengubah nama kolom asli di dalam tabel.

### code snipet 3

Penggunaan keyword **`BETWEEN`** untuk mencari detail pesanan dengan jumlah barang (`Quantity`) antara 30 hingga 50 unit:

```sql
SELECT OrderID, ProductID, Quantity
FROM OrderDetails
WHERE Quantity BETWEEN 30 AND 50;
```

**Penjelasan:** Rentang `BETWEEN` bersifat inklusif, sehingga baris dengan nilai `30` maupun `50` tetap ikut ditampilkan.

### code snipet 4

Penggunaan keyword **`CASE`** untuk memberi label kategori pesanan berdasarkan jumlah barang (`Quantity`):

```sql
SELECT OrderID,
       Quantity,
       CASE
           WHEN Quantity < 10 THEN 'Skala Kecil'
           WHEN Quantity BETWEEN 10 AND 30 THEN 'Skala Menengah'
           ELSE 'Skala Besar'
       END AS Kategori_Pesanan
FROM OrderDetails;
```

**Penjelasan:** Keyword `CASE` berfungsi seperti percabangan logika (*if-else*) untuk menghasilkan teks label yang berbeda sesuai kondisi nilai kolom.

### code snipet 5

Penggunaan keyword **`DESC`** untuk mengurutkan riwayat pesanan dari tanggal paling baru ke paling lama:

```sql
SELECT OrderID, CustomerID, OrderDate
FROM Orders
ORDER BY OrderDate DESC;
```

**Penjelasan:** `ORDER BY OrderDate DESC` menyusun data secara menurun (*descending*) sehingga transaksi terbaru tampil di urutan paling atas.

## Security and Privacy

• Kehilangan Data: Perintah seperti DROP TABLE, DROP DATABASE, DELETE, dan ALTER dapat mengubah atau menghapus data secara permanen, sehingga hak aksesnya perlu dibatasi.
• SQL Injection: Input pengguna yang langsung digabungkan ke kondisi seperti AND, BETWEEN, atau EXISTS berisiko memicu SQL Injection. Gunakan parameterized queries untuk mencegah kebocoran data.

## Technical Summary
• Kategori Utama:Reserved words standar SQL yang mencakup DDL, DML, constraints, operator logika, pengurutan, dan penggabungan tabel.
• Cakupan Materi: 43 SQL Keywords dari ADD hingga FULL OUTER JOIN (huruf A–F).

## Spesifications

• Bahasa: SQL (Structured Query Language)
• Standar Dasar: ANSI/ISO SQL

## Compability

| Fitur / Keyword | MySQL | PostgreSQL | SQL Server | Oracle | SQLite |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Keyword dasar (`AND`, `AS`, `BETWEEN`, `CASE`, `DESC`, `ADD`, `ALTER TABLE`, `CREATE TABLE`) | Didukung | Didukung | Didukung | Didukung | Didukung |
| `FULL OUTER JOIN` | Tidak didukung langsung (pakai `UNION`) | Didukung | Didukung | Didukung | Didukung (mulai v3.39.0) |
| `BACKUP DATABASE` | Tidak didukung (pakai `mysqldump`) | Tidak didukung (pakai `pg_dump`) | Didukung | Tidak didukung (pakai `RMAN`) | Tidak didukung (pakai `.backup`) |

## Reference

W3Schools. (n.d.). *SQL keywords*. Retrieved December 24, 2026, from https://www.w3schools.com/sql/sql_ref_keywords.asp
W3Schools. (n.d.). *SQL tutorial*. Retrieved December 24, 2026, from https://www.w3schools.com/sql/default.asp
