---
Date:  2026-12-24T20:00:00+07:00 
Title: "SQL Select dan Select Distinct"
Group: "SQL"  
Sorts:  4
Terms: "Query Language" 
Owner: Aulia Hersyafira Harahap
Description: "Penjelasan singkat mengenai SQL Select dan SQL Select Distinct."
---

## General
*Structured Query Language* (SQL) ialah bahasa pemrograman yang digunakan untuk mengelola dan mengambil data yang telah ada dalam sebuah database sesuai dengan apa yang dibutuhkan oleh programmer. SQL Select adalah salah satu fungsi perintah (SELECT) untuk mengambil data dari tabel yang terdapat pada database. SQL Select Distinct adalah fungsi perintah (SELECT DISTINCT) untuk mengambil satu representasi unik dari nilai ganda, sehingga yang ditampilkan pada hasil hanya satu nilai. Dalam SQL Select Distinct terdapat fungsi COUNT(DISTINCT Column) yang digunakan untuk menghitung ada berapa representasi unik dalam data dan tabel pada database. Dapat disimpulkan bahwa perbedaan dari SQL Select dan SQL Select Distinct dapat terlihat melalui data hasil yang ditampilkan. Pada SQL Select semua nilai pada data yang memiliki duplikat atau ganda akan tetap ditampilkan tanpa terkecuali, sedangkan SQL Select Distinct hanya akan menampilkan 1 nilai tanpa nilai yang sama atau ganda. 

## Attribute
SELECT: mengambil data dari database

SELECT DISTINCT: mengambil data dengan representasi unik

FROM: sumber data yang akan diambil

COUNT: hitung jumlah nilai unik dari database

### **Example:** 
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

## Compability
Kompatibilitas fungsi perintah SELECT dan SELECT DISTINCT dapat di pakai pada database umum. Tetapi penggunaan COUNT(DISTINCT Column) tidak bisa digunakan pada Microsoft Access. Karena Ms. Access tidak mendukung penggunaan perintah tersebut maka terdapat contoh statement untuk penggunaan Count Distinct pada Ms. Access, yaitu: 
SELECT Count(*) AS DistinctCountries 
FROM (SELECT DISTINCT Country FROM Customers);

### **Reference**
[RevoU. (n.d.). *Penggunaan SQL SELECT, fungsi, dan contohnya.*](https://www.revou.co/id/panduan-teknis/sql-select)

[RevoU. (n.d.). *SQL select distinct: Sintaks, cara pakai, dan contoh*](https://www.revou.co/id/panduan-teknis/distinct-sql) 

[W3Schools. (n.d.). *SQL SELECT DISTINCT statement.*](https://www.w3schools.com/sql/sql_distinct.asp)

[W3Schools. (n.d.). *SQL SELECT statement.*](https://www.w3schools.com/sql/sql_select.asp)
