---
date: 2026-12-23T09:00:00+07:00
title: "SQL UNION Operator"
group: "SQL"
sorts: 33
terms: "query language"
owner: Shanaya Maudy Ayunda
description: "Dokumentasi operator SQL UNION untuk menggabungkan hasil beberapa perintah SELECT dan menghilangkan baris duplikat."
---

# SQL UNION

## General

`UNION` adalah operator SQL yang digunakan untuk menggabungkan hasil dari dua atau lebih perintah `SELECT` menjadi satu kumpulan hasil. Operator ini akan menghilangkan baris yang sama atau duplikat, sehingga setiap baris yang identik hanya ditampilkan satu kali.

Bentuk umum penulisan `UNION` adalah:

```sql
SELECT nama_kolom FROM nama_tabel_1
UNION
SELECT nama_kolom FROM nama_tabel_2;
```

Ketika menggunakan `UNION`, setiap perintah `SELECT` harus memenuhi beberapa ketentuan:

1. **Jumlah kolom harus sama.** Setiap perintah `SELECT` harus menghasilkan jumlah kolom yang sama.
2. **Urutan kolom harus sesuai.** Kolom yang digabungkan harus berada pada posisi yang sama.
3. **Tipe data harus kompatibel.** Tipe data pada kolom yang posisinya berpasangan harus dapat digabungkan.

Hasil gabungan dapat diurutkan menggunakan `ORDER BY`. Jika digunakan, `ORDER BY` ditulis setelah seluruh perintah `SELECT` yang digabungkan.

Perbedaan utama `UNION` dengan `UNION ALL` adalah `UNION` menghilangkan baris duplikat, sedangkan `UNION ALL` tetap mempertahankan semua baris, termasuk yang sama.

## Attribute

Informasi pelengkap operator `UNION`:

| Atribut | Keterangan |
| --- | --- |
| Jenis perintah | Operator SQL untuk menggabungkan hasil beberapa `SELECT`. |
| Jumlah query | Dapat menggabungkan dua atau lebih perintah `SELECT`. |
| Jumlah kolom | Harus sama pada setiap perintah `SELECT`. |
| Urutan kolom | Harus sesuai pada setiap perintah `SELECT`. |
| Tipe data | Kolom yang digabungkan harus memiliki tipe data yang kompatibel. |
| Baris duplikat | Dihilangkan secara otomatis. |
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

### Code 1  Menggabungkan daftar negara

Contoh ini mengambil daftar negara dari tabel `Penerbit` dan `Distributor`. Negara yang sama hanya akan ditampilkan satu kali.

**Source code**

```sql
SELECT Negara FROM Penerbit
UNION
SELECT Negara FROM Distributor;
```

**Hasil**

| Negara |
| --- |
| Indonesia |
| Singapura |
| Malaysia |
| Thailand |

**Penjelasan:** Kedua perintah `SELECT` mengambil kolom `Negara` dari tabel yang berbeda. Operator `UNION` menggabungkan hasilnya dan menghilangkan negara yang muncul lebih dari satu kali.

### Code 2  Menggabungkan dan mengurutkan daftar kota

Contoh ini menggabungkan nama kota dari kedua tabel, kemudian mengurutkannya berdasarkan abjad.

**Source code**

```sql
SELECT Kota FROM Penerbit
UNION
SELECT Kota FROM Distributor
ORDER BY Kota;
```

**Hasil**

| Kota |
| --- |
| Bangkok |
| Bandung |
| Jakarta |
| Kuala Lumpur |
| Singapura |
| Yogyakarta |

**Penjelasan:** `UNION` menggabungkan daftar kota dan menghilangkan nama kota yang sama. `ORDER BY Kota` mengurutkan hasil gabungan berdasarkan nama kota secara alfabetis.

### Code 3  Menggabungkan data dengan WHERE

Contoh ini menampilkan nama perusahaan, kota, dan negara dari kedua tabel, tetapi hanya untuk perusahaan yang berada di Indonesia.

**Source code**

```sql
SELECT NamaPenerbit AS NamaPerusahaan, Kota, Negara
FROM Penerbit
WHERE Negara = 'Indonesia'
UNION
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

**Penjelasan:** `WHERE Negara = 'Indonesia'` menyaring data pada masing-masing tabel sebelum hasilnya digabungkan. Setelah itu, `UNION` menggabungkan data yang sudah disaring dan menghilangkan baris yang sama jika ada.

### Code 4  Menggunakan AS (Alias)

Contoh ini menambahkan kolom sementara bernama `Jenis` untuk menunjukkan apakah data berasal dari penerbit atau distributor.

**Source code**

```sql
SELECT
    'Penerbit' AS Jenis,
    NamaPenerbit AS NamaPerusahaan,
    Kota,
    Negara
