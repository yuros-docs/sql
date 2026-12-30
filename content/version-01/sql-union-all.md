---
date: 2026-12-23T09:00:00+07:00
title: "SQL UNION ALL"
group: "SQL"
sorts: 34
terms: "query language"
owner: Shanaya Maudy Ayunda
description: "Dokumentasi operator SQL UNION ALL untuk menggabungkan hasil beberapa perintah SELECT dengan tetap mempertahankan baris duplikat."
---

# SQL UNION ALL

## General

`UNION ALL` adalah operator SQL yang digunakan untuk menggabungkan hasil dari dua atau lebih perintah `SELECT` menjadi satu kumpulan hasil. Berbeda dengan `UNION`, `UNION ALL` tetap menampilkan semua baris, termasuk baris yang memiliki nilai sama atau duplikat.

Bentuk umum penulisan `UNION ALL` adalah:

```sql
SELECT nama_kolom FROM nama_tabel_1
UNION ALL
SELECT nama_kolom FROM nama_tabel_2;
```

Ketika menggunakan `UNION ALL`, setiap perintah `SELECT` harus memenuhi beberapa ketentuan:

1. **Jumlah kolom harus sama.** Setiap perintah `SELECT` harus menghasilkan jumlah kolom yang sama.
2. **Urutan kolom harus sesuai.** Kolom yang digabungkan harus berada pada posisi yang sama.
3. **Tipe data harus kompatibel.** Tipe data pada kolom yang posisinya berpasangan harus dapat digabungkan.

Hasil gabungan dapat diurutkan menggunakan `ORDER BY`. Jika digunakan, `ORDER BY` ditulis setelah seluruh perintah `SELECT` yang digabungkan.

Perbedaan utama `UNION ALL` dengan `UNION` adalah `UNION ALL` mempertahankan baris duplikat, sedangkan `UNION` menghilangkan baris yang sama. Karena tidak menghilangkan duplikat, `UNION ALL` dapat digunakan ketika semua baris dari setiap query perlu ditampilkan.

## Attribute

Informasi pelengkap operator `UNION ALL`:

| Atribut | Keterangan |
| --- | --- |
| Jenis perintah | Operator SQL untuk menggabungkan hasil beberapa `SELECT`. |
| Jumlah query | Dapat menggabungkan dua atau lebih perintah `SELECT`. |
| Jumlah kolom | Harus sama pada setiap perintah `SELECT`. |
| Urutan kolom | Harus sesuai pada setiap perintah `SELECT`. |
| Tipe data | Kolom yang digabungkan harus memiliki tipe data yang kompatibel. |
| Baris duplikat | Tetap dipertahankan dan ditampilkan. |
| Pengurutan hasil | Dapat menggunakan `ORDER BY` pada bagian akhir query. |
| Penyaringan data | Dapat digunakan bersama `WHERE` pada masing-masing perintah `SELECT`. |
| Alias | Dapat menggunakan `AS` untuk memberikan nama sementara pada kolom hasil. |

## Example

Contoh berikut menggunakan database `Industri_Buku` dengan dua tabel, yaitu `Penerbit` dan `Distributor`.

### Data tabel Penerbit

| PenerbitID | NamaPenerbit | NamaKontak | Kota | Negara |
| ---: | --- | --- | --- | --- |
| 1 | Pustaka Ilmu | Andi Wijaya | Jakarta | Indonesia |
| 2 | Cahaya Aksara | Sinta Dewi | Bandung | Indonesia |
| 3 | Bintang Literasi | Rudi Hartono | Singapura | Singapura |
| 4 | Nusa Media | Dina Putri | Kuala Lumpur | Malaysia |
| 5 | Pelita Pustaka | Fajar Nugraha | Bangkok | Thailand |

### Data tabel Distributor

| DistributorID | NamaDistributor | NamaKontak | Kota | Negara |
| ---: | --- | --- | --- | --- |
| 1 | Mitra Buku | Budi Santoso | Jakarta | Indonesia |
| 2 | Distribusi Cerdas | Rina Amelia | Kuala Lumpur | Malaysia |
| 3 | Sarana Pustaka | Dedi Kurniawan | Singapura | Singapura |
| 4 | Literasi Mandiri | Maya Sari | Yogyakarta | Indonesia |
| 5 | Karya Distribusi | Rizal Pratama | Bangkok | Thailand |

**Catatan:** Kelima contoh di bawah ini diasumsikan dijalankan secara terpisah menggunakan data awal pada kedua tabel.

