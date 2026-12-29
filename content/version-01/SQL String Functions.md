---
date: 2026-12-24T09:00:00+07:00
title: SQL Server Functions (String Functions)
group: SQL
sorts: 74
terms: "programing"
owner: Fakhrul Rozi Armadani
description: "Rangkuman lengkap SQL String Functions dalam bahasa Indonesia berdasarkan referensi W3Schools, mencakup pengenalan String Functions, daftar fungsi dan Parameternya, serta 5 contoh kode dari bahasa pemograman SQL terutama pada String Functions"
---

## General
Fungsi string adalah fungsi bawaan SQL untuk mengolah, memanipulasi, membersihkan, dan mengekstrak data berbentuk teks, seperti digunakan untuk mengukur panjang, mengubah huruf besar atau kecil, mencari dan mengganti substring, menghilangkan spasi, memisahkan dan menggabungkan, serta memformat output. Fungsi ini sering muncul pada saat pembersihan data, penguraian teks semi-terstruktur, dan pembuatan laporan yang mudah dibaca oleh manusia.

## Attribute
Dalam SQL Server String Functions terdapat beberapa functions, diantaranya:
---
| Functions | Description | Parameter | Description |
| --------- | ----------| ------------| ------------|
| ASCII | Mengembalikan nilai ASCII untuk karakter | character | Wajib. Karakter yang nilai ASCII-nya akan dikembalikan. Jika lebih dari satu karakter dimasukkan, hanya nilai untuk karakter pertama yang akan dikembalikan|
| CHAR| Mengembalikan karakter berdasarkan kode ASCII | code | Wajib. Kode angka ASCII untuk mengembalikan karakter untuk|
| CHARINDEX| Mengembalikan posisi substring dalam suatu string| substring <br> string <br> start| (substring) Wajib. Substring yang akan dicari untuk <br> (string) Wajib diisi. String yang akan dicari <br> (start) Opsional. Posisi tempat pencarian akan dimulai (jika Anda tidak ingin memulainya dari awal string). Posisi pertama dalam string adalah 1|
|CONCAT|Menggabungkan dua string atau lebih| string1, string2, string_n| Wajib. String yang akan digabungkan|
|Concat with +|Menggabungkan dua string atau lebih| string1 + string2 + string_n|Wajib. String yang akan digabungkan|
|CONCAT_WS| Menggabungkan dua string atau lebih dengan pemisah| separator <br> string1, string2, string_n| Diperlukan. Pemisah yang akan digunakan <br> Wajib. String yang akan digabungkan| 
|DATALENGTH|Mengembalikan jumlah byte yang digunakan untuk merepresentasikan suatu ekspresi|expression|Required. The data type to return the length for. If expression is NULL, it returns NULL|
|DIFFERENCE|Membandingkan dua nilai SOUNDEX, lalu mengembalikan nilai bilangan bulat|expression, expression|Wajib. Dua ekspresi yang akan dibandingkan. Bisa berupa konstanta, variabel, atau kolom|
|FORMAT|Memformat nilai dengan format yang ditentukan|value <br> format <br> culture|Wajib diisi. Nilai yang akan diformat <br> Wajib. Pola format <br> Optional. Specifies a culture (from SQL Server 2017)|
|LEFT|Mengambil sejumlah karakter dari suatu string (dimulai dari kiri)|string <br> number_of_chars|Wajib. String yang akan diekstrak dari <br> Wajib. Jumlah karakter yang akan diambil. Jika jumlah tersebut melebihi jumlah karakter dalam string, maka string tersebut akan dikembalikan|
|LEN|Mengembalikan length suatu string|string|Required. The string to return the length for. If string is NULL, it returns NULL|
|LOWER|Mengubah string menjadi huruf kecil|text|Wajib. String yang akan dikonversi|
|LTRIM|Menghapus spasi di awal string|string|Wajib. String yang akan dihilangkan spasi di bagian depannya|
|NCHAR|Mengembalikan karakter Unicode berdasarkan kode angka|number_code|Wajib. Kode angka dalam standar Unicode untuk mengembalikan karakter tersebut|
|PATINDEX|Mengembalikan posisi suatu pola dalam sebuah string|%pattern% <br> string|(%pattern%) Wajib. Pola yang akan dicari. Pola ini HARUS diapit oleh karakter %. Karakter pengganti (wildcard) lain juga dapat digunakan dalam pola tersebut, seperti: % - Mencocokkan rangkaian karakter apa pun dengan panjang berapa pun (termasuk panjang 0), _ - Mencocokkan satu karakter tunggal, [] - Mencocokkan karakter apa pun yang ada di dalam tanda kurung, contoh: [xyz], [^] - Mencocokkan karakter apa pun yang tidak ada di dalam tanda kurung, contoh: [^xyz] <br> (string) Wajib diisi. String yang akan dicari|
|QUOTENAME|Mengembalikan string Unicode dengan penambahan pembatas agar string tersebut menjadi pengidentifikasi yang dibatasi (delimited identifier) ​​yang sah untuk SQL Server|string <br> quote_char| (string) Wajib. Deretan data karakter Unicode. Dibatasi hingga 128 karakter <br> (quote_char) Opsional. String satu karakter yang digunakan sebagai pembatas (delimiter). Karakter ini bisa berupa tanda kutip tunggal ( ' ), kurung siku ( [] ), tanda kutip ganda ( " ), tanda kurung ( () ), tanda lebih besar dari atau lebih kecil dari ( >< ), kurung kurawal ( {} ), atau tanda backtick ( ` ). Jika `quote_char` tidak ditentukan, maka kurung siku akan digunakan|
|REPLACE|Mengganti semua kemunculan substring di dalam suatu string dengan substring baru|string <br> old_string <br> new_string|Wajib. String asli <br> Wajib. String yang akan diganti <br> Wajib. String pengganti yang baru|
|REPLICATE|Mengulang suatu string sebanyak jumlah tertentu|string <br> integer|Wajib. String yang akan diulang <br> Wajib. Jumlah pengulangan string tersebut|
|REVERSE|Membalikkan urutan karakter dalam sebuah string|string|Wajib. String yang urutan karakternya akan dibalik|
|RIGHT|Mengambil sejumlah karakter dari suatu string (dimulai dari kanan)|string <br> number_of_chars| (string) Wajib. String yang akan diekstrak <br> (number_of_chars) Wajib. Jumlah karakter yang akan diambil dari sisi kanan. Jika jumlah tersebut melebihi jumlah karakter dalam string, maka seluruh string akan dikembalikan|
|RTRIM|Menghapus spasi di akhir string|string|Wajib. String yang akan dihilangkan spasi di bagian akhirnya|
|SOUNDEX|Mengembalikan kode fonetik empat karakter untuk mengevaluasi kemiripan bunyi dua string|expression|Wajib. Ekspresi string yang akan dievaluasi untuk menghasilkan kode fonetik SOUNDEX|
|SPACE|Mengembalikan string berisi sejumlah karakter spasi|number|Wajib. Jumlah karakter spasi yang akan dikembalikan. Jika bernilai negatif, akan mengembalikan NULL|
|STR|Mengembalikan representasi string dari sebuah nilai angka|number <br> length <br> decimals|(number) Wajib. Angka yang akan dikonversi menjadi string <br> (length) Opsional. Panjang total string yang dikembalikan (termasuk titik desimal, tanda, digit, dan spasi). Nilai default-nya adalah 10 <br> (decimals) Opsional. Jumlah angka di sebelah kanan titik desimal. Nilai default-nya adalah 0 (maksimal 16)|
|STUFF|Menghapus bagian dari string lalu menyisipkan string lain mulai dari posisi tertentu|string <br> start <br> length <br> new_string|(string) Wajib. String yang akan dimodifikasi <br> (start) Wajib. Posisi awal di dalam string untuk mulai menghapus karakter (posisi pertama adalah 1) <br> (length) Wajib. Jumlah karakter yang akan dihapus dari string <br> (new_string) Wajib. String baru yang akan disisipkan ke dalam string pada posisi start|
|SUBSTRING|Mengekstrak sejumlah karakter dari sebuah string|string <br> start <br> length|string) Wajib. String yang akan diekstrak <br> (start) Wajib. Posisi awal ekstraksi. Posisi pertama dalam string adalah 1 <br> (length) Wajib. Jumlah karakter yang akan diekstrak (harus bernilai positif)|
|TRANSLATE|Mengembalikan string setelah beberapa karakter tertentu diganti dengan karakter lain secara berpasangan dalam satu pemanggilan|string <br> characters <br> translations|(string) Wajib. String asli yang akan dimodifikasi <br> (characters) Wajib. Daftar karakter yang akan diganti <br> (translations) Wajib. Karakter pengganti yang posisinya berpadanan satu per satu dengan characters (panjangnya harus sama dengan characters, jika tidak akan menghasilkan error)|
|TRIM|Menghapus karakter spasi atau karakter tertentu lainnya dari awal dan akhir string|characters <br> string|(characters) Opsional. Karakter yang akan dihapus dari string (ditulis sebelum kata kunci FROM, yaitu TRIM(characters FROM string)). Jika dihilangkan, spasi akan dihapus <br> (string) Wajib. String yang akan dibersihkan di bagian awal dan akhirnya|
|UNICODE|Mengembalikan nilai kode bilangan bulat Unicode untuk karakter pertama dalam ekspresi|character_expression|Wajib. Ekspresi karakter/string yang nilai kode Unicode-nya akan dikembalikan. Jika lebih dari satu karakter dimasukkan, hanya nilai untuk karakter pertama yang akan dikembalikan|
|UPPER|Mengubah string menjadi huruf besar|text|Wajib. String yang akan dikonversi|