FROM Penerbit
UNION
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

**Penjelasan:** `AS Jenis` memberikan nama sementara pada kolom yang berisi label asal data. `AS NamaPerusahaan` memberikan nama sementara untuk kolom nama perusahaan. Kolom-kolom dari kedua perintah `SELECT` memiliki jumlah dan urutan yang sama sehingga dapat digabungkan. Karena nilai `Jenis` berbeda, baris dari kedua tabel tetap dapat dibedakan.

### Code 5  Menggabungkan pasangan kota dan negara

Contoh ini mengambil pasangan kota dan negara dari kedua tabel. Pasangan yang sama hanya akan ditampilkan satu kali.

**Source code**

```sql
SELECT Kota, Negara FROM Penerbit
UNION
SELECT Kota, Negara FROM Distributor
ORDER BY Kota;
```

**Hasil**

| Kota | Negara |
| --- | --- |
| Bangkok | Thailand |
| Bandung | Indonesia |
| Jakarta | Indonesia |
| Kuala Lumpur | Malaysia |
| Singapura | Singapura |
| Yogyakarta | Indonesia |

**Penjelasan:** `UNION` membandingkan keseluruhan baris hasil yang terdiri dari kolom `Kota` dan `Negara`. Pasangan `Jakarta, Indonesia` dan `Kuala Lumpur, Malaysia` yang terdapat pada kedua tabel hanya muncul satu kali. `ORDER BY Kota` mengurutkan hasil berdasarkan kota.

## Security and Privacy

`UNION` digunakan untuk membaca dan menggabungkan hasil dari beberapa perintah `SELECT`, bukan untuk mengubah atau menghapus data pada tabel. Oleh karena itu, operator ini tidak secara langsung mengubah isi database.

Hal yang perlu diperhatikan adalah:

1. **Pemilihan kolom:** pastikan hanya kolom yang memang diperlukan yang ditampilkan. Jika query mengambil data pribadi, hasil gabungan dapat ikut menampilkan data tersebut.
2. **Hak akses:** pengguna tetap harus memiliki hak untuk membaca data dari tabel yang digunakan dalam perintah `SELECT`.
3. **Ketepatan hasil:** periksa kembali kolom dan kondisi penyaringan agar data yang ditampilkan sesuai dengan kebutuhan.

## Technical Summary

- `UNION` menggabungkan hasil dari dua atau lebih perintah `SELECT`.
- Jumlah dan urutan kolom pada setiap `SELECT` harus sama.
- Tipe data kolom yang digabungkan harus kompatibel.
- Baris duplikat dihilangkan secara otomatis.
- `WHERE` dapat digunakan untuk menyaring data sebelum digabungkan.
- `ORDER BY` dapat digunakan untuk mengurutkan hasil gabungan.

## Spesifications

| Spesifikasi | Keterangan |
| --- | --- |
| Standar | ISO/IEC 9075-2:2023 (SQL/Foundation) |
| Jenis operator | Operator himpunan |
| Sintaks | `SELECT ... UNION SELECT ...` |
| Jumlah kolom | Sama pada setiap `SELECT` |
| Tipe data | Kompatibel pada posisi kolom yang sama |
| Nama kolom hasil | Umumnya mengikuti `SELECT` pertama |
| Baris duplikat | Dihilangkan |
| Pengurutan | Satu `ORDER BY` di akhir query |

## Compability

`UNION` dapat digunakan untuk menggabungkan hasil beberapa perintah `SELECT` selama setiap hasil query memiliki jumlah kolom yang sama dan tipe data kolom yang kompatibel. Operator ini juga dapat digunakan bersama beberapa bagian query berikut.

| Fitur SQL | Hubungan dengan UNION |
| --- | --- |
| `SELECT` | Mengambil kolom dari tabel sebagai sumber hasil yang akan digabungkan. |
| `WHERE` | Menyaring baris pada masing-masing query sebelum hasil digabungkan. |
| `AS` | Memberikan nama sementara pada kolom hasil. |
| `ORDER BY` | Mengurutkan hasil akhir setelah seluruh query digabungkan. |
| `UNION ALL` | Alternatif untuk menggabungkan hasil tanpa menghilangkan baris duplikat. |

## Reference
W3Schools Online Web Tutorials. (n.d.). W3Schools. Retrieved 27 December 2026, https://www.w3schools.com/sql/sql_union.asp 
