# 3.1 Fundamental Programming

## 1. Pendahuluan

Fundamental Programming merupakan pembelajaran dasar mengenai konsep dan logika pemrograman yang digunakan untuk membangun sebuah program komputer.

Pada tahap ini, pembelajaran menggunakan bahasa pemrograman **PHP (Hypertext Preprocessor)**. PHP merupakan bahasa pemrograman yang dapat digunakan untuk mengembangkan aplikasi web maupun program sederhana berbasis Command Line Interface (CLI).

Pembelajaran ini berfokus pada pemahaman konsep dasar pemrograman, penerapan logika, penggunaan function, serta penanganan kesalahan dalam program.

## 2. Tujuan Pembelajaran

Peserta mampu memahami konsep dasar pemrograman dan menerapkannya untuk membangun program sederhana.

Setelah menyelesaikan pembelajaran, peserta diharapkan mampu:

1. Memahami penggunaan variabel dan konstanta.
2. Mengenali tipe data dan menggunakan operator.
3. Menerapkan percabangan dan perulangan.
4. Membuat serta menggunakan function dengan parameter.
5. Memahami dan menerapkan error handling dasar.
6. Menggunakan tools dan lingkungan pengembangan untuk menjalankan program PHP.
7. Menerapkan konsep dasar pemrograman ke dalam program sederhana berbasis CLI.

## 3. Materi Pembelajaran

### 3.1 Variabel dan Konstanta

#### A. Variabel

**Pengertian**

Variabel merupakan tempat untuk menyimpan data atau nilai yang dapat digunakan dan diubah selama program berjalan.

Dalam PHP, variabel diawali dengan tanda `$`.

**Contoh kode:**

```php
<?php

$nama = "Aveline";
$umur = 18;
$harga = 50000;

echo $nama;
echo $umur;
echo $harga;
```

**Penjelasan kode:**

- `$nama = "Aveline";` menyimpan teks Aveline ke dalam variabel nama.
- `$umur = 18;` menyimpan angka 18 ke dalam variabel umur.
- `$harga = 50000;` menyimpan nilai 50000 ke dalam variabel harga.
- `echo` digunakan untuk menampilkan nilai ke layar.

**Hasil output:**

```text
Aveline
18
50000
```

#### B. Konstanta

**Pengertian**

Konstanta merupakan tempat untuk menyimpan nilai yang tidak dapat diubah setelah didefinisikan.

Dalam PHP, konstanta dapat dibuat menggunakan fungsi `define()` atau keyword `const`.

**Contoh kode:**

```php
<?php

define("NAMA_TOKO", "Aveline Store");
const PAJAK = 0.10;

echo NAMA_TOKO;
echo PAJAK;
```

**Penjelasan kode:**

- `define()` digunakan untuk mendefinisikan konstanta.
- `NAMA_TOKO` menyimpan nama toko.
- `const PAJAK` mendefinisikan konstanta pajak sebesar 10%.
- Nilai konstanta tidak dapat diubah melalui assignment biasa.

**Hasil output:**

```text
Aveline Store
0.1
```

**Perbedaan variabel dan konstanta:**

| Variabel | Konstanta |
|---|---|
| Nilainya dapat diubah | Nilainya tetap |
| Diawali tanda `$` | Tidak menggunakan `$` |
| Contoh: `$harga` | Contoh: `PAJAK` |

### 3.2 Tipe Data dan Operator

#### A. Tipe Data

**Pengertian**

Tipe data merupakan jenis nilai yang dapat disimpan dan digunakan dalam sebuah variabel.

PHP memiliki beberapa tipe data dasar, antara lain:

| Tipe Data | Pengertian | Contoh |
|---|---|---|
| String | Data berupa teks | `"Aveline"` |
| Integer | Bilangan bulat | `100` |
| Float | Bilangan desimal | `99.5` |
| Boolean | Nilai benar atau salah | `true`, `false` |
| Array | Kumpulan beberapa nilai | `["Baju", "Celana"]` |
| NULL | Variabel tanpa nilai | `null` |

**Contoh kode:**

```php
<?php

$nama = "Baju Kemeja";
$harga = 75000;
$diskon = 0.15;
$tersedia = true;
$kategori = ["Fashion", "Pria", "Wanita"];
$deskripsi = null;

var_dump($nama);
var_dump($harga);
var_dump($diskon);
var_dump($tersedia);
var_dump($kategori);
var_dump($deskripsi);
```

