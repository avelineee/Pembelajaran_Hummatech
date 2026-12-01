# 3.2 Database — MySQL, XAMPP & phpMyAdmin

## 1. Pendahuluan

Database merupakan kumpulan data yang disimpan secara terstruktur sehingga dapat dikelola, diakses, dan diperbarui dengan mudah. Dalam pengembangan aplikasi, database digunakan untuk menyimpan berbagai informasi seperti data pengguna, produk, transaksi, dan kategori.

Pada pembelajaran ini, digunakan **MySQL** sebagai sistem manajemen database, **XAMPP** sebagai lingkungan server lokal, dan **phpMyAdmin** sebagai antarmuka berbasis web untuk mengelola database.

## 2. Tujuan Pembelajaran

1. Memahami konsep database dan DBMS.
2. Memahami penggunaan MySQL melalui XAMPP dan phpMyAdmin.
3. Memahami struktur database, tabel, kolom, baris, dan tipe data.
4. Menguasai perintah dasar SQL untuk mengelola data.
5. Memahami Primary Key, Foreign Key, dan relasi antar tabel.
6. Memahami penggunaan JOIN untuk menggabungkan data.
7. Memahami normalisasi database.
8. Mampu merancang dan mengelola database sederhana.

## 3. Materi Pembelajaran

### 3.1 Pengenalan Database

**Database** adalah kumpulan data yang disimpan secara terorganisasi agar mudah diakses, dikelola, dan diperbarui.

**DBMS (Database Management System)** adalah perangkat lunak yang digunakan untuk membuat, mengelola, dan mengakses database.

Contoh DBMS:

- MySQL
- PostgreSQL
- MariaDB
- SQLite
- Microsoft SQL Server

**MySQL** merupakan Relational Database Management System (RDBMS) yang menyimpan data dalam bentuk tabel dan menghubungkan tabel melalui relasi.

#### Istilah dasar database

| Istilah | Pengertian |
|---|---|
| Database | Kumpulan tabel dan objek penyimpanan data |
| Table | Tempat menyimpan data berdasarkan struktur tertentu |
| Column / Field | Kolom yang menentukan atribut data |
| Row / Record | Baris yang berisi satu kumpulan data |
| Schema | Struktur atau rancangan database |
| Query | Perintah untuk berinteraksi dengan database |
| Relasi | Hubungan antara tabel satu dengan tabel lainnya |

Contoh struktur tabel `products`:

| id | name | price | stock |
|---|---|---:|---:|
| 1 | Keyboard | 150000 | 10 |
| 2 | Mouse | 75000 | 20 |
| 3 | Monitor | 1500000 | 5 |

Keterangan:

- `products` merupakan nama tabel.
- `id`, `name`, `price`, dan `stock` merupakan kolom.
- Setiap baris merupakan satu record produk.

### 3.2 XAMPP dan phpMyAdmin

**XAMPP** merupakan paket perangkat lunak untuk menjalankan server lokal. XAMPP menyediakan beberapa komponen, termasuk Apache, MariaDB, PHP, dan Perl.

Komponen yang digunakan dalam pembelajaran database:

- **Apache:** Web server yang menjalankan aplikasi berbasis web.
- **MariaDB:** Database server yang digunakan untuk menyimpan dan mengelola data. MariaDB kompatibel dengan banyak perintah dan fitur MySQL.
- **PHP:** Bahasa pemrograman yang dapat digunakan untuk mengembangkan aplikasi web.
- **phpMyAdmin:** Aplikasi berbasis web untuk mengelola database melalui antarmuka grafis.

#### Langkah menggunakan XAMPP

1. Membuka XAMPP Control Panel.
2. Menekan tombol Start pada Apache.
3. Menekan tombol Start pada MySQL.
4. Membuka browser.
5. Mengakses `http://localhost/phpmyadmin`.

#### Fungsi phpMyAdmin

phpMyAdmin digunakan untuk:

- Membuat dan menghapus database.
- Membuat dan mengelola tabel.
- Menambahkan, mengubah, dan menghapus data.
- Menjalankan perintah SQL.
- Mengatur Primary Key dan Foreign Key.
- Melihat struktur tabel.
- Mengimpor dan mengekspor database.

