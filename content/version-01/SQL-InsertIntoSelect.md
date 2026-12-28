---
date: 2026-12-24T09:00:00+07:00
title: "SQL INSERT INTO SELECT"
group: 3C
sorts: 1
terms: "programing"
owner: ALIFIA BUNGA HUMAIRA
description: "content description"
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
###  Salin mahasiswa ber-IPK minimal 3,50 ke calon penerima beasiswa
```
INSERT INTO CalonBeasiswa (NIM, Nama, IPK)
SELECT NIM, Nama, IPK FROM Mahasiswa
WHERE IPK >= 3.50;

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

Contain of information about security and privacy

## Technical Summary
Contain of information about tecnical things


## Spesifications

Contain of information about technology spesification

## Compability

Contain of compability of subject to another technology, using table for this kind of informtion.

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1
- ref 2
