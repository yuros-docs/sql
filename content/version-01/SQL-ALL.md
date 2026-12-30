| | |
|---|---|
| **date** | 2026-12-29 T09:00:00+07:00 |
| **title** | SQL ALL |
| **group** | SQL |
| **sorts** | 40 |
| **terms** | programing |
| **owner** | Muhamad Zulfi Alfa Rhizzi |
| **description** | Penjelasan umum, sintaks, contoh penerapan, keamanan, dan kompatibilitas operator SQL ALL. |

## General
ALL membandingkan satu nilai dengan setiap isi hasil subquery (kueri di dalam kueri). Hasilnya baru dianggap TRUE kalau semua nilai di hasil subquery memenuhi syarat (kalau ANY cukup satu cocok, ALL wajib lolos semuanya). Biasanya dipakai bareng WHERE atau HAVING. Wajib pakai operator pembanding standar (=, <>, !=, >, >=, <, <=).

#### Sintaks Dasar
```
SELECT nama_kolom FROM nama_tabel
WHERE nama_kolom operator ALL (subquery);
```
- SELECT, ini buat nampilin kolom apa yang di mau.
- FROM, from ini maksudnya datanya diambil dari tabel yang mana.
- WHERE, bagian ini buat nyaring data sesuai syaratnya.
- Operator, ini tanda buat ngebandingin kayak: = (sama), <> atau != (tidak sama), > (lebih besar), < (lebih kecil), >= / <= (lebih besar/kecil atau sama).
- ALL, bagian ini semua nilai di daftar wajib cocok atau lolos tanpa terkecuali, jadi kalau ada satu aja yang nggak cocok langsung gagal.
- (subquery), bagian dimana perintah SELECT kecil di dalam kurung yang jalan duluan buat nyiapin daftar pembandingnya.

## Attribute
| Komponen | Jenis | Peran dalam dokumentasi | Keterangan |
|---|----|-----|------|
|nama_kolom|Nilai|Menentukan data mana yang dicek dan ditampilkan|Harus konsisten tipe datanya dengan hasil subquery|
|operator|Tanda Pembanding|Menentukan relasi perbandingan =, <>, !=, >, >=, <, <=|Wajib dipasang sebelum ALL|
|ALL|Kata Kunci|Syarat lolos kalau semua nilai di daftar memenuhi|Lawannya adalah `ANY`|
|Subquery|Perintah SELECT di dalam kurung|Menyiapkan daftar nilai buat dibandingin|Biasanya cuma ngambil satu kolom|

## Example 
Lima contoh penerapan berikut disusun ulang dari skenario Products dan OrderDetails pada materi W3Schools.
### Code snippet 1
```
SELECT ProductName
FROM Products
WHERE ProductID = ALL (
  SELECT ProductID FROM OrderDetails WHERE Quantity = 10
);
```
Contoh 1 ini maksudnya kita mau cari nama produk yang ID-nya sama dengan semua hasil ProductID di OrderDetails yang Quantitynya 10. Di data di atas, hasil subquery ada dua ID (1 dan 3), jadi satu ProductID tidak mungkin sama dengan dua angka berbeda sekaligus krna hasilnya kosong.
### Code snippet 2
```
SELECT ProductName
FROM Products
WHERE Price > ALL (
  SELECT Price FROM Products WHERE ProductID IN (1, 2, 3)
);
```
Contoh2 ini ngebandingkan harga produk dengan semua harga dari ID 1, 2, 3 (18.00, 19.00, 10.00). Biar semuanya lolos, harganya harus lebih besar dari yang paling mahal (19.00), jadi produk seperti Chef Anton Seasoning (22.00) dan Gumbo Mix (21.35) yang muncul.
### Code snippet 3
```
SELECT ProductName
FROM Products
WHERE Price < ALL (
  SELECT Price FROM Products WHERE ProductID IN (1, 2, 3)
);
```
Kebalikannya dari contoh 2, harganya harus lebih kecil dari semua harga di daftar itu, artinya harus di bawah yang paling murah (10.00). Kalau tidak ada yang di bawah 10.00, hasilnya kosong (bukan error).
### Code snippet 4
```
SELECT ProductName
FROM Products
WHERE ProductID <> ALL (
  SELECT ProductID FROM OrderDetails WHERE Quantity = 10
);
```
Contoh 4 ini artinya ProductID harus berbeda dari semua ProductID yang pernah dipesan sebanyak 10. Ini perilaku yang jauh lebih aman buat menyaring daftar dibanding <> ANY, dan cara bacanya mirip NOT IN.
### Code snippet 5
```
SELECT ProductID, SUM(Quantity) AS TotalQty
FROM OrderDetails
GROUP BY ProductID
HAVING SUM(Quantity) >= ALL (
  SELECT SUM(Quantity) FROM OrderDetails GROUP BY ProductID
);
```
Contoh 5 ini pakai having, jadi pemakaian ALL di HAVING itu menyaring kelompok produk yang total pesanannya lebih besar atau sama dengan semua total pesanan tiap produk, singkatnya ini mencari produk dengan total pesanan tertinggi.

## Security and Privacy
- Jangan tempel input user langsung. Harus pakai parameterized query atau prepared statement biar kueri ALL tidak kena SQL injection.
- Batasi izin baca data. jadi kasih hak SELECT seperlunya aja ke tabel yang dipakai biar data sensitif tidak gampang dilihat.
- Hati-hati bocoran dari hasil kosong/beris. Di aplikasi publik, batasi detail pesan error atau respon supaya orang luar tidak gampang nebak isi tabel.

## Technical Summary
- Secara logika x = ALL (S) mirip AND berantai ke seluruh isi S, kalau S kosong predikat ALL bernilai TRUE, berbeda dari ANY yang emang FALSE.
- Untuk angka > ALL (S) praktisnya ngecek lebih besar dari nilai maksimum S, sedangkan kalau < ALL (S) ngecek lebih kecil dari nilai minimum S.
- Kalau di dalam hasil subquery ada NULL, perbandingan = atau <> dengan ALL bisa bikin baris ikut tersaring keluar.
- Indeks pada kolom ProductID, Price, dan Quantity membantu optimizer mempercepat kueri WHERE maupun HAVING.

## Compatibility
| Sistem/Database | Status | Catatan singkat |
|--- |--- |--- |
| MySQL/MariaDB | Tersedia | Mendukung =, <>, >, <, >=, <= bareng ALL di subquery |
| PostgreSQL | Tersedia | Mendukung ALL pada subquery maupun array |
| SQL Server | Tersedia | Mendukung ALL di WHERE dan HAVING |
| Oracle | Tersedia | Perlu kueri di dalam kurung (bukan daftar angka langsung) |
| SQLite | Terbatas | Biasanya diganti IN, EXISTS, atau MIN/MAX |

## Reference
W3Schools. (n.d.). *SQL ANY and ALL operators*. W3Schools Online Web Tutorials. https://www.w3schools.com/sql/sql_any_all.asp
