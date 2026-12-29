---
date: 2026-12-29T09:00:00+07:00
title: "SQL Prepared Statements"
group: "SQL"
sorts: 66
terms: "programming"
owner: Dimas Adikara Syamsuddin
description: "Penjelasan dan contoh dari SQL Prepared Statements."
---

## General

**SQL Prepared Statements** adalah fitur basis data yang digunakan untuk menjalankan perintah SQL yang sama secara berulang dengan efisiensi dan keamanan tinggi. Prinsip utamanya adalah memisahkan struktur perintah SQL (kerangka kueri) dari data aktual yang berasal dari input pengguna.

Secara garis besar, cara kerja *Prepared Statements* terdiri dari dua tahap utama:

1. **Prepare (Persiapan):** Aplikasi mengirimkan templat kueri SQL yang berisi penanda tempat (*placeholder*) seperti `?` ke server basis data tanpa menyertakan nilai datanya. Server kemudian melakukan *parsing*, kompilasi, dan optimasi terhadap templat tersebut tanpa langsung mengeksekusinya.
2. **Execute (Eksekusi):** Pada tahap berikutnya, aplikasi mengikat (*bind*) nilai data aktual ke setiap parameter, lalu server basis data mengeksekusi kueri tersebut. Templat yang sama dapat dieksekusi berkali-kali dengan nilai data yang berbeda.

## Attribute

Beberapa keunggulan utama dan atribut penting dalam penggunaan *SQL Prepared Statements* meliputi:

* **Mengurangi Waktu Parsing:** Proses persiapan (*prepare*) dan analisis kueri hanya dilakukan satu kali, meskipun pernyataan tersebut dieksekusi berkali-kali.
* **Meminimalkan Bandwidth:** Pengiriman data ke server menjadi lebih hemat karena pada setiap eksekusi ulang, aplikasi hanya perlu mengirimkan nilai parameternya saja, bukan keseluruhan teks kueri SQL.
* **Kode Lebih Bersih:** Memisahkan data dari instruksi SQL membuat kode program lebih rapi dan mudah dibaca.
* **Penentu Tipe Data (`bind_param`):** Pada implementasi seperti PHP MySQLi, setiap parameter harus didefinisikan tipe datanya agar server tahu jenis data yang diharapkan:
  * `i` — *integer* (bilangan bulat)
  * `d` — *double* (bilangan desimal / *floating point*)
  * `s` — *string* (teks)
  * `b` — *binary* (data biner seperti gambar atau PDF)

## Example

Berikut adalah lima contoh implementasi *Prepared Statements* yang sederhana dengan skenario dan bahasa pemrograman yang berbeda.

### code snipet 1

**Menambahkan Data Siswa dengan PHP (MySQLi)**

```php
<?php
$conn = new mysqli("localhost", "root", "", "sekolah");

$sql = "INSERT INTO Siswa (nama, kelas, nilai) VALUES (?, ?, ?)";
$stmt = $conn->prepare($sql);

// Mengikat parameter: s = string, s = string, i = integer
$stmt->bind_param("ssi", $nama, $kelas, $nilai);

$nama = "Budi Santoso";
$kelas = "10A";
$nilai = 88;
$stmt->execute();

$nama = "Siti Aminah";
$kelas = "10B";
$nilai = 92;
$stmt->execute();

$stmt->close();
$conn->close();
?>
```

### code snipet 2

**Menampilkan Data Barang dengan Node.js (`mysql2`)**

```javascript
const mysql = require('mysql2/promise');

async function cariBarang(kategori) {
  const conn = await mysql.createConnection({ host: 'localhost', user: 'root', database: 'gudang' });
  
  // Metode execute() otomatis menggunakan Prepared Statement
  const [rows] = await conn.execute(
    'SELECT nama_barang, stok FROM Barang WHERE kategori = ?',
    [kategori]
  );
  
  console.log(rows);
  await conn.end();
}
```

### code snipet 3

**Memperbarui Harga Menu dengan Java (JDBC)**

```java
String sql = "UPDATE Menu SET harga = ? WHERE id_menu = ?";
PreparedStatement stmt = conn.prepareStatement(sql);

stmt.setDouble(1, 25000.0);
stmt.setInt(2, 105);
stmt.executeUpdate();

stmt.close();
```

### code snipet 4

**Menghapus Catatan Tugas dengan Go (`database/sql`)**

