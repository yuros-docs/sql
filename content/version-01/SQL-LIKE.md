---
date: 2026-12-27T16:45:00+07:00
title: "SQL LIKE"
group: "SQL"
sorts: 22
terms: "programing, SQL, SQL LIKE"
owner: Habil Aditya Darmawan
description: "Dokumentasi mengenai penjelasan SQL LIKE dalam SQL"
---

## General
Operator `LIKE` digunakan dalam klausa `WHERE` untuk mencari pola tertentu pada sebuah kolom, misalnya nama pelanggan yang diawali huruf tertentu. Operator ini sering dipakai bersama wildcard:
- Persen `%` mewakili nol, satu, atau banyak karakter.
- Garis bawah `_` mewakili satu karakter.

Bentuk umum syntax:

```
SELECT kolom1, kolom2, ...
FROM nama_tabel
WHERE kolomN LIKE pola;
```

## Attribute
`LIKE` berfungsi mencari data berdasarkan pola karakter pada kolom tabel.

Data contoh: tabel `Pelanggan` (sebagian).

| IDPelanggan | NamaPelanggan | NamaKontak | Alamat | Kota | KodePos | Negara |
|---|---|---|---|---|---|---|
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Jerman |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | Meksiko DF | 05021 | Meksiko |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | Meksiko DF | 05023 | Meksiko |
| 4 | Around The Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Swedia |

Hasil contoh dihitung dari lima baris di atas, dengan anggapan pencarian tidak membedakan huruf besar dan kecil.

## Example

### Contoh 1: Nama diawali huruf "a"

```
SELECT * FROM Pelanggan
WHERE NamaPelanggan LIKE 'a%';
```

Hasil: ID 1, 2, 3, 4.

### Contoh 2: Kota mengandung "on"

```
SELECT * FROM Pelanggan
WHERE Kota LIKE '%on%';
```

Hasil: ID 4.

### Contoh 3: Nama diakhiri huruf "a"

```
SELECT * FROM Pelanggan
WHERE NamaPelanggan LIKE '%a';
```

Hasil: ID 3.

### Contoh 4: Nama mengandung "or"

```
SELECT * FROM Pelanggan
WHERE NamaPelanggan LIKE '%or%';
```

Hasil: ID 3, 4.

### Contoh 5: Kecocokan tepat tanpa wildcard

```
SELECT * FROM Pelanggan
WHERE Negara LIKE 'Jerman';
```

Hasil: ID 1.

## Security and Privacy
Dokumentasi sumber tidak menjelaskan dampak khusus terhadap keamanan maupun privasi data.

## Technical Summary
`LIKE` digunakan di dalam klausa `WHERE` untuk mencocokkan data dengan pola. Tanpa wildcard, teks harus cocok dengan tepat.

## Specifications
Tidak ada spesifikasi khusus yang diberikan oleh sumber.

## Compatibility

| Database | Kompatibilitas | Keterangan |
|----|----|----|
| MySQL | Didukung | Umumnya tidak membedakan huruf besar dan kecil, tergantung collation. |
| PostgreSQL | Didukung | `LIKE` membedakan huruf besar dan kecil. Gunakan `ILIKE` agar tidak membedakan. |
| SQL Server | Didukung | Kepekaan huruf bergantung pada collation. |
| Oracle | Didukung | `LIKE` secara bawaan membedakan huruf besar dan kecil. |
| SQLite | Didukung | Secara bawaan tidak membedakan huruf besar dan kecil untuk karakter ASCII. |

## Reference
- W3Schools. (n.d.). *SQL LIKE operator*. https://www.w3schools.com/sql/sql_like.asp