**Penjelasan kode:**

- `var_dump()` digunakan untuk menampilkan nilai sekaligus tipe datanya.
- `$nama` memiliki tipe data String.
- `$harga` memiliki tipe data Integer.
- `$diskon` memiliki tipe data Float.
- `$tersedia` memiliki tipe data Boolean.
- `$kategori` memiliki tipe data Array.
- `$deskripsi` memiliki tipe data NULL.

#### B. Operator

**Pengertian**

Operator merupakan simbol yang digunakan untuk melakukan operasi terhadap nilai atau variabel.

Jenis-jenis operator dalam PHP:

**1. Operator Aritmatika**

Digunakan untuk melakukan perhitungan matematika.

| Operator | Fungsi | Contoh |
|---|---|---|
| `+` | Penjumlahan | `10 + 5` |
| `-` | Pengurangan | `10 - 5` |
| `*` | Perkalian | `10 * 5` |
| `/` | Pembagian | `10 / 5` |
| `%` | Modulus atau sisa bagi | `10 % 3` |
| `**` | Pangkat | `2 ** 3` |

Contoh:

```php
<?php

$harga = 50000;
$jumlah = 2;

$total = $harga * $jumlah;

echo "Total harga: Rp" . $total;
```

Hasil:

```text
Total harga: Rp100000
```

**2. Operator Perbandingan**

Digunakan untuk membandingkan dua nilai dan menghasilkan Boolean (`true` atau `false`).

| Operator | Fungsi |
|---|---|
| `==` | Sama dengan berdasarkan nilai |
| `===` | Sama dengan berdasarkan nilai dan tipe data |
| `!=` | Tidak sama dengan |
| `>` | Lebih besar dari |
| `<` | Lebih kecil dari |
| `>=` | Lebih besar atau sama dengan |
| `<=` | Lebih kecil atau sama dengan |

Contoh:

```php
<?php

$umur = 18;

var_dump($umur >= 17);
```

Hasil:

```text
bool(true)
```

**3. Operator Logika**

Digunakan untuk menggabungkan atau membalikkan kondisi.

| Operator | Fungsi |
|---|---|
| `&&` | AND, kedua kondisi harus benar |
| `||` | OR, salah satu kondisi benar |
| `!` | NOT, membalikkan nilai Boolean |

Contoh:

```php
<?php

$umur = 18;
$memilikiKTP = true;

if ($umur >= 17 && $memilikiKTP) {
    echo "Boleh mendaftar";
}
```

Hasil:

```text
Boleh mendaftar
```

**4. Operator Assignment**

Digunakan untuk memberikan atau memperbarui nilai variabel.

| Operator | Fungsi |
|---|---|
| `=` | Memberikan nilai |
| `+=` | Menambahkan nilai |
| `-=` | Mengurangi nilai |
| `*=` | Mengalikan nilai |
| `/=` | Membagi nilai |

Contoh:

```php
<?php

$total = 10000;
$total += 5000;

echo $total;
```

Hasil:

```text
15000
```

### 3.3 Percabangan dan Perulangan

#### A. Percabangan (Conditional Statement)

**Pengertian**

Percabangan merupakan struktur pemrograman yang digunakan untuk menentukan tindakan berdasarkan kondisi tertentu.

Jenis percabangan dalam PHP:

**1. If**

Digunakan untuk menjalankan kode jika suatu kondisi bernilai benar.

```php
<?php

$nilai = 85;

if ($nilai >= 75) {
    echo "Lulus";
}
```

**Hasil:**

```text
Lulus
```

**2. If-Else**

Digunakan untuk menentukan dua kemungkinan berdasarkan kondisi.

```php
<?php

$nilai = 60;

if ($nilai >= 75) {
    echo "Lulus";
} else {
    echo "Tidak Lulus";
}
```

**Hasil:**

```text
Tidak Lulus
```

**3. If-Elseif-Else**

Digunakan ketika terdapat lebih dari dua kondisi yang perlu diperiksa.

```php
<?php

$nilai = 85;

if ($nilai >= 90) {
    echo "Grade A";
} elseif ($nilai >= 80) {
    echo "Grade B";
} elseif ($nilai >= 70) {
    echo "Grade C";
} else {
    echo "Grade D";
}
```

