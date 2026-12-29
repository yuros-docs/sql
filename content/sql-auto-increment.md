---
date: 2026-12-27 T09:00:00+07:00
title: "SQL Auto Increment"
group: "SQL"
sorts: 63
terms: "query language"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh Auto Increment SQL"
---

## General
### SQL Auto Increment
- SQL Auto Increment adalah cara untuk membuat nomor otomatis setiap kali data baru ditambahkan. Pada SQL Server, atribut AUTO_INCREMENT ditulis dengan IDENTITY (awal, kenaikan). IDENTITY (1,1) berarti mulai dari 1 dan naik 1. 

## Attribute
- `IDENTITY(awal, tambah)`: Nomor otomatis

## Example

### SQL Auto Increment
#### Code Snipet 1: Membuat tabel Persons dgn Personid otomatis
```
CREATE TABLE Persons (
    Personid int IDENTITY(1,1) PRIMARY KEY,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int
);
```
#### Code Snipet 2: Menambah data tanpa mengisi Personid 1
```
INSERT INTO Persons (FirstName, LastName) VALUES ('Nurul', 'Hikmah');
```
#### Code Snipet 3: Melihat hasilnya, Nurul mendapat Personid 1
```
SELECT * FROM Persons;
```
#### Code Snipet 4: Nomor dimulai dari 10 dan naik 5
```
CREATE TABLE Persons2 (
    Personid int IDENTITY(10,5) PRIMARY KEY,
    LastName varchar(255) NOT NULL
);
```
#### Code Snipet 5: Data yang masuk mendapat nomor 10 dan 15
```
INSERT INTO Persons2 (LastName) VALUES ('Hikmah'), ('Khairunnisa');
SELECT * FROM Persons2;
```

## Security and Privacy
- ID berurutan mudah ditebak, jadi hak akses tetap perlu diperiksa.
  
## Technical Summary
- IDENTITY mengisi nomor saat data dimasukkan.

## Spesifications
- DBMS pada contoh: SQL Server

## Compability
Kebutuhan | SQL Server | MySQL |
| --- | --- | --- |
| Nomor otomatis | IDENTITY(1,1) | AUTO_INCREMENT |


## Reference
- W3Schools. (n.d.). SQL AUTO INCREMENT field. https://www.w3schools.com/SQL/sql_autoincrement.asp