### Code 1 Menggabungkan daftar negara tanpa menghapus duplikat

Contoh ini mengambil semua data negara dari tabel `Penerbit` dan `Distributor`. Negara yang sama tetap ditampilkan sesuai jumlah kemunculannya.

**Source code**

```sql
SELECT Negara FROM Penerbit
UNION ALL
SELECT Negara FROM Distributor;
```

**Hasil**

| Negara |
| --- |
| Indonesia |
| Indonesia |
| Singapura |
| Malaysia |
| Thailand |
| Indonesia |
| Malaysia |
| Singapura |
| Indonesia |
| Thailand |

**Penjelasan:** Kedua perintah `SELECT` mengambil kolom `Negara` dari masing-masing tabel. `UNION ALL` menggabungkan seluruh hasil tanpa menghilangkan negara yang sama. Karena itu, Indonesia muncul empat kali, Malaysia dua kali, Singapura dua kali, dan Thailand dua kali.

### Code 2 Menggabungkan daftar kota dan mengurutkannya

Contoh ini menggabungkan seluruh nama kota dari kedua tabel, kemudian mengurutkannya berdasarkan abjad. Nama kota yang sama tetap muncul lebih dari satu kali.

**Source code**

```sql
SELECT Kota FROM Penerbit
UNION ALL
SELECT Kota FROM Distributor
ORDER BY Kota;
```

**Hasil**

| Kota |
| --- |
| Bangkok |
| Bangkok |
| Bandung |
| Jakarta |
| Jakarta |
| Kuala Lumpur |
| Kuala Lumpur |
| Singapura |
| Singapura |
| Yogyakarta |

**Penjelasan:** `UNION ALL` menggabungkan seluruh nama kota dari tabel Penerbit dan Distributor. Nama kota yang sama tetap dipertahankan. `ORDER BY Kota` mengurutkan semua baris hasil berdasarkan nama kota secara alfabetis.

### Code 3 Menggabungkan data dengan WHERE

Contoh ini mengambil nama perusahaan, kota, dan negara dari kedua tabel, tetapi hanya untuk perusahaan yang berada di Indonesia.

**Source code**

```sql
SELECT NamaPenerbit AS NamaPerusahaan, Kota, Negara
FROM Penerbit
WHERE Negara = 'Indonesia'
UNION ALL
SELECT NamaDistributor, Kota, Negara
FROM Distributor
WHERE Negara = 'Indonesia';
```

**Hasil**

| NamaPerusahaan | Kota | Negara |
| --- | --- | --- |
| Pustaka Ilmu | Jakarta | Indonesia |
| Cahaya Aksara | Bandung | Indonesia |
| Mitra Buku | Jakarta | Indonesia |
| Literasi Mandiri | Yogyakarta | Indonesia |

**Penjelasan:** `WHERE Negara = 'Indonesia'` menyaring data pada masing-masing tabel. Setelah itu, `UNION ALL` menggabungkan hasil penyaringan tanpa menghapus baris yang sama jika ada. Pada data contoh ini, terdapat empat perusahaan yang berasal dari Indonesia.

### Code 4  Menggunakan AS (Alias)

Contoh ini menambahkan kolom sementara bernama `Jenis` untuk menunjukkan asal data, yaitu Penerbit atau Distributor.

**Source code**

```sql
SELECT
    'Penerbit' AS Jenis,
    NamaPenerbit AS NamaPerusahaan,
    Kota,
    Negara
FROM Penerbit
UNION ALL
SELECT
    'Distributor',
    NamaDistributor,
    Kota,
    Negara
FROM Distributor;
```

**Hasil**

| Jenis | NamaPerusahaan | Kota | Negara |
| --- | --- | --- | --- |
| Penerbit | Pustaka Ilmu | Jakarta | Indonesia |
| Penerbit | Cahaya Aksara | Bandung | Indonesia |
| Penerbit | Bintang Literasi | Singapura | Singapura |
| Penerbit | Nusa Media | Kuala Lumpur | Malaysia |
| Penerbit | Pelita Pustaka | Bangkok | Thailand |
| Distributor | Mitra Buku | Jakarta | Indonesia |
| Distributor | Distribusi Cerdas | Kuala Lumpur | Malaysia |
| Distributor | Sarana Pustaka | Singapura | Singapura |
| Distributor | Literasi Mandiri | Yogyakarta | Indonesia |
| Distributor | Karya Distribusi | Bangkok | Thailand |