**Catatan:** phpMyAdmin merupakan alat untuk mengelola database. SQL adalah bahasa yang digunakan untuk memberikan perintah kepada database.

### 3.3 Database dan Struktur Tabel

Database terdiri dari beberapa tabel yang menyimpan data berdasarkan kebutuhan aplikasi.

Contoh database toko:

```text
db_toko
├── categories
├── products
├── customers
└── orders
```

Setiap tabel mempunyai struktur kolom dan tipe data masing-masing.

#### Membuat database

```sql
CREATE DATABASE db_toko;
```

Fungsi: Membuat database baru bernama `db_toko`.

#### Menampilkan daftar database

```sql
SHOW DATABASES;
```

Fungsi: Menampilkan seluruh database yang tersedia.

#### Memilih database

```sql
USE db_toko;
```

Fungsi: Memilih database yang akan digunakan untuk menjalankan perintah SQL berikutnya.

#### Menghapus database

```sql
DROP DATABASE db_toko;
```

Fungsi: Menghapus database beserta seluruh tabel dan datanya.

**Perhatian:** `DROP DATABASE` menghapus database secara permanen. Gunakan dengan hati-hati.

### 3.4 Tipe Data MySQL

Tipe data menentukan jenis nilai yang dapat disimpan dalam suatu kolom.

#### A. Tipe Data Angka

| Tipe Data | Fungsi | Contoh |
|---|---|---|
| `INT` | Menyimpan bilangan bulat | 100 |
| `BIGINT` | Menyimpan bilangan bulat dengan kapasitas lebih besar | 1000000 |
| `DECIMAL(10,2)` | Menyimpan angka desimal dengan presisi tetap | 15000.50 |
| `FLOAT` | Menyimpan angka pecahan pendekatan | 12.5 |
| `DOUBLE` | Menyimpan angka pecahan dengan presisi lebih tinggi daripada FLOAT | 123.456 |

#### B. Tipe Data Teks

| Tipe Data | Fungsi | Contoh |
|---|---|---|
| `CHAR(10)` | Teks dengan panjang tetap | 'ABC' |
| `VARCHAR(150)` | Teks dengan panjang bervariasi | 'Keyboard' |
| `TEXT` | Menyimpan teks panjang | Deskripsi produk |

#### C. Tipe Data Tanggal dan Waktu

| Tipe Data | Fungsi | Contoh |
|---|---|---|
| `DATE` | Menyimpan tanggal | '2026-12-01' |
| `TIME` | Menyimpan waktu | '09:30:00' |
| `DATETIME` | Menyimpan tanggal dan waktu | '2026-12-01 09:30:00' |
| `TIMESTAMP` | Menyimpan waktu berdasarkan timestamp | Nilai tanggal dan waktu |

#### D. Tipe Data Lainnya

| Tipe Data | Fungsi |
|---|---|
| `BOOLEAN` | Menyimpan nilai logika TRUE atau FALSE (direpresentasikan sebagai angka) |
| `ENUM` | Memilih satu nilai dari daftar nilai yang ditentukan |

Contoh:

```sql
status ENUM('pending', 'success', 'failed')
```

### 3.5 Constraint Database

Constraint merupakan aturan yang diterapkan pada kolom untuk menjaga konsistensi dan validitas data.

| Constraint | Fungsi |
|---|---|
| `PRIMARY KEY` | Menjadi identitas unik setiap record |
| `FOREIGN KEY` | Menghubungkan tabel dengan tabel lain |
| `NOT NULL` | Melarang kolom menyimpan nilai NULL |
| `UNIQUE` | Mencegah nilai yang sama pada kolom |
| `DEFAULT` | Memberikan nilai otomatis jika tidak ada nilai yang dimasukkan |
| `AUTO_INCREMENT` | Menghasilkan angka otomatis setiap record baru |
| `CHECK` | Membatasi nilai berdasarkan kondisi tertentu |