## Example

Berikut ini adalah beberapa penerapan contoh dari cakupan fungsi string dalam SQL server functions

###  code snipet 1 (CONCAT, CONCAT_WS, CONCAT with +, TRIM)
```
SELECT
      CONCAT('Budi', ' ', 'Santoso');                            //Hasil: "Budi Santoso"
      CONCAT_WS(' - ', 'SQL Server', '2022', NULL, 'Aktif');     //Hasil: "SQL Server - 2022 - Aktif"
      'SQL' + ' is' + ' happy!';                                 //Hasil: "SQL is happy!
       TRIM('    Belajar SQL!     ') AS HasilTrim                //Hasil: "Belajar SQL!"
```
      
###  code snipet 2 (LEFT, RIGHT, SUBSTRING)
```
SELECT
      LEFT('SQL Server', 3) AS TigaHurufKiri          //Hasil: "SQL"       
      RIGHT('SQL Server', 6) AS EnamHurufKanan        //Hasil: "Server"
      SUBSTRING('SQL Server', 5, 6) AS AmbilTengah    //Hasil: "Server" (mulai karakter ke-5, panjang 6)
```

###  code snipet 3 (UPPER, LOWER)
```
SELECT
      UPPER('jakarta') AS HurufBesar       // Hasil: "JAKARTA"                            
      LOWER('INDONESIA') AS HurufKecil     // Hasil: "indonesia"
```