**Hasil:**

```text
Grade B
```

**4. Switch-Case**

Digunakan untuk memilih tindakan berdasarkan nilai tertentu.

```php
<?php

$menu = 1;

switch ($menu) {
    case 1:
        echo "Menu Produk";
        break;

    case 2:
        echo "Menu Keranjang";
        break;

    default:
        echo "Menu tidak tersedia";
}
```

**Hasil:**

```text
Menu Produk
```

Keterangan:
- `case` menentukan pilihan kondisi.
- `break` menghentikan proses switch.
- `default` dijalankan jika tidak ada kondisi yang cocok.

#### B. Perulangan (Looping)

**Pengertian**

Perulangan merupakan struktur pemrograman yang digunakan untuk menjalankan kode secara berulang selama kondisi tertentu terpenuhi.

Jenis perulangan dalam PHP:

**1. For**

Digunakan ketika jumlah perulangan sudah diketahui.

```php
<?php

for ($i = 1; $i <= 5; $i++) {
    echo "Perulangan ke-" . $i . PHP_EOL;
}
```

Hasil:

```text
Perulangan ke-1
Perulangan ke-2
Perulangan ke-3
Perulangan ke-4
Perulangan ke-5
```

Keterangan:
- `$i = 1` merupakan nilai awal.
- `$i <= 5` merupakan kondisi perulangan.
- `$i++` menambahkan nilai `$i` sebanyak satu setiap perulangan.
- `PHP_EOL` digunakan untuk membuat baris baru pada output CLI.

**2. While**

Digunakan untuk menjalankan perulangan selama kondisi bernilai benar.

```php
<?php

$i = 1;

while ($i <= 3) {
    echo "Angka: " . $i . PHP_EOL;
    $i++;
}
```

**3. Do-While**

Digunakan untuk menjalankan kode minimal satu kali sebelum kondisi diperiksa.

```php
<?php

$i = 1;

do {
    echo "Angka: " . $i . PHP_EOL;
    $i++;
} while ($i <= 3);
```

**4. Foreach**

Digunakan untuk melakukan perulangan pada setiap elemen array.

```php
<?php

$produk = ["Baju", "Celana", "Sepatu"];

foreach ($produk as $item) {
    echo $item . PHP_EOL;
}
```

Hasil:

```text
Baju
Celana
Sepatu
```

### 3.4 Function dan Parameter

#### A. Function

**Pengertian**

Function merupakan sekumpulan kode program yang dibuat untuk menjalankan tugas tertentu dan dapat dipanggil kembali ketika dibutuhkan.

Function membantu membuat program lebih terstruktur, mengurangi pengulangan kode, dan memudahkan pemeliharaan program.

**Contoh kode:**

```php
<?php

function tampilkanSalam()
{
    echo "Selamat datang di Aveline Store!";
}

tampilkanSalam();
```

**Hasil:**

```text
Selamat datang di Aveline Store!
```

#### B. Parameter dan Argument

**Pengertian**

- Parameter merupakan variabel yang ditulis pada saat mendefinisikan function.
- Argument merupakan nilai yang diberikan ketika function dipanggil.

**Contoh kode:**

```php
<?php

function sapaPengguna($nama)
{
    echo "Halo, " . $nama;
}

sapaPengguna("Aveline");
```

**Penjelasan:**

- `$nama` merupakan parameter.
- `"Aveline"` merupakan argument.
- `sapaPengguna()` merupakan pemanggilan function.

**Hasil:**

```text
Halo, Aveline
```

#### C. Return Value

**Pengertian**

Return merupakan perintah untuk mengembalikan hasil dari sebuah function agar dapat digunakan kembali dalam program.

**Contoh kode:**

```php
<?php

function hitungTotal($harga, $jumlah)
{
    return $harga * $jumlah;
}

$total = hitungTotal(50000, 2);

echo "Total: Rp" . $total;
```

**Hasil:**

```text
Total: Rp100000
```

Keterangan:
- `$harga` dan `$jumlah` merupakan parameter.
- `return` mengembalikan hasil perkalian.
- `hitungTotal(50000, 2)` merupakan pemanggilan function dengan argument.
- Hasil function disimpan ke variabel `$total`.

