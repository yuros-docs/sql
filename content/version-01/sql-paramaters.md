---
date: 2026-12-29T09:00:00+07:00
title: "SQL Parameters"
group: "SQL"
sorts: 65
terms: "programming"
owner: Dimas Adikara Syamsuddin
description: "Penjelasan dan contoh "
---

## General

**SQL Parameters** (atau sering disebut *Parameterized Queries*) adalah teknik penulisan perintah SQL yang menggunakan penanda tempat (*placeholder*) sebagai pengganti nilai input langsung di dalam teks kueri. Alih-alih menggabungkan input pengguna secara mentah ke dalam string SQL, nilai sebenarnya baru akan disisipkan secara terkendali saat kueri dieksekusi oleh mesin basis data.

Pendekatan ini membuat perintah SQL jauh lebih aman dari ancaman peretasan dan memungkinkan struktur kueri yang sama digunakan kembali (*reusable*) dengan nilai data yang berbeda-beda. Mesin basis data akan memperlakukan setiap parameter murni sebagai data literal, bukan sebagai bagian dari instruksi SQL yang dapat dieksekusi.

## Attribute

Beberapa karakteristik dan penanda sintaksis utama dalam penerapan *Parameterized Queries* meliputi:

* **Placeholder (Penanda Parameter):** Simbol khusus yang menggantikan posisi nilai input dalam kueri. Bentuknya berbeda-beda tergantung sistem manajemen basis data (DBMS) yang digunakan:
  * `?` digunakan oleh **MySQL**, **SQLite**, dan **JDBC**.
  * `@nama_parameter` digunakan oleh **SQL Server (T-SQL)**.
  * `$1, $2, ...` digunakan oleh **PostgreSQL**.
  * `:nama_parameter` sering digunakan oleh **Oracle** dan **PHP PDO**.
* **Pemisahan Kode dan Data:** Struktur perintah SQL dikirim secara terpisah dari data input pengguna.
* **Validasi Tipe Data:** Mesin SQL secara otomatis memeriksa kesesuaian tipe data pada parameter terhadap kolom tabel yang dituju.
* **Reusabilitas:** Rencana eksekusi (*execution plan*) kueri dapat disimpan dan digunakan ulang untuk meningkatkan performa.

## Example

Berikut adalah lima contoh implementasi *Parameterized Queries* yang sederhana menggunakan skenario dan bahasa pemrograman yang berbeda-beda.

### code snipet 1

**Mengambil Data Buku dengan Python (SQLite menggunakan `?`)**

```python
import sqlite3

conn = sqlite3.connect("perpustakaan.db")
cursor = conn.cursor()

judul_buku = "Laskar Pelangi"
query = "SELECT * FROM Buku WHERE Judul = ?"

cursor.execute(query, (judul_buku,))
hasil = cursor.fetchall()
print(hasil)
```

### code snipet 2

**Menambahkan Data Produk dengan PHP (PDO menggunakan `:parameter`)**

```php
<?php
$pdo = new PDO("mysql:host=localhost;dbname=toko", "root", "");

$nama = "Kopi Arabika";
$harga = 45000;

$query = "INSERT INTO Produk (NamaProduk, Harga) VALUES (:nama, :harga)";
$stmt = $pdo->prepare($query);
$stmt->execute([
    ':nama' => $nama,
    ':harga' => $harga
]);
?>
```

### code snipet 3

**Memperbarui Data Karyawan dengan Node.js (PostgreSQL menggunakan `$1, $2`)**

```javascript
const { Client } = require('pg');
const client = new Client();

async function updateGaji(idKaryawan, gajiBaru) {
  await client.connect();
  const query = "UPDATE Karyawan SET Gaji = $1 WHERE IdKaryawan = $2";
  await client.query(query, [gajiBaru, idKaryawan]);
  await client.end();
}
```

### code snipet 4

**Menghapus Data Mahasiswa dengan C# / ASP.NET (SQL Server menggunakan `@parameter`)**