###  code snipet 4 (ASCII, CHAR)
```
DECLARE @Huruf CHAR(1) = 'A';
DECLARE @Teks VARCHAR(50) = 'Baris 1' + CHAR(13) + CHAR(10) + 'Baris 2';

SELECT
    ASCII(@Huruf) AS KodeHuruf,                   //Hasil: 65
    CHAR(ASCII(@Huruf) + 1) AS HurufBerikutnya,   //Hasil: 'B' (kode 66)
    CHAR(ASCII(@Huruf) + 32) AS VersiHurufKecil,  //Hasil: 'a' (kode 97)
    @Teks AS TeksDuaBaris;                        -- Hasil: teks 2 baris (CRLF)
```

###  code snipet 5 (REPLACE, REPLICATE)
```
DECLARE @NoTelp VARCHAR(20) = '0812-3456-7890';
DECLARE @NoBersih VARCHAR(20) = REPLACE(@NoTelp, '-', '');
DECLARE @ID INT = 42;

SELECT
    @NoBersih AS TanpaTandaHubung,                                                          //Hasil: '081234567890'
    REPLICATE('*', LEN(@NoBersih) - 4) + RIGHT(@NoBersih, 4) AS MaskingTelp,                //Hasil: '********7890'
    REPLICATE('0', 5 - LEN(CAST(@ID AS VARCHAR(5)))) + CAST(@ID AS VARCHAR(5)) AS KodeID;   //Hasil: '00042'
```