### 3.5 Error Handling Dasar

**Pengertian**

Error handling merupakan mekanisme untuk menangani kesalahan yang terjadi saat program berjalan agar program dapat memberikan respons yang sesuai dan tidak berhenti secara tidak terkendali.

Dalam PHP, salah satu cara menangani exception adalah menggunakan `try`, `catch`, dan `throw`.

**1. Try-Catch**

- `try` digunakan untuk menjalankan kode yang berpotensi menghasilkan exception.
- `catch` digunakan untuk menangkap dan menangani exception.

Contoh:

```php
<?php

try {
    $hasil = 10 / 0;

    echo $hasil;

} catch (DivisionByZeroError $e) {
    echo "Terjadi kesalahan: pembagian dengan nol!";
}
```

**Hasil:**

```text
Terjadi kesalahan: pembagian dengan nol!
```

**2. Throw**

Throw digunakan untuk melempar exception ketika kondisi tertentu tidak terpenuhi.

Contoh:

```php
<?php

$stok = 0;

try {
    if ($stok <= 0) {
        throw new Exception("Stok produk habis!");
    }

    echo "Produk tersedia";

} catch (Exception $e) {
    echo $e->getMessage();
}
```

**Hasil:**

```text
Stok produk habis!
```

**3. Error dan Exception**

Keduanya merupakan jenis masalah yang dapat terjadi saat program berjalan.

- Error merupakan masalah pada tingkat bahasa atau runtime PHP.
- Exception merupakan kondisi pengecualian yang dapat dilempar dan ditangani menggunakan mekanisme exception handling.

### 3.6 Penggunaan Tools dan Lingkungan Pengembangan

**Pengertian**

Lingkungan pengembangan merupakan kumpulan perangkat lunak dan tools yang digunakan untuk menulis, menjalankan, menguji, serta mengelola kode program.

Tools yang digunakan selama pembelajaran:

| Tools | Fungsi |
|---|---|
| Visual Studio Code | Editor untuk menulis dan mengelola kode PHP |
| PHP | Bahasa pemrograman yang digunakan |
| PowerShell | Terminal untuk menjalankan perintah |
| Git | Version Control System untuk mencatat perubahan kode |
| GitHub | Platform untuk menyimpan repository secara online |

**Langkah menjalankan program PHP:**

1. Membuat file dengan ekstensi `.php`.
2. Menulis kode program menggunakan Visual Studio Code.
3. Membuka terminal pada folder project.
4. Menjalankan program menggunakan perintah PHP.

Contoh:

```bash
php nama_file.php
```

Perintah tersebut digunakan untuk menjalankan file PHP melalui terminal.

Untuk memeriksa versi PHP:

```bash
php -v
```

Untuk memeriksa apakah PHP sudah tersedia:

```bash
php --version
```

## 4. Praktik dan Implementasi

### Mini Project: Aveline Store

**Deskripsi Project**

Aveline Store merupakan program sederhana berbasis Command Line Interface (CLI) yang dibuat menggunakan PHP.

Program ini menerapkan konsep dasar pemrograman untuk mengelola informasi produk dan melakukan transaksi sederhana melalui terminal.

**Fitur Program:**

1. Menampilkan daftar produk.
2. Menampilkan harga dan informasi produk.
3. Memilih produk yang ingin dibeli.
4. Menghitung total harga berdasarkan jumlah pembelian.
5. Menghitung transaksi sederhana.
6. Menampilkan hasil transaksi.

**Konsep Pemrograman yang Diterapkan:**

| Konsep | Implementasi |
|---|---|
| Variabel | Menyimpan nama, harga, stok, dan jumlah produk |
| Konstanta | Menyimpan nilai tetap seperti nama toko |
| Tipe Data | Menggunakan String, Integer, Float, Boolean, dan Array |
| Operator | Menghitung total harga dan melakukan perbandingan |
| Percabangan | Memeriksa pilihan menu dan ketersediaan stok |
| Perulangan | Menampilkan daftar produk dan mengulang menu |
| Function | Memisahkan proses tampilan produk dan perhitungan transaksi |
| Parameter | Mengirimkan harga dan jumlah ke function |
| Return | Mengembalikan hasil perhitungan |
| Error Handling | Menangani input atau kondisi transaksi yang tidak sesuai |