```go
stmt, err := db.Prepare("DELETE FROM Tugas WHERE id_tugas = ?")
if err != nil {
    log.Fatal(err)
}
defer stmt.Close()

_, err = stmt.Exec(42)
if err != nil {
    log.Fatal(err)
}
```

### code snipet 5

**Menyisipkan Data Pengunjung dengan Python (`mysql-connector`)**

```python
import mysql.connector

conn = mysql.connector.connect(host="localhost", user="root", database="acara")
cursor = conn.cursor(prepared=True)

sql = "INSERT INTO Pengunjung (nama, email) VALUES (%s, %s)"
cursor.execute(sql, ("Rina Wijaya", "rina@contoh.com"))

conn.commit()
cursor.close()
conn.close()
```

## Security and Privacy

*Prepared Statements* adalah metode yang sangat efektif untuk melindungi aplikasi dan basis data dari serangan **SQL Injection**.

* **Transmisi Protokol Terpisah:** Nilai parameter dikirim secara terpisah dari struktur kueri menggunakan protokol yang berbeda, sehingga data tidak perlu melalui proses *escaping* manual. Selama templat kueri asli tidak disusun dari input eksternal, serangan *SQL Injection* tidak dapat terjadi.
* **Validasi Tipe Data:** Dengan menentukan tipe data parameter sejak awal (seperti `i`, `d`, `s`, `b`), risiko manipulasi kueri semakin ditekan.
* **Sanitasi Input Tetap Penting:** Meskipun *Prepared Statements* mengamankan lapisan basis data, data yang berasal dari sumber eksternal (seperti formulir pengguna) tetap wajib divalidasi dan disanitasi sebelum disimpan guna menjaga integritas dan privasi data.

## Technical Summary

Secara teknis, siklus eksekusi *Prepared Statements* mengoptimalkan beban kerja server basis data:

1. **Kompilasi Tunggal:** Mesin basis data hanya melakukan *parsing*, pengecekan sintaksis, dan penyusunan rencana eksekusi (*execution plan*) satu kali saat perintah `PREPARE` diterima.
2. **Eksekusi Berulang (Reuse):** Pada perintah `EXECUTE` berikutnya, mesin basis data langsung menjalankan rencana eksekusi yang sudah tersimpan di memori dengan nilai parameter baru.
3. **Efisiensi Jaringan:** Paket data yang dikirim melalui jaringan menjadi jauh lebih kecil saat melakukan operasi massal (*batch operations*) seperti menyisipkan ratusan baris data.

## Spesifications

* **Kategori Teknologi:** Fitur Eksekusi Kueri & Keamanan Basis Data Relasional (RDBMS).
* **Standar SQL:** Merupakan bagian dari standar ANSI/ISO SQL melalui perintah `PREPARE`, `EXECUTE`, dan `DEALLOCATE PREPARE`.
* **Jenis Placeholder:** Umumnya menggunakan tanda tanya (`?`) untuk parameter posisional atau simbol khusus (`$1`, `:nama`, `@nama`) tergantung driver dan DBMS.
* **Dukungan Protokol:** Bekerja pada level protokol biner server-klien (*server-side prepared statements*) maupun emulasi di sisi klien (*client-side emulation*).

## Compability

Tabel berikut merangkum kompatibilitas *Prepared Statements* pada berbagai sistem manajemen basis data (DBMS) populer:

| Sistem Basis Data (DBMS) | Dukungan Prepared Statements | Sintaksis Placeholder | Keterangan |
| :--- | :--- | :--- | :--- |
| **MySQL / MariaDB** | Penuh | `?` | Mendukung *server-side prepared statements* melalui MySQLi, PDO, dan driver resmi lainnya. |
| **PostgreSQL** | Penuh | `$1, $2, ...` | Mendukung perintah `PREPARE` dan `EXECUTE` secara bawaan dengan performa tinggi. |
| **Microsoft SQL Server** | Penuh | `@nama` | Menggunakan mekanisme *parameterized execution* dan `sp_prepare` / `sp_execute`. |
| **Oracle Database** | Penuh | `:nama` | Menggunakan *bind variables* untuk menyimpan dan menggunakan ulang rencana eksekusi di *Shared Pool*. |
| **SQLite** | Penuh | `?`, `:nama`, `@nama` | Mendukung *prepared statements* secara native melalui API `sqlite3_prepare_v2()`. |

## Reference

- W3Schools. (2026). *SQL Prepared Statements*. W3Schools Online Web Tutorials. https://www.w3schools.com/sql/sql_prepared_statements.asp