Contoh penggunaan:

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    status VARCHAR(20) DEFAULT 'active'
);
```

Penjelasan:

- `id`: Identitas pengguna.
- `AUTO_INCREMENT`: ID bertambah otomatis.
- `PRIMARY KEY`: ID menjadi identitas unik.
- `NOT NULL`: Nama wajib diisi.
- `UNIQUE`: Email tidak boleh duplikat.
- `DEFAULT`: Status otomatis bernilai `active` jika tidak diberikan.

### 3.6 Data Definition Language (DDL)

DDL merupakan kelompok perintah SQL yang digunakan untuk membuat dan mengubah struktur database.

#### A. CREATE

Fungsi: Membuat database atau tabel baru.

Contoh membuat tabel:

```sql
CREATE TABLE categories (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT
);
```

Contoh tersebut membuat tabel `categories` dengan tiga kolom.

#### B. SHOW TABLES

Fungsi: Menampilkan daftar tabel pada database yang sedang dipilih.

```sql
SHOW TABLES;
```

#### C. DESCRIBE

Fungsi: Melihat struktur kolom pada tabel.

```sql
DESCRIBE categories;
```

#### D. ALTER TABLE

Fungsi: Mengubah struktur tabel, seperti menambah kolom atau mengubah tipe data.

Menambahkan kolom:

```sql
ALTER TABLE categories
ADD created_at TIMESTAMP NULL;
```

Mengubah tipe data kolom:

```sql
ALTER TABLE categories
MODIFY name VARCHAR(150);
```

Menghapus kolom:

```sql
ALTER TABLE categories
DROP COLUMN created_at;
```

#### E. RENAME TABLE

Fungsi: Mengubah nama tabel.

```sql
RENAME TABLE categories TO product_categories;
```

#### F. DROP TABLE

Fungsi: Menghapus tabel beserta seluruh datanya.

```sql
DROP TABLE categories;
```

#### G. TRUNCATE TABLE

Fungsi: Menghapus seluruh isi tabel tanpa menghapus struktur tabelnya.

```sql
TRUNCATE TABLE categories;
```

Perbedaan `DROP`, `TRUNCATE`, dan `DELETE`:

| Perintah | Fungsi |
|---|---|
| `DROP TABLE` | Menghapus tabel beserta strukturnya |
| `TRUNCATE TABLE` | Menghapus seluruh data, tetapi mempertahankan struktur tabel |
| `DELETE` | Menghapus record berdasarkan kondisi atau seluruh isi tabel |

### 3.7 Data Manipulation Language (DML)

DML merupakan kelompok perintah SQL yang digunakan untuk menambahkan, mengubah, dan menghapus data dalam tabel.

#### A. INSERT

Fungsi: Menambahkan data baru ke dalam tabel.

```sql
INSERT INTO categories (name, description)
VALUES ('Elektronik', 'Produk perangkat elektronik');
```

Menambahkan beberapa data sekaligus:

```sql
INSERT INTO categories (name, description)
VALUES
('Aksesoris', 'Produk aksesoris'),
('Komputer', 'Perangkat komputer'),
('Peralatan', 'Peralatan pendukung');
```

#### B. UPDATE

Fungsi: Mengubah data yang sudah tersimpan.

```sql
UPDATE categories
SET name = 'Elektronik dan Gadget'
WHERE id = 1;
```

`WHERE` digunakan agar hanya data dengan ID 1 yang diubah.

#### C. DELETE

Fungsi: Menghapus record dari tabel.

```sql
DELETE FROM categories
WHERE id = 1;
```

Perintah tersebut menghapus kategori dengan ID 1.

**Perhatian:** Selalu periksa kondisi `WHERE` sebelum menjalankan UPDATE atau DELETE. Tanpa `WHERE`, perubahan atau penghapusan dapat berlaku pada seluruh record.

### 3.8 Data Query Language (DQL)

DQL merupakan kelompok perintah yang digunakan untuk mengambil dan menampilkan data dari database.

#### A. SELECT

Fungsi: Mengambil data dari tabel.

Menampilkan seluruh kolom:

```sql
SELECT * FROM products;
```

Menampilkan kolom tertentu:

```sql
SELECT name, price
FROM products;
```

#### B. WHERE

Fungsi: Menyaring data berdasarkan kondisi tertentu.

```sql
SELECT * FROM products
WHERE price > 100000;
```

Operator perbandingan:

| Operator | Fungsi |
|---|---|
| `=` | Sama dengan |
| `!=` atau `<>` | Tidak sama dengan |
| `>` | Lebih besar dari |
| `<` | Lebih kecil dari |
| `>=` | Lebih besar atau sama dengan |
| `<=` | Lebih kecil atau sama dengan |

#### C. AND, OR, dan NOT

Digunakan untuk menggabungkan atau membalik kondisi pencarian.

```sql
SELECT * FROM products
WHERE price > 50000 AND stock > 0;
```

```sql
SELECT * FROM products
WHERE name = 'Keyboard' OR name = 'Mouse';
```

```sql
SELECT * FROM products
WHERE NOT stock = 0;
```

#### D. ORDER BY

Fungsi: Mengurutkan hasil query.

```sql
SELECT * FROM products
ORDER BY price ASC;
```

- `ASC`: Urutan dari kecil ke besar.
- `DESC`: Urutan dari besar ke kecil.

#### E. LIMIT

Fungsi: Membatasi jumlah data yang ditampilkan.

```sql
SELECT * FROM products
LIMIT 5;
```

#### F. DISTINCT

Fungsi: Menampilkan nilai unik tanpa duplikasi.

```sql
SELECT DISTINCT category_id
FROM products;
```

#### G. LIKE

Fungsi: Mencari data berdasarkan pola teks.

```sql
SELECT * FROM products
WHERE name LIKE 'K%';
```

Pola LIKE:

- `'K%'`: Teks diawali huruf K.
- `'%K'`: Teks diakhiri huruf K.
- `'%K%'`: Teks mengandung huruf K.

#### H. BETWEEN

Fungsi: Mengambil data dalam rentang nilai tertentu.

```sql
SELECT * FROM products
WHERE price BETWEEN 50000 AND 200000;
```

#### I. IN

Fungsi: Memeriksa apakah nilai termasuk dalam beberapa pilihan.

```sql
SELECT * FROM products
WHERE category_id IN (1, 2, 3);
```

#### J. IS NULL

Fungsi: Mencari data yang memiliki nilai NULL.

```sql
SELECT * FROM products
WHERE description IS NULL;
```

Untuk mencari data yang tidak NULL:

```sql
SELECT * FROM products
WHERE description IS NOT NULL;
```

### 3.9 Aggregate Function dan Pengelompokan Data

Aggregate Function merupakan fungsi SQL untuk melakukan perhitungan terhadap sekumpulan data.

| Fungsi | Kegunaan |
|---|---|
| `COUNT()` | Menghitung jumlah record |
| `SUM()` | Menjumlahkan nilai |
| `AVG()` | Menghitung nilai rata-rata |
| `MIN()` | Mencari nilai terkecil |
| `MAX()` | Mencari nilai terbesar |

Contoh:

Menghitung jumlah produk:

```sql
SELECT COUNT(*) AS total_products
FROM products;
```

Menghitung total harga:

```sql
SELECT SUM(price) AS total_price
FROM products;
```

Menghitung harga rata-rata:

```sql
SELECT AVG(price) AS average_price
FROM products;
```

Mencari harga termurah dan termahal:

```sql
SELECT
    MIN(price) AS cheapest_price,
    MAX(price) AS highest_price
