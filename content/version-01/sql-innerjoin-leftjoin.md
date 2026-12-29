**date: 2026-12-25**

**title: "SQL INNER JOIN dan LEFT JOIN"**

**group: "SQL"**

**sorts: 1**

**terms: "programing"**

**owner: Puja Rahma Andini**

description: "Pengertian, sintaks dan 5 contoh kueri SQL INNER JOIN dan SQL LEFT JOIN."
---

## General
INNER JOIN hanya menampilkan baris yang memiliki nilai yang cocok di kedua tabel, kalau data di table 1 tidak ada di table 2 maka baris tersebut tidak akan ditampilkan. berikut sintaks INNER JOIN: 
SELECT column_name (s)
FROM table1
INNER JOIN table2
ON table1.column_name = table2.column_name;
Catatan:sertakan nama tabel di depan nama kolom saat menentukan kolom dalam penggabungan SQL, karena akan terjadi error ketika ada nama kolom yang sama dipanggil di kedua tabel. 
Join or Inner Join merupakan tipe join default yang sama dalam SQL.

LEFT JOIN menampilkan semua baris dari tabel kiri (tabel 1), dan hanya baris yang cocok dari tabel kanan (tabel 2). Jika tidak ada kecocokan di tabel sebelah kanan, maka hasil untuk kolom dari sebelah kanan tetap ditampilkan tapi akan bernilai NULL. Berikut sintaks LEFT JOIN:
SELECT column_name (s)
FROM table1
LEFT JOIN table2
ON table1.column_name = table2.column_name;
Catatan: Left Join dan Left Outer Join memiliki arti yang sama, kata kunci Outer bersifat opsional.
Klausa Where untuk memfilter nilai NULL pada tabel sebelah kanan, Where dipakai untuk mencari baris tabel kiri yang tidak ada kecocokan dari tabel kanan.

## Attribute
Topik: SQL INNER JOIN dan LEFT JOIN
Tabel data acuan:
Tabel anggota			Tabel peminjaman
|AnggotaID | Nama|		| PinjamanID | AnggotaID | Judul Buku|
|1| Andini |			|101| 2 | ilmu ekonomi |
|2| Rahma |			|102| 3 | Ilmu Sosial |
|3| Puja |			|103| 5 | ilmu agama |

## Example
### contoh 1 Inner Join dengan menuliskan nama tabel.
SELECT Anggota.Nama, Peminjaman.JudulBuku
FROM Anggota
INNER JOIN Peminjaman ON Anggota.AnggotaID = Peminjaman.AnggotaID;  
###  contoh 2 Inner Join tanpa nama tabel.
SELECT Nama, JudulBuku
FROM Anggota
INNER JOIN Peminjaman ON Anggota.AnggotaID = Peminajaman.AnggotaID;
###  Contoh 3: Inner Join dengan kata kunci JOIN buka INNER JOIN
SELECT Anggota.Nama, Peminjaman.JudulBuku
FROM Anggota
JOIN Peminjaman ON Anggota.AnggotaID = Peminajaman.AnggotaID;
###  Contoh 4: Left Join dasar
SELECT Anggota.Nama, Peminjaman.JudulBuku
FROM Anggota
LEFT JOIN Peminjaman ON Anggota.AnggotaID = Peminajaman.AnggotaID;
###  Contoh 5: Left Join + Where
SELECT Anggota.Nama, Peminjaman.JudulBuku
FROM Anggota
LEFT JOIN Peminjaman ON Anggota.AnggotaID = Peminajaman.AnggotaID WHERE Peminjaman.AnggotaID IS NULL;
## Security and Privacy
tidak ada dampak keamanan dan privasi karena data yang dipakai hanya sebagai contoh Latihan. Namun pada database sungguhan, penggabungan JOIN tanpa pembatasan kolom (seperti SELECT *) dapat mengekspos riwayat peminjaman atau identitas sensitif anggota ke peran yang tidak berwenang, sedangkan pemakaian LEFT JOIN dengan kondisi IS NULL perlu dijaga agar tidak memicu salah baca status akses atau inference data saat query terbuka ke user.
## Technical Summary
eksekusi INNER JOIN dan LEFT JOIN bergantung pada kecocokan kunci di klausa ON serta urutan evaluasi filter (ON saat penggabungan vs WHERE setelah hasil gabungan )
## Spesifications
mengacu pada kueri baca standar SQL (SELECT, FROM, INNER JOIN, LEFT JOIN, ON, WHERE, dan IS NULL) pada relasi nerkolom kunci penghubung tanpa ekstensi vendor khusus. 
## Compability
sintaks INNER JOIN, JOIN, LEFT JOIN dan filter IS NULL ini kompatibel penuh di RDBMS relasional umum seperti MySQL. penyesuaian biasanya hanya diperlakukan paada aturan identifier ber-spasi (seperti judul buku vs JudulBuku) atau pengaturan collation saat membandingkan teks.
## Reference
list of reference for documentation compilation, Use APA Style of citation
- W3Schools. (n.d.). SQL INNER JOIN. W3Schools.
- W3Schools. (n.d.). SQL LEFT JOIN. W3Schools.
