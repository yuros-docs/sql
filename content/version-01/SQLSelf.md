---
date: 2026-12-24T09:00:00+07:00
title: "SQL SELF JOIN"
group: "SQL Joins"
sorts: 3
terms: "programing"
owner: Alif Aswangga Sasikirana Firas
description: "Dokumentasi dan 5 contoh penggunaan SQL SELF JOIN berdasarkan materi W3Schools."
---

## General

**Artinya:** `SELF JOIN` adalah teknik penggabungan sebuah tabel dengan dirinya sendiri menggunakan *alias* berbeda (bukan kata kunci SQL tersendiri), biasanya dipadukan dengan `INNER JOIN` atau `LEFT JOIN`.

**Untuk apa:** Digunakan untuk memodelkan atau membaca relasi antarbaris di dalam tabel yang sama, seperti struktur organisasi (atasan–bawahan), kategori bertingkat, atau pencarian pasangan data yang mirip.

**Fungsinya:** Memperlakukan satu tabel seolah-olah menjadi dua sumber data terpisah agar mesin SQL dapat membandingkan atau menghubungkan kolom antarbaris secara langsung.

## Attribute

- **Kata kunci**: `JOIN` / `LEFT JOIN` dengan alias berbeda (misalnya `A` dan `B`)
- **Syarat wajib**: Alias tabel untuk menghindari ambiguitas nama kolom
- **Kasus umum**: Struktur atasan-bawahan, hierarki, perbandingan periode, pasangan pelanggan

## Example

### code snipet 1

```sql
SELECT A.CustomerName AS CustomerName1, B.CustomerName AS CustomerName2, A.City
FROM Customers AS A
INNER JOIN Customers AS B
    ON A.CustomerID <> B.CustomerID AND A.City = B.City
ORDER BY A.City;