FROM products;
```

#### GROUP BY

Fungsi: Mengelompokkan data berdasarkan kolom tertentu.

```sql
SELECT category_id, COUNT(*) AS total_products
FROM products
GROUP BY category_id;
```

Query tersebut menghitung jumlah produk pada setiap kategori.

#### HAVING

Fungsi: Menyaring hasil pengelompokan yang dibuat menggunakan GROUP BY.

```sql
SELECT category_id, COUNT(*) AS total_products
FROM products
GROUP BY category_id
HAVING COUNT(*) > 2;
```

Perbedaan WHERE dan HAVING:

- `WHERE` menyaring record sebelum proses pengelompokan.
- `HAVING` menyaring hasil setelah pengelompokan.

### 3.10 Primary Key dan Foreign Key

#### Primary Key (PK)

Primary Key merupakan kolom yang digunakan sebagai identitas unik setiap record dalam tabel.

Karakteristik:

- Nilainya harus unik.
- Tidak boleh bernilai NULL.
- Setiap tabel memiliki satu primary key utama, yang dapat terdiri dari satu atau beberapa kolom.

Contoh:

```sql
id INT AUTO_INCREMENT PRIMARY KEY
```

#### Foreign Key (FK)

Foreign Key merupakan kolom yang digunakan untuk menghubungkan suatu tabel dengan tabel lain melalui referensi ke Primary Key atau kolom unik yang sesuai.

Contoh:

```sql
CREATE TABLE products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    category_id INT,
    name VARCHAR(150) NOT NULL,
    price DECIMAL(10,2),
    FOREIGN KEY (category_id)
        REFERENCES categories(id)
);
```

Pada contoh tersebut:

- `id` merupakan Primary Key tabel products.
- `category_id` merupakan Foreign Key.
- `category_id` mengacu pada `id` di tabel categories.

Foreign Key membantu menjaga referential integrity, yaitu konsistensi hubungan data antar tabel.

### 3.11 Relasi Antar Tabel

Relasi merupakan hubungan antara tabel berdasarkan kolom yang saling berkaitan.

#### A. One to One (1:1)

Satu record pada tabel pertama berhubungan dengan satu record pada tabel kedua.

Contoh:

```text
users
  |
  | 1:1
  |
