---
date: 2026-12-24T09:00:00+07:00
title: "SQL SELECT INTO"
group: "SQL"
sorts: 1
terms: "programing"
owner: Alifia Bunga Humaira
description: "content description"
---

## GENERAL
SQL 'SELECT INTO' digunakan untuk membuat tabel baru dan mengisinya dengan data dari tabel yang sudah ada. Berguna untuk membuat cadangan atau tabel sementara untuk keperluan analisis. 

## Attribute
- SELECT: Memilih kolom yang akan disalin
- INTO: Menentukan tabel baru
- FROM: Menentukan tabel sumber
- WHERE: Kondisi

## Example

Conain of example of code

###  Membuat tabel cadangan 
Membuat tabel cadangan dengan menyalin semua kolom dan data ke tabel baru
```
SELECT * INTO MahasiswaBackup
FROM Mahasiswa;
```
### Membuat salinan cadangan di database lain
Membaut salinan cadangan tabel "Mahasiswa" di database lain ('Backup.mdb')
```
SELECT * INTO MahasiswaBackup2026 IN 'Backup.mdb'
FROM Mahasiswa;
```
###  Menyalin beberapa kolom
Menyalin beberapa kolom dari tabel "Mahasiswa" ke tabel baru
```
SELECT Cinderella, Belle INTO MahasiswaAkhir
FROM Mahasiswa;
```
###  Menyalin mahasiswa prodi Ilmu Perpustakaan ke tabel baru
Hanya menyalin mahasiswa prodi Ilmu perpustakaan yang ada di tabel "Mahasiswa" ke dalam tabel baru
```
SELECT * INTO IlmuPerpustakaan_Mahasiswa
FROM Mahasiswa
WHERE Prodi = 'Ilmu Perpustakaan';
```
###  Menyalin data lebih dari satu
Menyalin data lebih dari satu tabel ke dalam tabel baru
```
SELECT Mahasiswa.NamaMahasiswa, NIM.NomorNIM INTO MahasiswaNIM
FROM Mahasiswa
LEFT JOIN NIM ON Mahasiswa.MahasiswaNIM = NIM.MahasiswaNIM;
```

## Security and Privacy

Contain of information about security and privacy

## Technical Summary
SELECT INTO bekerja dengan menggabungkan dua operasi dalam satu perintah. Seperti menyusun struktur tabel baru dari metadata kueri, lalu langsung menyisipkan (insert) baris datanya tanpa menampilkan hasil ke layar pengguna.


## Spesifications

Contain of information about technology spesification

## Compability

Contain of compability of subject to another technology, using table for this kind of informtion.

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1
- ref 2


