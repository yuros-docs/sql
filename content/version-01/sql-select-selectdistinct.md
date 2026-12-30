---
date:  2026-12-24T20:00:00+07:00 
title: "SQL Select dan Select Distinct"
group: "SQL"  
sorts:  4
terms: "Query Language" 
owner: Aulia Hersyafira Harahap
description: "Penjelasan singkat mengenai SQL Select dan SQL Select Distinct."
---

## General
*Structured Query Language* (SQL) ialah bahasa pemrograman yang digunakan untuk mengelola dan mengambil data yang telah ada dalam sebuah database sesuai dengan apa yang dibutuhkan oleh programmer. SQL Select adalah salah satu fungsi perintah (SELECT) untuk mengambil data dari tabel yang terdapat pada database. SQL Select Distinct adalah fungsi perintah (SELECT DISTINCT) untuk mengambil satu representasi unik dari nilai ganda, sehingga yang ditampilkan pada hasil hanya satu nilai. Dalam SQL Select Distinct terdapat fungsi COUNT(DISTINCT Column) yang digunakan untuk menghitung ada berapa representasi unik dalam data dan tabel pada database. Dapat disimpulkan bahwa perbedaan dari SQL Select dan SQL Select Distinct dapat terlihat melalui data hasil yang ditampilkan. Pada SQL Select semua nilai pada data yang memiliki duplikat atau ganda akan tetap ditampilkan tanpa terkecuali, sedangkan SQL Select Distinct hanya akan menampilkan 1 nilai tanpa nilai yang sama atau ganda. 

## Attribute
SELECT: mengambil data dari database

SELECT DISTINCT: mengambil data dengan representasi unik

FROM: sumber data yang akan diambil

COUNT: hitung jumlah nilai unik dari database

## Example
1. Contoh statement yang digunakan untuk mengambil data berupa kolom CustomerName dan kolom City dari database tabel Customers.
 ``` 
 SELECT CustomerName, City
 FROM Customers;
 ```

2. Contoh statement yang digunakan untuk menampilkan seluruh kolom tabel dari database tabel Customers.
```
SELECT * FROM Customers;
```

3. Contoh statement yang digunakan untuk mengambil data tetapi hanya representasi unik pada kolom Country dari database tabel Customers.
```
SELECT DISTINCT Country 
FROM Customers; 
```

4. Contoh statement yang digunakan untuk mengambil data berupa kolom Country dari database tabel Customers.
```
SELECT Country 
FROM Customers; 
```

5. Contoh statement untuk menampilkan jumlah representasi unik pada kolom Country yang dihitung dari database tabel Customers.
```
SELECT COUNT (DISTINCT Country) 
FROM Customers;
```

## Security and Privacy
Fungsi perintah SQL Select digunakan untuk mengambil data dari database, sehingga programmer dapat memilih kolom tertentu saja untuk ditampilkan. Jika kolom tertentu saja yang ditampilkan, maka data lainnya tidak akan ikut terlihat. Hal ini membantu dalam menjaga privasi data yang dimiliki. Perintah SQL Select Distinct hanya akan menghilangkan nilai ganda pada hasil dan tidak berfungsi sebagai pengaman data.

## Technical Summary
Pada penggunaan SQL Select Distinct terdapat sedikit masalah teknis dalam performanya apabila digunakan pada tabel dan jumlah data yang besar. Apabila SQL digunakan pada tabel dan jumlah data yang lebih besar maka SQL perlu memeriksa setiap baris yang terdapat nilai ganda, dan untuk memeriksa itu memerlukan waktu yang lebih lama, serta memakan sumber daya komputasi. Besar dampak performa SQL Select Distinct tergantung dengan seberapa besar datasetnya. 

## Spesifications
Perintah SQL SELECT digunakan untuk mengambil data dari tabel pada database, dengan bentuk penulisan `SELECT nama_kolom FROM nama_tabel;`. Kolom yang dipilih bisa satu atau lebih dan dipisahkan dengan tanda koma, sedangkan tanda `*` digunakan untuk memilih semua kolom. SELECT DISTINCT ditulis dengan bentuk `SELECT DISTINCT nama_kolom FROM nama_tabel;` untuk menampilkan data yang unik saja. Jika kolom yang dipilih lebih dari satu, keunikan data dinilai dari kombinasi seluruh kolom tersebut. Kedua perintah ini didukung oleh database umum seperti MySQL, PostgreSQL, SQL Server, dan MS Access.

## Compability
|Perintah| database umum | Microsoft Acces | Keterangan |
|---|---|---|---|
| SELECT | didukung | didukung| mengambil data dari tabel |
| SELECT DISTINCT | didukung | didukung | mengambil data unik (tanpa duplikat)|
| COUNT (DISTINCT Column) | didukung | tidak didukung | menghitung jumlah data unik |

## Reference
[RevoU. (n.d.). *Penggunaan SQL SELECT, fungsi, dan contohnya.*](https://www.revou.co/id/panduan-teknis/sql-select)

[RevoU. (n.d.). *SQL select distinct: Sintaks, cara pakai, dan contoh*](https://www.revou.co/id/panduan-teknis/distinct-sql) 

[W3Schools. (n.d.). *SQL SELECT DISTINCT statement.*](https://www.w3schools.com/sql/sql_distinct.asp)

[W3Schools. (n.d.). *SQL SELECT statement.*](https://www.w3schools.com/sql/sql_select.asp)