user_profiles
```

Contoh: Satu pengguna memiliki satu profil.

#### B. One to Many (1:N)

Satu record pada tabel pertama dapat berhubungan dengan banyak record pada tabel kedua.

Contoh:

```text
categories
     |
     | 1:N
     |
  products
```

Contoh: Satu kategori dapat memiliki banyak produk, tetapi satu produk hanya memiliki satu kategori.

#### C. Many to Many (M:N)

Banyak record pada tabel pertama dapat berhubungan dengan banyak record pada tabel kedua.

Contoh:

```text
students
    |
    | M:N
    |
 courses
```

Untuk membuat relasi Many to Many, digunakan tabel penghubung atau pivot table.

Contoh:

```text
students
    |
student_courses
    |
courses
```

Tabel `student_courses` menyimpan `student_id` dan `course_id`.

### 3.12 JOIN

JOIN merupakan perintah SQL yang digunakan untuk menggabungkan data dari dua atau lebih tabel berdasarkan kolom yang saling berhubungan.

Misalnya, tabel `products` memiliki `category_id` yang mengacu pada tabel `categories`.

#### A. INNER JOIN

Mengambil data yang memiliki pasangan pada kedua tabel.

```sql
SELECT
    products.name AS product_name,
    categories.name AS category_name
FROM products
INNER JOIN categories
ON products.category_id = categories.id;
```

Fungsi: Menampilkan produk beserta kategori yang memiliki hubungan.

#### B. LEFT JOIN

Mengambil seluruh data dari tabel sebelah kiri dan data yang cocok dari tabel sebelah kanan.

```sql
SELECT
    products.name AS product_name,
    categories.name AS category_name
FROM products
LEFT JOIN categories
ON products.category_id = categories.id;
```

Jika tidak ditemukan pasangan kategori, kolom kategori akan bernilai NULL.

#### C. RIGHT JOIN

Mengambil seluruh data dari tabel sebelah kanan dan data yang cocok dari tabel sebelah kiri.

```sql
SELECT
    products.name AS product_name,
    categories.name AS category_name
