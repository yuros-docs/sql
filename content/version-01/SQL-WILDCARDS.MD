---
date: 2026-12-27T14:00:00+07:00
title: "SQL WILDCARDS"
group: "SQL"
sorts: 23
terms: "programing, SQL, SQL WILDCARDS"
owner: Habil Aditya Darmawan
description: "Dokumentasi mengenai penjelasan SQL WILDCARDS dalam SQL"
---

## General
Wildcard adalah karakter pengganti untuk satu atau banyak karakter dalam string, biasanya dipakai bersama operator `LIKE`.

| Wildcard | Fungsi |
|---|---|
| `%` | Mewakili nol atau lebih karakter |
| `_` | Mewakili satu karakter |
| `[]` | Mewakili satu karakter apa pun di dalam kurung |
| `^` | Mewakili karakter yang tidak ada di dalam kurung |
| `-` | Mewakili satu karakter dalam rentang tertentu |
| `{}` | Mewakili karakter yang di-escape |

## Attribute
Wildcard `%`, `_`, `[]`, `^`, `-`, dan `{}` digunakan untuk membentuk pola pencarian.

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

### Contoh 1: `_` dan `%`: huruf kedua "r"

```
SELECT * FROM Pelanggan
WHERE NamaPelanggan LIKE '_r%';
```

Hasil: ID 4.

### Contoh 2: `_`: pola kota

```
SELECT * FROM Pelanggan
WHERE Kota LIKE 'L_nd__';
```

Hasil: ID 4.

### Contoh 3: `[]`: diawali b, s, atau p

```
SELECT * FROM Pelanggan
WHERE NamaPelanggan LIKE '[bsp]%';
```

Hasil: ID 5.

### Contoh 4: `^`: tidak diawali "a"

```
SELECT * FROM Pelanggan
WHERE NamaPelanggan LIKE '[^a]%';
```

Hasil: ID 5.

### Contoh 5: `-`: kota diawali a sampai c

```
SELECT * FROM Pelanggan
WHERE Kota LIKE '[a-c]%';
```

Hasil: ID 1.

## Security and Privacy
Dokumentasi sumber tidak menjelaskan dampak khusus terhadap keamanan maupun privasi data.

## Technical Summary
`%` mewakili nol atau lebih karakter, sedangkan `_` mewakili satu karakter. Wildcard dapat digabungkan untuk pola yang lebih spesifik.

## Specifications
Tidak ada spesifikasi khusus yang diberikan oleh sumber.

## Compatibility

| Database | `%` dan `_` | `[]`, `^`, `-` | Keterangan |
|----|----|----|----|
| SQL Server | Didukung | Didukung | Contoh 1 sampai 5 dapat dijalankan. |
| MySQL | Didukung | Tidak didukung pada `LIKE` | Pola kurung dapat diganti dengan regular expression. |
| PostgreSQL | Didukung | Tidak didukung pada `LIKE` | Tersedia `SIMILAR TO` dan regular expression. |
| Oracle | Didukung | Tidak didukung pada `LIKE` | Tersedia `REGEXP_LIKE`. |
| SQLite | Didukung | Tidak didukung pada `LIKE` | Operator `GLOB` mendukung pola kurung. |

## Reference
- W3Schools. (n.d.). *SQL wildcards*. https://www.w3schools.com/sql/sql_wildcards.asp
