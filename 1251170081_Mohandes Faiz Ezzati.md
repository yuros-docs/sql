---
Date: 2026-12-28
Title: "SQL Operators (IN and BETWEEN)"
Group: "SQL"
Sorts: 11
Terms: "Programing"
Owner: Mohandes Faiz Ezzati
Description: "Dokumentasi penggunaan operator pemfilteran data pada SQL meliputi operator IN, NOT IN, BETWEEN, dan NOT BETWEEN untuk menyaring baris berdasarkan daftar nilai maupun rentang tertentu."
---

## General

Operator `IN` dan `BETWEEN` dalam bahasa kueri SQL digunakan bersama klausa `WHERE` untuk mempermudah penyaringan data berdasarkan kriteria tertentu. Operator `IN` memungkinkan pencocokan nilai kolom terhadap sekumpulan nilai spesifik sebagai pengganti penggunaan banyak operator `OR`, sedangkan operator `BETWEEN` digunakan untuk memilih data yang berada di dalam rentang nilai awal dan akhir secara inklusif (baik berupa angka, teks, maupun tanggal).

## Attribute

Beberapa operator dan klausa utama dalam penyaringan data SQL ini meliputi:<br>
• `IN`: Menentukan beberapa nilai yang cocok dalam klausa `WHERE` sebagai bentuk ringkas dari kondisi `OR` yang berulang <br>
• `NOT IN`: Mengecualikan baris data yang nilainya cocok dengan salah satu nilai di dalam daftar yang ditentukan.<br>
• `BETWEEN`: Memilih nilai dalam rentang tertentu secara inklusif (nilai batas awal dan nilai batas akhir ikut disertakan dalam hasil).<br>
• `NOT BETWEEN`: Menampilkan baris data yang nilainya berada di luar rentang batas awal dan akhir yang ditentukan.<br>
• `AND`: Operator logika yang wajib digunakan bersama `BETWEEN` untuk memisahkan batas nilai awal dan batas nilai akhir.<br>

## Example

Conain of example of code

### Contoh 1

![SQL 1](https://github.com/fais-lib/remed-algo/blob/main/sql/images/sql1.png)

### Contoh 2
![SQL 2](https://github.com/fais-lib/remed-algo/blob/main/sql/images/sql2.png)

### Contoh 3
![SQL 3](https://github.com/fais-lib/remed-algo/blob/main/sql/images/sql3.png)

### Contoh 4
![SQL 4](https://github.com/fais-lib/remed-algo/blob/main/sql/images/sql4.png)

### Contoh 5
![SQL 5](https://github.com/fais-lib/remed-algo/blob/main/sql/images/sql5.png)

## Compability

| Operator SQL | Standar ANSI SQL | MySQL / MariaDB | PostgreSQL | SQL Server | SQLite |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `IN` | Didukung Penuh | Didukung | Didukung | Didukung | Didukung |
| `NOT IN` | Didukung Penuh | Didukung | Didukung | Didukung | Didukung |
| `BETWEEN` | Didukung Penuh | Didukung | Didukung | Didukung | Didukung |
| `NOT BETWEEN` | Didukung Penuh | Didukung | Didukung | Didukung | Didukung |

## Reference

• Refsnes Data. (2026). SQL IN and SQL BETWEEN Operators. W3Schools. w3schools.com<br>