FROM products
RIGHT JOIN categories
ON products.category_id = categories.id;
```

#### Perbedaan JOIN

| JOIN | Hasil |
|---|---|
| INNER JOIN | Hanya data yang cocok pada kedua tabel |
| LEFT JOIN | Semua data tabel kiri dan pasangan yang cocok dari tabel kanan |
| RIGHT JOIN | Semua data tabel kanan dan pasangan yang cocok dari tabel kiri |

### 3.13 Normalisasi Database

Normalisasi merupakan proses mengatur struktur tabel untuk mengurangi duplikasi data dan menjaga konsistensi database.

Tujuan normalisasi:

- Mengurangi pengulangan data.
- Mencegah inkonsistensi data.
- Mempermudah pengelolaan database.
- Menjaga hubungan antar tabel.

#### A. First Normal Form (1NF)

Syarat:

- Setiap kolom berisi satu nilai (atomic).
- Tidak ada kelompok data berulang dalam satu kolom.
- Setiap record dapat dibedakan.

Contoh tabel yang belum memenuhi 1NF:

| id | name | phone_numbers |
|---|---|---|
| 1 | Aveline | 0812, 0857 |

Perbaikan: Pisahkan setiap nomor telepon menjadi record tersendiri pada tabel yang sesuai.

#### B. Second Normal Form (2NF)

Syarat:

- Sudah memenuhi 1NF.
- Setiap atribut non-key bergantung sepenuhnya pada seluruh Primary Key, bukan hanya sebagian dari Primary Key gabungan.

Tujuan: Menghilangkan ketergantungan parsial.

#### C. Third Normal Form (3NF)

Syarat:

- Sudah memenuhi 2NF.
- Tidak terdapat ketergantungan transitif antar atribut non-key.

Tujuan: Memisahkan atribut yang tidak bergantung langsung pada Primary Key ke tabel tersendiri.

### 3.14 Perintah Tambahan SQL

#### A. AS (Alias)

Memberikan nama sementara pada kolom atau tabel.

```sql
SELECT name AS product_name
FROM products;
```

#### B. COUNT dengan GROUP BY

Menghitung jumlah data berdasarkan kelompok.

```sql
SELECT category_id, COUNT(*) AS total
FROM products
GROUP BY category_id;
```

#### C. Subquery

Subquery merupakan query yang berada di dalam query lainnya.

```sql
SELECT *
FROM products
WHERE price > (
    SELECT AVG(price)
    FROM products
);
```

Fungsi: Menampilkan produk dengan harga di atas rata-rata harga seluruh produk.

#### D. UNION

Menggabungkan hasil dari dua query SELECT dengan jumlah dan tipe kolom yang kompatibel.

```sql
SELECT name FROM products
UNION
SELECT name FROM categories;
```

`UNION` menghilangkan baris duplikat. Untuk mempertahankan duplikasi, gunakan `UNION ALL`.

#### E. INDEX

Index digunakan untuk membantu mempercepat pencarian data pada kolom tertentu.

```sql
CREATE INDEX idx_product_name
ON products(name);
```

Menghapus index:

```sql
DROP INDEX idx_product_name
ON products;
```

Index dapat mempercepat pencarian, tetapi juga membutuhkan ruang penyimpanan dan dapat menambah beban saat data ditambahkan atau diperbarui.

### 3.15 Transaction dan ACID

Transaction merupakan sekumpulan operasi database yang diperlakukan sebagai satu kesatuan.

Perintah transaction:

```sql
START TRANSACTION;

UPDATE products
SET stock = stock - 1
WHERE id = 1;

COMMIT;
```

Fungsi:

- `START TRANSACTION`: Memulai transaksi.
- `COMMIT`: Menyimpan perubahan transaksi.
- `ROLLBACK`: Membatalkan perubahan transaksi yang belum di-commit.

Contoh menggunakan ROLLBACK:

```sql
START TRANSACTION;

UPDATE products
SET stock = stock - 1
WHERE id = 1;

