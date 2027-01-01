---
date: 2026-12-29T09:00:00+07:00
title: "SQL Injection"
group: "SQL"
sorts: 1
terms: "databases"
owner: Dimas Adikara Syamsuddin
description: "Penjelasan dan contoh dari SQL Injection"
---

## General

**SQL Injection** adalah sebuah teknik penyisipan kode berbahaya (*code injection*) yang berpotensi merusak atau mengambil alih basis data (*database*). Teknik ini merupakan salah satu celah keamanan web yang paling umum dimanfaatkan oleh peretas.

Serangan ini terjadi ketika penyerang memasukkan perintah SQL berbahaya ke dalam kolom input pengguna (seperti kolom pencarian, ID, atau formulir login). Alih-alih memberikan data yang wajar, input tersebut justru dieksekusi oleh server sebagai bagian dari perintah basis data. Akibatnya, penyerang dapat membaca, memodifikasi, hingga menghapus data sensitif tanpa izin.

## Attribute

Berikut adalah beberapa elemen dan karakteristik utama yang berkaitan dengan SQL Injection:

- **User Input (Input Pengguna):** Data yang dikirimkan oleh pengguna melalui formulir web, parameter URL, atau kolom pencarian.
- **Dynamic Query (Kueri Dinamis):** Perintah SQL yang dibangun secara langsung dengan menggabungkan teks perintah dan input pengguna tanpa validasi.
- **Boolean-Based Injection:** Manipulasi logika kueri agar kondisi `WHERE` selalu bernilai benar (*TRUE*), misalnya dengan `OR 1=1` atau `OR ""=""`.
- **Batched SQL Statements:** Penggabungan dua atau lebih perintah SQL dalam satu eksekusi yang dipisahkan oleh tanda titik koma (`;`).
- **Parameterized Query / Prepared Statement:** Mekanisme pencegahan utama yang memisahkan struktur perintah SQL dari data input pengguna.

## Example

Berikut adalah lima contoh sederhana yang menggambarkan bagaimana SQL Injection bekerja menggunakan skenario tabel yang berbeda (`Produk`, `Karyawan`, dan `Pesanan`), serta cara pencegahannya.

### code snipet 1

Contoh dasar pembuatan kueri dinamis yang rentan karena langsung menggabungkan input pengguna (`idProduk`) ke dalam perintah SQL:

```python
idProduk = input("Masukkan ID Produk: ")
query = "SELECT * FROM Produk WHERE id_produk = " + idProduk
```

### code snipet 2

Contoh serangan berbasis kondisi yang selalu bernilai benar (`1=1`). Jika pengguna memasukkan `50 OR 1=1` pada kolom ID Produk, maka perintah SQL yang terbentuk akan menampilkan seluruh isi tabel `Produk`:

```sql
SELECT * FROM Produk WHERE id_produk = 50 OR 1=1;
```

### code snipet 3

Contoh serangan pada sistem login menggunakan kondisi `OR ""=""`. Jika penyerang memasukkan `" OR ""="` pada kolom email dan kata sandi, kueri berikut akan menjadi selalu benar dan membocorkan seluruh data tabel `Karyawan`:

```sql
SELECT * FROM Karyawan WHERE email = "" OR ""="" AND sandi = "" OR ""="";
```

### code snipet 4

Contoh serangan *Batched SQL Statements* (perintah bertumpuk). Penyerang memasukkan `50; DROP TABLE Pesanan;` sehingga basis data akan mengambil data produk terlebih dahulu, lalu langsung menghapus tabel `Pesanan`:

```sql
SELECT * FROM Produk WHERE id_produk = 50; DROP TABLE Pesanan;
```

### code snipet 5

Contoh pencegahan sederhana menggunakan *Parameterized Query* (di Python). Input pengguna diperlakukan murni sebagai data, bukan sebagai perintah SQL yang dapat dieksekusi:

```python
idProduk = input("Masukkan ID Produk: ")
query = "SELECT * FROM Produk WHERE id_produk = ?"
cursor.execute(query, (idProduk,))
```

## Security and Privacy

SQL Injection memiliki dampak yang sangat fatal terhadap keamanan dan privasi sistem:

- **Kebocoran Data Sensitif:** Penyerang dapat mencuri informasi pribadi pengguna seperti nama, alamat email, kata sandi, hingga data transaksi.
- **Manipulasi dan Penghapusan Data:** Penyerang dapat mengubah isi tabel atau menghapus seluruh tabel penting menggunakan perintah seperti `UPDATE`, `DELETE`, atau `DROP TABLE`.
- **Langkah Mitigasi:** Cara paling efektif untuk mencegah SQL Injection adalah dengan menggunakan **SQL Parameters** dan **Prepared Statements**, serta melakukan validasi ketat pada setiap input yang diterima dari pengguna.

## Technical Summary

Secara teknis, SQL Injection terjadi karena tidak adanya pemisahan yang jelas antara *control plane* (perintah SQL) dan *data plane* (input pengguna). Ketika aplikasi menggabungkan string mentah dari pengguna ke dalam kueri, *SQL parser* pada mesin basis data tidak dapat membedakan mana bagian yang merupakan instruksi asli dari pengembang dan mana bagian yang disisipkan oleh pengguna. Dengan menerapkan *Prepared Statements*, kueri dikompilasi terlebih dahulu oleh mesin basis data sebelum nilai parameter dimasukkan, sehingga karakter khusus seperti tanda kutip (`'`, `"`) atau titik koma (`;`) tidak akan mengubah struktur logika kueri.

## Spesifications

- **Kategori Kerentanan:** Injection (OWASP Top 10)
- **Standar Bahasa:** ANSI SQL / ISO SQL
- **Vektor Serangan:** Formulir HTTP (`GET`/`POST`), Cookie, HTTP Headers, dan kolom input aplikasi.
- **Mekanisme Perlindungan Standar:** Parameterized Queries, Prepared Statements, Stored Procedures (dengan parameter), dan ORM (*Object-Relational Mapping*).

## Compability

Tabel berikut menunjukkan tingkat risiko SQL Injection jika menggunakan kueri dinamis serta dukungan fitur pencegahan (*Prepared Statements*) pada berbagai sistem manajemen basis data (DBMS):

| Sistem Basis Data (DBMS) | Rentan Jika Kueri Dinamis | Mendukung Batched Statements | Dukungan Prepared Statements |
| :--- | :--- | :--- | :--- |
| **MySQL** | Ya | Tergantung konfigurasi driver | Ya (Penuh) |
| **PostgreSQL** | Ya | Ya (secara default pada beberapa API) | Ya (Penuh) |
| **Microsoft SQL Server** | Ya | Ya | Ya (Penuh) |
| **SQLite** | Ya | Ya (melalui `executescript`) | Ya (Penuh) |
| **Oracle Database** | Ya | Tidak (kecuali blok PL/SQL) | Ya (Penuh) |

## Reference

- W3Schools. (n.d.). *SQL Injection*. W3Schools Online Web Tutorials. https://www.w3schools.com/sql/sql_injection.asp