**Penjelasan:** `AS Jenis` memberikan nama sementara pada kolom yang berisi label asal data. `AS NamaPerusahaan` memberikan nama sementara untuk kolom nama perusahaan. `UNION ALL` menggabungkan seluruh baris dari kedua tabel dan mempertahankan semuanya.

### 5  Menggabungkan pasangan kota dan negara tanpa menghapus duplikat

Contoh ini mengambil pasangan kota dan negara dari kedua tabel. Jika pasangan yang sama terdapat pada kedua tabel, keduanya tetap ditampilkan.

**Source code**

```sql
SELECT Kota, Negara FROM Penerbit
UNION ALL
SELECT Kota, Negara FROM Distributor
ORDER BY Kota;
```

**Hasil**

| Kota | Negara |
| --- | --- |
| Bangkok | Thailand |
| Bangkok | Thailand |
| Bandung | Indonesia |
| Jakarta | Indonesia |
| Jakarta | Indonesia |
| Kuala Lumpur | Malaysia |
| Kuala Lumpur | Malaysia |
| Singapura | Singapura |
| Singapura | Singapura |
| Yogyakarta | Indonesia |

**Penjelasan:** Kedua perintah `SELECT` mengambil kolom `Kota` dan `Negara`. `UNION ALL` mempertahankan semua pasangan data, termasuk Jakarta–Indonesia, Kuala Lumpur–Malaysia, Bangkok–Thailand, dan Singapura–Singapura yang masing-masing terdapat pada kedua tabel. `ORDER BY Kota` mengurutkan hasil berdasarkan nama kota.

## Security and Privacy

| Aspek | Risiko | Langkah Pencegahan |
| --- | --- | --- |
| Perubahan data | `UNION ALL` hanya membaca data dan tidak mengubah isi tabel | Berikan hak `SELECT` saja jika tidak perlu hak lain |
| Hak akses | Data dapat dibaca oleh pengguna yang tidak berkepentingan | Terapkan prinsip hak akses minimum |
| Data pribadi | Kolom seperti `NamaKontak` dapat ikut tampil | Pilih hanya kolom yang diperlukan; hindari `SELECT *` |
| *SQL injection* | `UNION` kerap disalahgunakan untuk mengambil data dari tabel lain | Gunakan *prepared statement* dan validasi masukan |
| Pesan galat | Galat basis data dapat membocorkan struktur tabel | Tampilkan pesan umum kepada pengguna |

## Technical Summary

- `UNION ALL` menggabungkan hasil dari dua atau lebih perintah `SELECT`.
- Jumlah dan urutan kolom pada setiap `SELECT` harus sama.
- Tipe data kolom yang digabungkan harus kompatibel.
- Semua baris tetap ditampilkan, termasuk baris duplikat.
- `WHERE` dapat digunakan untuk menyaring data sebelum digabungkan.
- `ORDER BY` dapat digunakan untuk mengurutkan hasil gabungan.

## Spesifications

| Spesifikasi | Keterangan |
| --- | --- |
| Standar | ISO/IEC 9075-2:2023 (SQL/Foundation) |
| Jenis operator | Operator himpunan |
| Sintaks | `SELECT ... UNION ALL SELECT ...` |
| Jumlah kolom | Sama pada setiap `SELECT` |
| Tipe data | Kompatibel pada posisi kolom yang sama |
| Nama kolom hasil | Umumnya mengikuti `SELECT` pertama |
| Baris duplikat | Dipertahankan |
| Pengurutan | Satu `ORDER BY` di akhir query |

## Compability

`UNION ALL` dapat digunakan untuk menggabungkan hasil beberapa perintah `SELECT` selama setiap hasil query memiliki jumlah kolom yang sama dan tipe data kolom yang kompatibel. Operator ini juga dapat digunakan bersama beberapa bagian query berikut.

| Fitur SQL | Hubungan dengan UNION ALL |
| --- | --- |
| `SELECT` | Mengambil kolom dari tabel sebagai sumber hasil yang akan digabungkan. |
| `WHERE` | Menyaring baris pada masing-masing query sebelum hasil digabungkan. |
| `AS` | Memberikan nama sementara pada kolom hasil. |
| `ORDER BY` | Mengurutkan hasil akhir setelah seluruh query digabungkan. |
| `UNION` | Alternatif untuk menggabungkan hasil dengan menghilangkan baris duplikat.

## Reference
W3Schools Online Web Tutorials. (n.d.). W3Schools. Retrieved 27 December 2026, from https://www.w3schools.com/sql/sql_union_all.asp


