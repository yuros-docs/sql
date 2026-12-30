---
date: 2026-12-27T09:00:00+07:00
title: "SQL Group by dan SQL Having"
group: "SQL"
sorts: 36 & 37
terms: "query language"
owner: Refa Medina
description: "Dokumentasi 5 Contoh SQL Group by dan SQL Having"
---

## General
SQL GROUP BY digunakan untuk mengelompokkan baris data yang memiliki nilai sama ke dalam kelompok tertentu. Perintah ini biasanya digunakan bersama fungsi agregat seperti COUNT(), SUM(), AVG(), MAX(), dan MIN().

SQL HAVING digunakan untuk menyaring hasil pengelompokan berdasarkan kondisi tertentu, terutama kondisi yang menggunakan fungsi agregat.


## Attribute
GROUP BY: Mengelompokkan data berdasarkan kolom tertentu.    
HAVING: Menyaring hasil pengelompokan berdasarkan kondisi. 
COUNT(): Menghitung jumlah data dalam kelompok.             
SUM(): Menghitung total nilai dalam kelompok.             
AVG(): Menghitung nilai rata-rata.                        
MAX(): Menentukan nilai terbesar.                         
MIN(): Menentukan nilai terkecil.                         
WHERE: Menyaring baris data sebelum proses pengelompokan. 
ORDER BY: Mengurutkan hasil query.


## Example



###   Contoh 1: Menghitung Jumlah Mahasiswa Berdasarkan Jurusan
```
SELECT jurusan, COUNT(*) AS jumlah_mahasiswa

FROM mahasiswa

GROUP BY jurusan;
```

###  Contoh 2: Menghitung Total Nilai Berdasarkan Jurusan
```
SELECT jurusan, SUM(nilai) AS total_nilai

FROM mahasiswa

GROUP BY jurusan;
```

###  Contoh 3: Menghitung Rata-Rata Nilai Berdasarkan Jurusan
```
SELECT jurusan, AVG(nilai) AS rata_rata

FROM mahasiswa

GROUP BY jurusan;
```

###  Contoh 4: Menampilkan Nilai Tertinggi Berdasarkan Jurusan
```
SELECT jurusan, MAX(nilai) AS

nilai_tertinggi

FROM mahasiswa

GROUP BY jurusan

HAVING MAX(nilai) >= 90;
```

###  Contoh 5: Menampilkan Rata-Rata Nilai Mahasiswa Angkatan 2026
```
SELECT jurusan, AVG(nilai) AS rata_rata

FROM mahasiswa

WHERE angkatan = 2026

GROUP BY jurusan

HAVING AVG(nilai) > 85;
```

## Security and Privacy
Akses terhadap tabel dan kolom tetap harus dibatasi sesuai kebutuhan pengguna. Dan pembatasan hak akses terhadap database tetap diperlukan.


## Technical Summary
GROUP BY membantu proses pengolahan dan analisis data dengan mengelompokkan baris berdasarkan nilai yang sama.

HAVING membantu menyaring hasil pengelompokan data berdasarkan kondisi tertentu.


## Spesifications
Klausa SQL GROUP BY dan SQL HAVING digunakan dalam pengelompokan dan penyaringan data pada sistem manajemen basis data (DBMS).


## Compability
| Platform | Keterangan Singkat |
|---|---|
| MySQL | Database open-source untuk aplikasi web. |
| SQL Server | Database buatan Microsoft. |
| PostgreSQL | Database open-source yang fleksibel. |
| Oracle | Database untuk perusahaan berskala besar. |


## Reference
W3Schools. (n.d.). SQL GROUP BY statement. https://www.w3schools.com/sql/sql_groupby.asp 

W3Schools. (n.d.). SQL HAVING clause. https://www.w3schools.com/sql/sql_having.asp