## Security and Privacy
1. Risiko SQL Injection pada Dynamic SQL: Menggabungkan input pengguna secara langsung ke dalam string perintah SQL dinamis menggunakan operator +, CONCAT(), CONCAT_WS(), STUFF(), atau REPLACE() membuka celah SQL injection. Untuk nilai data, selalu gunakan parameterized queries atau sp_executesql daripada penggabungan string.
2. Perlindungan Privasi melalui Penyamaran Data (Data Masking): Fungsi REPLICATE(), LEFT(), RIGHT(), STUFF(), dan REPLACE() dapat dipakai pada view atau lapisan pelaporan untuk menutupi sebagian informasi pribadi sensitif (seperti nomor telepon pada contoh code snipet 5, nomor kartu, atau alamat email) guna mendukung prinsip minimisasi data.
3. Risiko Beban Sumber Daya (Denial of Service): Memanggil REPLICATE() atau SPACE() dengan nilai pengulangan sangat besar dari input yang tidak dibatasi dapat menguras memori server, sementara penggunaan pola wildcard PATINDEX() pada kolom teks berukuran besar dapat meningkatkan beban CPU secara signifikan.

## Technical Summary
1. Perilaku Nilai NULL: Pada pengaturan default (CONCAT_NULL_YIELDS_NULL aktif), operator + mengembalikan NULL jika salah satu operand bernilai NULL. Sebaliknya, CONCAT() memperlakukan NULL sebagai string kosong dan CONCAT_WS() mengabaikan argumen bernilai NULL.
2. Pasangan Non-Unicode dan Unicode: Fungsi ASCII() dan CHAR() menangani kode karakter 1-byte (ASCII/halaman kode standar), sedangkan UNICODE() dan NCHAR() menangani kode karakter Unicode untuk simbol dan aksara non-Latin.
3. erbedaan LEN() dan DATALENGTH(): LEN() menghitung jumlah karakter tanpa menyertakan spasi di akhir (trailing spaces), sedangkan DATALENGTH() menghitung ukuran penyimpanan aktual dalam satuan byte termasuk trailing spaces (misalnya 2 byte per unit UTF-16 pada tipe nchar/nvarchar)

## Spesifications
1. Tipe Data Input yang Didukung: char, varchar, varchar(max), nchar, nvarchar, nvarchar(max) (fungsi CONCAT(), FORMAT(), dan STR() juga menerima konversi implisit dari tipe numerik atau tanggal/waktu; DATALENGTH() menerima ekspresi bertipe data apa pun).
2. Batas ASCII() dan CHAR(): CHAR() menerima kode bilangan bulat 0–255 untuk karakter 1-byte (nilai di luar rentang tersebut mengembalikan NULL).
3. Batas QUOTENAME(): Input bertipe Unicode (sysname) maksimal 128 karakter; tipe kembalian nvarchar(258).
4. Spesifikasi SOUNDEX() dan DIFFERENCE(): SOUNDEX() selalu menghasilkan kode fonetik 4 karakter (varchar(4)); DIFFERENCE() mengembalikan bilangan bulat 0 hingga 4 (4 berarti paling mirip).
5. Nilai Default STR(): Parameter length bernilai default 10 dan decimals bernilai default 0 (maksimal 16 angka di belakang koma).

## Compability
Kompatibilitas ketersediaan fungsi berdasarkan versi Microsoft SQL Server:
|Versi SQL Server|Dukungan Fungsi String|
|----------------|----------------------|
|SQL Server 2008 / sebelumnya|Mendukung fungsi klasik (ASCII, CHAR, CHARINDEX, DATALENGTH, DIFFERENCE, LEFT, LEN, LOWER, LTRIM, NCHAR, PATINDEX, QUOTENAME, REPLACE, REPLICATE, REVERSE, RIGHT, RTRIM, SOUNDEX, SPACE, STR, STUFF, SUBSTRING, UNICODE, UPPER, dan operator +).|
|SQL Server 2012 – 2016|Menambahkan CONCAT() dan FORMAT() (beserta parameter opsional culture).|
|SQL Server 2017 – 2019|Menambahkan CONCAT_WS(), TRIM(), dan TRANSLATE().|
|SQL Server 2022+|Memperluas LTRIM() dan RTRIM() dengan parameter opsional characters, serta menambahkan opsi LEADING, TRAILING, dan BOTH pada TRIM().|

## Reference
- Microsoft. (n.d.). String functions (Transact-SQL). Microsoft Learn.
- W3Schools. (n.d.). SQL Server functions. https://www.w3schools.com/sql/sql_ref_sqlserver.asp
- MotherDuck. (2026, July). String functions. https://motherduck.com/glossary/string-functions/
- Maulayya, F. R. (2026, December 26). Belajar SQL dasar #14: Alias & fungsi string. SantriKoding. https://santrikoding.com/belajar-sql-dasar-14-alias-fungsi-string