**Contoh Struktur Program:**

```php
<?php

define("NAMA_TOKO", "Aveline Store");

$produk = [
    [
        "nama" => "Baju Kemeja",
        "harga" => 75000,
        "stok" => 10
    ],
    [
        "nama" => "Celana Jeans",
        "harga" => 120000,
        "stok" => 5
    ]
];

function tampilkanProduk($produk)
{
    foreach ($produk as $index => $item) {
        echo ($index + 1) . ". "
            . $item["nama"]
            . " - Rp" . $item["harga"]
            . " (Stok: " . $item["stok"] . ")"
            . PHP_EOL;
    }
}

function hitungTotal($harga, $jumlah)
{
    return $harga * $jumlah;
}

echo "=== " . NAMA_TOKO . " ===" . PHP_EOL;

tampilkanProduk($produk);

$total = hitungTotal($produk[0]["harga"], 2);

echo "Total pembelian: Rp" . $total . PHP_EOL;
```

**Contoh Output:**

```text
=== Aveline Store ===
1. Baju Kemeja - Rp75000 (Stok: 10)
2. Celana Jeans - Rp120000 (Stok: 5)
Total pembelian: Rp150000
```

*Catatan: Kode di atas merupakan contoh sederhana penerapan konsep dasar. Implementasi mini project dapat memiliki fitur tambahan sesuai hasil praktik.*

## 5. Aktivitas Pembelajaran

Aktivitas yang dilakukan selama pembelajaran:

1. Mempelajari konsep dasar pemrograman menggunakan bahasa PHP.
2. Mengerjakan latihan sederhana untuk setiap materi.
3. Mempelajari penggunaan variabel, konstanta, tipe data, dan operator.
4. Menerapkan percabangan dan perulangan untuk mengatur alur program.
5. Membuat function dengan parameter dan return value.
6. Mempelajari error handling menggunakan try-catch dan throw.
7. Menggunakan Visual Studio Code dan terminal untuk menjalankan program PHP.
8. Membuat mini project Aveline Store berbasis CLI.
9. Melakukan pengujian dan memperbaiki kesalahan program.
10. Mendokumentasikan hasil pembelajaran dan praktik.

## 6. Deliverable

Deliverable dari pembelajaran Fundamental Programming adalah:

**Program sederhana berbasis Command Line Interface (CLI)** yang menerapkan konsep dasar pemrograman menggunakan PHP.

Program yang dibuat adalah mini project **Aveline Store**, dengan penerapan variabel, konstanta, tipe data, operator, percabangan, perulangan, function, parameter, return value, dan error handling dasar.

Dokumentasi pembelajaran juga mencakup materi, contoh kode, hasil praktik, serta penjelasan penerapan konsep dalam program.

## 7. Kriteria Penyelesaian

Pembelajaran Fundamental Programming dinyatakan selesai apabila peserta mampu:

1. Menggunakan variabel dan konstanta untuk menyimpan data.
2. Memahami serta menerapkan tipe data dan operator.
3. Menggunakan percabangan untuk menentukan alur program.
4. Menggunakan perulangan untuk menjalankan instruksi secara berulang.
5. Membuat dan menggunakan function.
6. Memahami penggunaan parameter dan return value.
7. Menangani kesalahan sederhana menggunakan error handling.
8. Menjalankan program PHP melalui terminal.
9. Membuat program CLI sederhana yang dapat berjalan sesuai fungsinya.
10. Melakukan pengujian dan memperbaiki kesalahan program.

## 8. Kesimpulan

Melalui pembelajaran Fundamental Programming, peserta memperoleh pemahaman mengenai konsep dasar dan logika pemrograman menggunakan PHP.

Materi yang dipelajari menjadi dasar untuk memahami pengembangan aplikasi backend, terutama dalam pengolahan data, pengaturan alur program, pemisahan proses menggunakan function, dan penanganan kesalahan.

Penerapan materi melalui mini project Aveline Store membantu peserta memahami bagaimana konsep dasar pemrograman digunakan untuk membangun program sederhana yang dapat dijalankan melalui Command Line Interface (CLI).

Pembelajaran ini menjadi landasan untuk melanjutkan materi berikutnya, yaitu Database dan pengembangan REST API menggunakan Laravel.