```csharp
using System.Data.SqlClient;

string nim = "2026001";
string query = "DELETE FROM Mahasiswa WHERE NIM = @nim";

using (SqlCommand cmd = new SqlCommand(query, conn))
{
    cmd.Parameters.AddWithValue("@nim", nim);
    cmd.ExecuteNonQuery();
}
```

### code snipet 5

**Mencari Data Pesanan dengan Java (JDBC menggunakan `?`)**

```java
String statusPesanan = "Dikirim";
String query = "SELECT IdPesanan, Tanggal FROM Pesanan WHERE Status = ?";

PreparedStatement pstmt = conn.prepareStatement(query);
pstmt.setString(1, statusPesanan);
ResultSet rs = pstmt.executeQuery();
```

## Security and Privacy

Penggunaan *Parameterized Queries* merupakan lini pertahanan utama untuk melindungi aplikasi web dan basis data dari serangan **SQL Injection**. 

* **Pencegahan Manipulasi Kueri:** Karena input pengguna diikat melalui parameter dan diperlakukan sebagai nilai literal, karakter berbahaya seperti tanda kutip tunggal (`'`) atau perintah SQL tambahan (misalnya `OR 1=1; DROP TABLE`) tidak akan dieksekusi sebagai kode.
* **Perlindungan Privasi Data:** Mencegah pihak tidak berwenang membaca, mengubah, atau menghapus data sensitif pengguna (seperti kata sandi, informasi pribadi, atau catatan transaksi) melalui celah input formulir.

## Technical Summary

Secara teknis, proses eksekusi *Parameterized Queries* berjalan dalam dua tahap terpisah:

1. **Kompilasi Struktur (Prepare):** Aplikasi mengirimkan templat kueri SQL beserta *placeholder* ke server basis data. Server melakukan *parsing*, validasi sintaksis, dan menyusun rencana eksekusi (*execution plan*).
2. **Pengikatan Nilai dan Eksekusi (Bind & Execute):** Aplikasi mengirimkan nilai input secara terpisah untuk mengisi *placeholder*. Server memvalidasi tipe data nilai tersebut terhadap definisi kolom lalu mengeksekusi kueri secara aman.

## Spesifications

* **Kategori Teknologi:** Keamanan Basis Data & Antarmuka Pemrograman Kueri SQL.
* **Standar SQL:** Didukung secara luas dalam standar ANSI/ISO SQL melalui mekanisme *Dynamic SQL* dan *Prepared Statements*.
* **Mekanisme Pengikatan (*Binding*):** Mendukung *Positional Parameters* (berdasarkan urutan seperti `?` dan `$1`) serta *Named Parameters* (berdasarkan nama seperti `@param` dan `:param`).
* **Kebutuhan Implementasi:** Memerlukan driver basis data atau pustaka klien (*client library*) yang mendukung metode *parameterized execution*.

## Compability

Tabel berikut menunjukkan dukungan sintaksis *Parameterized Queries* pada berbagai sistem manajemen basis data (DBMS) populer:

| Sistem Basis Data (DBMS) | Sintaksis Placeholder | Dukungan Parameterized Queries | Catatan Khusus |
| :--- | :--- | :--- | :--- |
| **MySQL / MariaDB** | `?` | Penuh | Menggunakan tanda tanya secara berurutan (*positional*). |
| **Microsoft SQL Server** | `@nama` | Penuh | Menggunakan awalan `@` untuk parameter bernama (*named*). |
| **PostgreSQL** | `$1, $2, ...` | Penuh | Menggunakan tanda `$` diikuti indeks angka mulai dari 1. |
| **SQLite** | `?`, `:nama`, `@nama` | Penuh | Mendukung baik parameter posisional maupun bernama. |
| **Oracle Database** | `:nama` | Penuh | Menggunakan titik dua (`:`) sebagai penanda *bind variable*. |

## Reference

- W3Schools. (2026). *SQL Parameters (Parameterized Queries)*. W3Schools Online Web Tutorials. https://www.w3schools.com/sql/sql_parameterized_queries.asp