ROLLBACK;
```

Perubahan stok dibatalkan karena transaksi menggunakan ROLLBACK.

#### Prinsip ACID

| Prinsip | Pengertian |
|---|---|
| Atomicity | Semua operasi berhasil sebagai satu kesatuan atau dibatalkan |
| Consistency | Transaksi menjaga database tetap sesuai aturan |
| Isolation | Transaksi yang berjalan bersamaan tidak saling mengganggu secara tidak semestinya |
| Durability | Perubahan yang sudah di-commit tetap tersimpan |

### 3.16 Perbedaan SQL dan MySQL

| SQL | MySQL |
|---|---|
| Bahasa untuk mengelola database relasional | Sistem manajemen database relasional |
| Digunakan untuk menulis query | Digunakan untuk menyimpan dan mengelola data |
| Contoh: SELECT, INSERT, UPDATE | Contoh: MySQL Server |

SQL merupakan bahasa yang digunakan untuk berkomunikasi dengan MySQL.

## 4. Praktik Membuat Database Sederhana

Pada bagian ini dilakukan praktik membuat database toko dengan tabel kategori dan produk.

### 4.1 Membuat Database

```sql
CREATE DATABASE db_toko;
USE db_toko;
```

### 4.2 Membuat Tabel Categories

```sql
CREATE TABLE categories (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT
);
```

### 4.3 Membuat Tabel Products

```sql
CREATE TABLE products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    category_id INT,
    name VARCHAR(150) NOT NULL,
    description TEXT,
    price DECIMAL(10,2) NOT NULL,
    stock INT DEFAULT 0,
    FOREIGN KEY (category_id)
        REFERENCES categories(id)
);
```

### 4.4 Memasukkan Data Kategori

```sql
INSERT INTO categories (name, description)
VALUES
('Elektronik', 'Perangkat elektronik'),
('Aksesoris', 'Aksesoris komputer'),
('Komputer', 'Perangkat komputer');
```

### 4.5 Memasukkan Data Produk

```sql
INSERT INTO products
(category_id, name, description, price, stock)
VALUES
(1, 'Monitor', 'Monitor komputer', 1500000, 5),
(2, 'Keyboard', 'Keyboard mekanik', 250000, 10),
(2, 'Mouse', 'Mouse wireless', 100000, 15),
(3, 'Laptop', 'Laptop untuk bekerja', 7500000, 3);
```

### 4.6 Menampilkan Data

```sql
SELECT * FROM categories;
SELECT * FROM products;
```

### 4.7 Mengubah Data

```sql
UPDATE products
SET price = 275000
WHERE id = 2;
```

### 4.8 Menghapus Data

```sql
DELETE FROM products
WHERE id = 4;
```

### 4.9 Menggabungkan Data dengan JOIN

```sql
SELECT
    products.name AS product_name,
    categories.name AS category_name,
    products.price,
    products.stock
FROM products
INNER JOIN categories
ON products.category_id = categories.id;
```

Hasil query menampilkan nama produk, kategori, harga, dan stok dalam satu hasil.

## 5. Aktivitas Pembelajaran

Aktivitas yang dilakukan selama pembelajaran:

1. Mempelajari konsep database, DBMS, dan RDBMS.
2. Mengenal MySQL, XAMPP, dan phpMyAdmin.
3. Membuat database dan tabel menggunakan phpMyAdmin.
4. Mempelajari tipe data dan constraint pada MySQL.
5. Mempraktikkan perintah SQL DDL, DML, dan DQL.
6. Mengelola data menggunakan INSERT, SELECT, UPDATE, dan DELETE.
7. Mempelajari Primary Key dan Foreign Key.
8. Memahami relasi One to One, One to Many, dan Many to Many.
9. Mempraktikkan penggunaan INNER JOIN, LEFT JOIN, dan RIGHT JOIN.
10. Mempelajari normalisasi database dari 1NF hingga 3NF.
11. Membuat dan mengelola database sederhana menggunakan XAMPP dan phpMyAdmin.

## 6. Kesimpulan

Melalui pembelajaran database, diperoleh pemahaman mengenai konsep penyimpanan data secara terstruktur menggunakan MySQL. XAMPP digunakan sebagai lingkungan server lokal, sedangkan phpMyAdmin membantu pengelolaan database melalui antarmuka grafis.

Selain itu, dipelajari penggunaan perintah SQL untuk membuat struktur database, mengelola data, melakukan pencarian, serta menghubungkan tabel menggunakan relasi dan JOIN. Pemahaman mengenai normalisasi juga membantu menghasilkan struktur database yang lebih terorganisasi dan mengurangi duplikasi data.

Materi ini menjadi dasar dalam pengembangan aplikasi backend karena database digunakan untuk menyimpan dan mengelola informasi yang dibutuhkan oleh aplikasi.

## 7. Deliverable

- Database sederhana yang dibuat menggunakan MySQL melalui XAMPP.
- Dokumentasi struktur database dan tabel.
- Dokumentasi perintah SQL beserta fungsi dan contohnya.
- Dokumentasi Primary Key, Foreign Key, relasi tabel, dan JOIN.
- Dokumentasi normalisasi database.
- Screenshot hasil praktik pembuatan dan pengelolaan database menggunakan phpMyAdmin.