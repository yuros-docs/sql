---
date: 2026-12-24T09:00:00+07:00
title: "SQL INSERT INTO SELECT"
group: SQL
sorts: 63
terms: "query language"
owner: ALIFIA BUNGA HUMAIRA
description: "Menyalin data ke tabel yang sudah ada"
---

## General
SQL 'INSERT INTO SELECT' digunakan untuk menyalin data dari tabel yang sudah ada dan memasukannya ke dalam tabel lain yang sudah ada. Sehingga mensyaratkan bahwa tipe data dalam tabel sumber dan tabel target harus sesuai.

## Attribute
- INSERT INTO: Mengambil dan memfilter data spesifik
- SELECT: Memilih kolom yang akan disalin
- FROM: Menentukan tabel sumber
- WHERE: Kondisi
## Example

Conain of example of code

### Hanya menyalin salah satu data
Salin hanya mahasiswa Ilmu perpustakaan ke anggota himpunan
```
INSERT INTO AnggotaHimpunan (nama, NIM, semester)
SELECT nama, NIM, semester FROM Mahasiswa
WHERE Prodi = 'Ilmu Perpustakaan';
```
### Salin mahasiswa ber-IPK minimal 3,50 ke calon penerima beasiswa
```
INSERT INTO CalonBeasiswa (NIM, Nama, IPK)
SELECT NIM, Nama, IPK FROM Mahasiswa
WHERE IPK >= 3.50;
```

### Salin mahasiswa yang sudah lulus ke data alumni
```
INSERT INTO Alumni (NIM, Nama, TahunLulus)
SELECT NIM, TahunLulus FROM Mahasiswa
WHERE STATUS = 'Lulus';
```

### Salin peminjaman buku yang terlambat ke daftar denda
```
INSERT INTO DendaPerpustakaan (NIM, KodeBuku, BatasKembali)
SELECT NIM, KodeBuku, BatasKembali FROM Peminjaman
WHERE BatasKembali < CURRENT_DATE AND TanggalKembali IS NULL;
```

### Salin dengan menggabungkan dua tabel
Salin peserta mata kuliah Klasifikasi dengan menggabungkan dua tabel
```
INSERT INTO PesertaPraktikum (NIM, Nama)
SELECT m.NIM, m.NAMA
FROM Mahasiswa m
JOIN KRS k ON m.NIM = k. NIM
WHERE k.MataKuliah = 'Klasifikasi'
```

## Security and Privacy

Jangan merangkai query dengan meng-escape input secara manual dan beri seriap akun database hak akses seminimal mungkin, sepeti akses bisa dibatasi sampai tingkat tabel, kolom, atau baris.

## Technical Summary

SELECT INTO bekerja dengan menggabungkan dua operasi dalam satu perintah. Seperti menyusun struktur tabel baru dari metadata kueri, lalu langsung menyisipkan (insert) baris datanya tanpa menampilkan hasil ke layar pengguna.Contain of information about tecnical things

## Spesifications

ISO/IEC 9075 Database Language, dengan versi terbaru yang disebut SQL:2023.

## Compability

| Teknologi | Keterangan |
|-----------|------------|
| SQL Server, MySQL, MariaDB, SQLite | Mendukung |

## Reference

- ref 1: W3Schools. SQL INSERT INTO SELECT, SQL SELECT INTO (https://www.w3schools.com/sql/default.asp)
- ref 2: PosgresSQL Global Development Group. SELECT INTO, SQL conformance (https://www.postgresql.org/docs/18/features.html)
- ref 3: OWASP Fondation. Database Security cheat sheet (https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html)
