# 3.5 OOP & Backend Architecture — PHP dan Laravel

## 1. Pendahuluan

Object-Oriented Programming (OOP) merupakan paradigma pemrograman yang menggunakan konsep objek untuk menyusun dan mengelola kode program.

Dalam pengembangan backend, OOP membantu developer membuat kode yang lebih terstruktur, mudah digunakan kembali, dan mudah dikembangkan.

Selain OOP, Backend Architecture merupakan konsep penyusunan struktur aplikasi backend agar setiap bagian memiliki tanggung jawab yang jelas.

Pada pembelajaran ini, digunakan PHP untuk mempelajari konsep OOP dan Laravel untuk menerapkan arsitektur backend menggunakan pola MVC serta pemisahan layer Controller, Service, dan Repository.

Hasil akhir pembelajaran adalah melakukan refactoring aplikasi Laravel agar kode lebih modular dan memiliki pemisahan tanggung jawab.

---

## 2. Tujuan Pembelajaran

Setelah menyelesaikan materi ini, peserta diharapkan mampu:

1. Memahami konsep dasar Object-Oriented Programming.
2. Memahami dan menerapkan Class dan Object.
3. Menerapkan Encapsulation, Inheritance, dan Polymorphism.
4. Memahami Abstraction dan Interface.
5. Memahami dan menerapkan prinsip SOLID.
6. Memahami pola arsitektur MVC.
7. Memahami fungsi Controller, Service, dan Repository.
8. Melakukan refactoring agar struktur aplikasi lebih modular.
9. Memisahkan proses bisnis, akses database, dan penanganan request.

---

# BAGIAN 1 — OBJECT-ORIENTED PROGRAMMING (OOP)

## 3. Pengertian OOP

Object-Oriented Programming (OOP) adalah paradigma pemrograman yang mengorganisasi program berdasarkan objek.

Objek merupakan sesuatu yang memiliki:
- **Property:** Data atau karakteristik yang dimiliki objek.
- **Method:** Fungsi atau perilaku yang dapat dilakukan objek.

Contoh sederhana:

Dalam kehidupan sehari-hari, terdapat objek bernama Mobil.

| Property | Method |
|---|---|
| Merek | Menyalakan mesin |
| Warna | Mematikan mesin |
| Kecepatan | Menambah kecepatan |

Dalam pemrograman, konsep tersebut dapat diterapkan menggunakan Class dan Object.

### 3.1 Kelebihan OOP

1. **Reusable:** Kode dapat digunakan kembali.
2. **Modular:** Program dibagi menjadi bagian-bagian yang lebih terorganisasi.
3. **Maintainable:** Kode lebih mudah diperbaiki dan dikembangkan.
4. **Scalable:** Struktur program lebih mudah dikembangkan ketika kebutuhan bertambah.
5. **Encapsulation:** Data dan perilaku dapat dikelola dalam satu objek.

---

## 4. Class dan Object

### 4.1 Pengertian Class

Class adalah blueprint atau cetak biru yang digunakan untuk membuat objek.

Class menentukan property dan method yang akan dimiliki oleh objek.

Contoh:

```php
<?php

class Mobil
{
    public $merek;
    public $warna;

    public function berjalan()
    {
        return "Mobil sedang berjalan";
    }
}
```

Penjelasan:
- `class Mobil`: Membuat class dengan nama Mobil.
- `$merek` dan `$warna`: Property yang dimiliki class.
- `public`: Menentukan bahwa property atau method dapat diakses dari luar class.
- `berjalan()`: Method yang menggambarkan perilaku mobil.
- `return`: Mengembalikan hasil dari method.

### 4.2 Pengertian Object

Object adalah hasil atau instance dari sebuah class.

Satu class dapat digunakan untuk membuat banyak objek dengan data yang berbeda.

Contoh:

```php
<?php

$mobil1 = new Mobil();

$mobil1->merek = "Toyota";
$mobil1->warna = "Hitam";

echo $mobil1->merek;
echo $mobil1->berjalan();
```

Penjelasan:
- `new Mobil()`: Membuat objek baru dari class Mobil.
- `$mobil1`: Variabel yang menyimpan objek.
- `->`: Digunakan untuk mengakses property atau method milik objek.
- `echo`: Menampilkan hasil ke layar.

**Hasil output:**

```text
Toyota
Mobil sedang berjalan
```

### 4.3 Perbedaan Class dan Object

| Class | Object |
|---|---|
| Cetak biru | Hasil dari class |
| Mendefinisikan property dan method | Memiliki nilai property dan dapat menjalankan method |
| Belum menjadi objek tertentu | Merupakan instance dari class |

Analogi: Class adalah desain mobil, sedangkan object adalah mobil yang dibuat berdasarkan desain tersebut.

---

## 5. Constructor dan Destructor

### 5.1 Constructor

Constructor adalah method khusus yang otomatis dijalankan ketika objek dibuat.

Dalam PHP, constructor ditulis menggunakan `__construct()`.

Contoh:

```php
<?php

class Mahasiswa
{
    public $nama;

    public function __construct($nama)
    {
        $this->nama = $nama;
    }

    public function perkenalan()
    {
        return "Halo, nama saya " . $this->nama;
    }
}

$mahasiswa = new Mahasiswa("Aveline");

echo $mahasiswa->perkenalan();
```

Penjelasan:
- `__construct()`: Method yang otomatis dipanggil ketika objek dibuat.
- `$nama`: Parameter yang diterima constructor.
- `$this`: Mengacu pada objek yang sedang digunakan.
- `$this->nama`: Property nama milik objek tersebut.

**Hasil output:**

```text
Halo, nama saya Aveline
```

### 5.2 Destructor

Destructor adalah method khusus yang dijalankan ketika objek dihancurkan atau ketika proses objek berakhir.

Dalam PHP, destructor ditulis menggunakan `__destruct()`.

Contoh:

```php
<?php

class Contoh
{
    public function __destruct()
    {
        echo "Objek telah selesai digunakan";
    }
}

$data = new Contoh();
```

**Hasil output saat objek dihancurkan:**

```text
Objek telah selesai digunakan
```

Constructor biasanya digunakan untuk inisialisasi objek, sedangkan destructor dapat digunakan untuk proses pembersihan ketika objek selesai digunakan.

---

# BAGIAN 2 — EMPAT PILAR OOP

## 6. Encapsulation

### 6.1 Pengertian Encapsulation

Encapsulation adalah konsep OOP yang digunakan untuk membungkus data dan method dalam sebuah class serta mengatur akses terhadap data tersebut.

Tujuannya adalah melindungi data agar tidak dapat diubah secara sembarangan dari luar class.

Dalam PHP, Encapsulation menggunakan access modifier:

| Modifier | Keterangan |
|---|---|
| `public` | Dapat diakses dari mana saja |
| `protected` | Dapat diakses dari class itu sendiri dan turunannya |
| `private` | Hanya dapat diakses dari class itu sendiri |

### 6.2 Contoh Encapsulation

```php
<?php

class BankAccount
{
    private $saldo = 100000;

    public function getSaldo()
    {
        return $this->saldo;
    }

    public function tambahSaldo($jumlah)
    {
        if ($jumlah > 0) {
            $this->saldo += $jumlah;
        }
    }
}

$rekening = new BankAccount();

$rekening->tambahSaldo(50000);

echo $rekening->getSaldo();
```

Penjelasan:
- `$saldo` menggunakan `private`, sehingga tidak bisa diakses langsung dari luar class.
- `getSaldo()` digunakan untuk membaca saldo.
- `tambahSaldo()` digunakan untuk mengubah saldo melalui method yang sudah disediakan.
- Pemeriksaan `$jumlah > 0` mencegah penambahan saldo dengan nilai negatif atau nol.

**Hasil output:**

```text
150000
```

Jika mencoba:

```php
echo $rekening->saldo;
```

Akan terjadi error karena property `$saldo` bersifat `private`.

### 6.3 Getter dan Setter

Getter adalah method untuk mengambil nilai property, sedangkan Setter adalah method untuk mengubah nilai property.

Contoh:

```php
<?php

class Hewan
{
    private $nama;

    public function setNama($nama)
    {
        $this->nama = $nama;
    }

    public function getNama()
    {
        return $this->nama;
    }
}

$kucing = new Hewan();

$kucing->setNama("Mochi");

echo $kucing->getNama();
```

**Hasil output:**

```text
Mochi
```

Getter dan Setter membantu mengontrol bagaimana data dibaca dan diubah.

---

## 7. Inheritance

### 7.1 Pengertian Inheritance

Inheritance atau pewarisan adalah konsep OOP yang memungkinkan sebuah class mewarisi property dan method dari class lain.

Class yang memberikan warisan disebut Parent Class, sedangkan class yang menerima warisan disebut Child Class.

Tujuannya adalah mengurangi pengulangan kode dan memungkinkan penggunaan kembali fitur dari class lain.

### 7.2 Contoh Inheritance

```php
<?php

class Hewan
{
    public function makan()
    {
        return "Hewan sedang makan";
    }
}

class Kucing extends Hewan
{
    public function bersuara()
    {
        return "Meow!";
    }
}

$kucing = new Kucing();

echo $kucing->makan();
echo $kucing->bersuara();
```

Penjelasan:
- `Hewan`: Parent Class.
- `Kucing`: Child Class.
- `extends`: Digunakan untuk mewarisi class lain.
- `Kucing` dapat menggunakan method `makan()` dari class `Hewan`.
- `bersuara()` merupakan method tambahan milik class `Kucing`.

**Hasil output:**

```text
Hewan sedang makan
Meow!
```

### 7.3 Method Overriding

Method Overriding adalah kondisi ketika Child Class membuat ulang method yang sudah dimiliki Parent Class dengan implementasi berbeda.

Contoh:

```php
<?php

class Hewan
{
    public function bersuara()
    {
        return "Hewan mengeluarkan suara";
    }
}

class Kucing extends Hewan
{
    public function bersuara()
    {
        return "Meow!";
    }
}

$kucing = new Kucing();

echo $kucing->bersuara();
```

**Hasil output:**

```text
Meow!
```

Method `bersuara()` milik Kucing menggantikan implementasi method yang diwarisi dari Hewan.

---

## 8. Polymorphism

### 8.1 Pengertian Polymorphism

Polymorphism adalah konsep OOP yang memungkinkan method dengan nama atau kontrak yang sama memiliki perilaku berbeda berdasarkan objek yang menggunakannya.

Contohnya, beberapa jenis hewan memiliki method `bersuara()`, tetapi setiap hewan menghasilkan suara yang berbeda.

### 8.2 Contoh Polymorphism

```php
<?php

interface Hewan
{
    public function bersuara();
}

class Kucing implements Hewan
{
    public function bersuara()
    {
        return "Meow!";
    }
}

class Anjing implements Hewan
{
    public function bersuara()
    {
        return "Guk guk!";
    }
}

$hewan1 = new Kucing();
$hewan2 = new Anjing();

echo $hewan1->bersuara();
echo $hewan2->bersuara();
```

**Hasil output:**

```text
Meow!
Guk guk!
```

Kedua class memiliki method `bersuara()`, tetapi hasilnya berbeda.

Inilah yang disebut Polymorphism.

---

## 9. Abstraction

### 9.1 Pengertian Abstraction

Abstraction adalah konsep OOP yang menyembunyikan detail implementasi dan hanya menampilkan bagian penting yang perlu digunakan.

Tujuannya adalah membuat penggunaan suatu class lebih sederhana tanpa harus mengetahui seluruh proses internalnya.

Dalam PHP, abstraction dapat diterapkan menggunakan Abstract Class dan Interface.

### 9.2 Abstract Class

Abstract Class adalah class yang tidak dapat dibuat menjadi objek secara langsung dan dapat memiliki abstract method maupun method biasa.

Contoh:

```php
<?php

abstract class Kendaraan
{
    abstract public function berjalan();

    public function berhenti()
    {
        return "Kendaraan berhenti";
    }
}

class Mobil extends Kendaraan
{
    public function berjalan()
    {
        return "Mobil sedang berjalan";
    }
}

$mobil = new Mobil();

echo $mobil->berjalan();
echo $mobil->berhenti();
```

Penjelasan:
- `abstract class`: Mendefinisikan class abstrak.
- `abstract public function`: Mendefinisikan method tanpa isi implementasi.
- Child Class wajib mengimplementasikan abstract method tersebut.
- `berhenti()` merupakan method biasa yang dapat diwarisi.

**Hasil output:**

```text
Mobil sedang berjalan
Kendaraan berhenti
```

---

## 10. Interface

### 10.1 Pengertian Interface

Interface adalah kontrak yang menentukan method apa saja yang wajib diimplementasikan oleh class yang menggunakannya.

Interface hanya menentukan struktur method, sedangkan implementasinya dibuat di dalam class.

Di PHP, interface digunakan dengan keyword `interface` dan diterapkan menggunakan `implements`.

### 10.2 Contoh Interface

```php
<?php

interface Pembayaran
{
    public function bayar($jumlah);
}

class PembayaranTransfer implements Pembayaran
{
    public function bayar($jumlah)
    {
        return "Pembayaran transfer sebesar " . $jumlah;
    }
}

class PembayaranQRIS implements Pembayaran
{
    public function bayar($jumlah)
    {
        return "Pembayaran QRIS sebesar " . $jumlah;
    }
}

$transfer = new PembayaranTransfer();
$qris = new PembayaranQRIS();

echo $transfer->bayar(100000);
echo $qris->bayar(50000);
```

**Hasil output:**

```text
Pembayaran transfer sebesar 100000
Pembayaran QRIS sebesar 50000
```

Penjelasan:
- `interface Pembayaran`: Membuat kontrak pembayaran.
- `bayar($jumlah)`: Method yang wajib tersedia.
- `implements Pembayaran`: Menandakan class mengikuti kontrak interface.
- Setiap class dapat memiliki implementasi pembayaran yang berbeda.

### 10.3 Perbedaan Abstract Class dan Interface

| Abstract Class | Interface |
|---|---|
| Menggunakan `abstract class` | Menggunakan `interface` |
| Dapat memiliki property dan method dengan implementasi | Mendefinisikan kontrak method |
| Diwariskan menggunakan `extends` | Digunakan menggunakan `implements` |
| Sebuah class hanya dapat mewarisi satu class | Sebuah class dapat mengimplementasikan beberapa interface |

**Kesimpulan:** Abstract Class digunakan ketika beberapa class memiliki dasar atau perilaku bersama, sedangkan Interface digunakan untuk menentukan kontrak yang harus dipenuhi oleh class.

---

# BAGIAN 3 — PRINSIP SOLID

## 11. Pengertian SOLID

SOLID merupakan kumpulan lima prinsip dalam Object-Oriented Programming yang digunakan untuk membuat kode lebih terstruktur, fleksibel, dan mudah dikembangkan.

SOLID terdiri dari:

1. Single Responsibility Principle (SRP).
2. Open/Closed Principle (OCP).
3. Liskov Substitution Principle (LSP).
4. Interface Segregation Principle (ISP).
5. Dependency Inversion Principle (DIP).

### 11.1 Single Responsibility Principle (SRP)

**Pengertian:**

Sebuah class sebaiknya hanya memiliki satu tanggung jawab utama.

Tujuannya agar perubahan pada satu fungsi tidak menyebabkan banyak bagian kode ikut berubah.

Contoh:

```php
<?php

class Laporan
{
    public function buatLaporan()
    {
        return "Laporan berhasil dibuat";
    }
}

class LaporanPrinter
{
    public function cetak()
    {
        return "Laporan berhasil dicetak";
    }
}
```

Penjelasan:
- `Laporan` bertanggung jawab membuat laporan.
- `LaporanPrinter` bertanggung jawab mencetak laporan.
- Kedua tanggung jawab dipisahkan ke class berbeda.

Jika pembuatan laporan berubah, class printer tidak perlu ikut diubah.

### 11.2 Open/Closed Principle (OCP)

**Pengertian:**

Class sebaiknya terbuka untuk pengembangan (extension), tetapi tertutup untuk perubahan (modification) pada kode yang sudah ada.

Artinya, fitur baru sebaiknya dapat ditambahkan tanpa harus mengubah banyak kode yang sudah berjalan.

Contoh:

```php
<?php

interface Diskon
{
    public function hitung($harga);
}

class DiskonMember implements Diskon
{
    public function hitung($harga)
    {
        return $harga * 0.9;
    }
}

class DiskonPromo implements Diskon
{
    public function hitung($harga)
    {
        return $harga * 0.8;
    }
}
```

Penjelasan:
- `Diskon` menjadi kontrak perhitungan diskon.
- `DiskonMember` memberikan diskon 10%.
- `DiskonPromo` memberikan diskon 20%.
- Jenis diskon baru dapat ditambahkan dengan membuat class baru yang mengimplementasikan interface tersebut.

### 11.3 Liskov Substitution Principle (LSP)

**Pengertian:**

Objek dari Child Class harus dapat menggantikan objek Parent Class tanpa merusak perilaku program yang diharapkan.

Contoh:

```php
<?php

class Kendaraan
{
    public function berjalan()
    {
        return "Kendaraan berjalan";
    }
}

class Mobil extends Kendaraan
{
    public function berjalan()
    {
        return "Mobil berjalan";
    }
}

function jalankanKendaraan(Kendaraan $kendaraan)
{
    echo $kendaraan->berjalan();
}

$mobil = new Mobil();

jalankanKendaraan($mobil);
```

**Hasil output:**

```text
Mobil berjalan
```

Penjelasan:
- `Mobil` merupakan turunan dari `Kendaraan`.
- Function `jalankanKendaraan()` menerima objek bertipe `Kendaraan`.
- Objek `Mobil` dapat digunakan tanpa merusak fungsi tersebut.

### 11.4 Interface Segregation Principle (ISP)

**Pengertian:**

Sebuah class tidak seharusnya dipaksa mengimplementasikan method yang sebenarnya tidak dibutuhkan.

Solusinya adalah memisahkan interface besar menjadi beberapa interface yang lebih spesifik.

Contoh:

```php
<?php

interface KendaraanBensin
{
    public function isiBensin();
}

interface KendaraanListrik
{
    public function isiDaya();
}

class MobilBensin implements KendaraanBensin
{
    public function isiBensin()
    {
        return "Mengisi bensin";
    }
}

class MobilListrik implements KendaraanListrik
{
    public function isiDaya()
    {
        return "Mengisi daya baterai";
    }
}
```

**Hasil output:**

```text
Mengisi bensin
Mengisi daya baterai
```

Penjelasan:
- Mobil bensin hanya mengimplementasikan `KendaraanBensin`.
- Mobil listrik hanya mengimplementasikan `KendaraanListrik`.
- Tidak ada class yang dipaksa memiliki method yang tidak diperlukan.

### 11.5 Dependency Inversion Principle (DIP)

**Pengertian:**

Class tingkat tinggi dan class tingkat rendah sebaiknya bergantung pada abstraction, bukan langsung bergantung pada implementasi konkret.

Tujuannya agar komponen aplikasi lebih mudah diganti dan dikembangkan.

Contoh:

```php
<?php

interface Notifikasi
{
    public function kirim();
}

class EmailNotifikasi implements Notifikasi
{
    public function kirim()
    {
        return "Mengirim notifikasi email";
    }
}

class Pengguna
{
    private $notifikasi;

    public function __construct(Notifikasi $notifikasi)
    {
        $this->notifikasi = $notifikasi;
    }

    public function beriNotifikasi()
    {
        return $this->notifikasi->kirim();
    }
}

$email = new EmailNotifikasi();

$pengguna = new Pengguna($email);

echo $pengguna->beriNotifikasi();
```

**Hasil output:**

```text
Mengirim notifikasi email
```

Penjelasan:
- `Notifikasi` adalah abstraction.
- `EmailNotifikasi` adalah implementasi konkret.
- `Pengguna` menerima dependency melalui constructor.
- `Pengguna` tidak perlu mengetahui detail proses pengiriman email.

### 11.6 Ringkasan SOLID

| Prinsip | Pengertian Singkat |
|---|---|
| SRP | Satu class memiliki satu tanggung jawab utama |
| OCP | Fitur dapat dikembangkan tanpa banyak mengubah kode yang sudah ada |
| LSP | Child Class dapat menggantikan Parent Class |
| ISP | Interface dibuat spesifik sesuai kebutuhan |
| DIP | Bergantung pada abstraction, bukan implementasi konkret |

**Cara mudah mengingat SOLID:**
- SRP = Satu tanggung jawab.
- OCP = Mudah ditambah.
- LSP = Bisa saling menggantikan.
- ISP = Interface tidak dipaksakan.
- DIP = Bergantung pada abstraction.

---

# BAGIAN 4 — BACKEND ARCHITECTURE

## 12. Pengertian Backend Architecture

Backend Architecture adalah struktur atau pola pengorganisasian bagian backend aplikasi.

Tujuannya adalah membagi kode berdasarkan fungsi dan tanggung jawab agar aplikasi lebih mudah dipahami, diuji, diperbaiki, dan dikembangkan.

Tanpa struktur yang baik, seluruh proses seperti menerima request, validasi, proses bisnis, dan akses database dapat menumpuk dalam satu Controller.

Hal tersebut membuat kode sulit dikelola ketika aplikasi semakin besar.

---

## 13. MVC (Model-View-Controller)

### 13.1 Pengertian MVC

MVC adalah pola arsitektur yang membagi aplikasi menjadi tiga bagian utama:

1. Model.
2. View.
3. Controller.

MVC membantu memisahkan pengelolaan data, tampilan, dan alur request.

### 13.2 Model

Model bertanggung jawab untuk merepresentasikan data dan berinteraksi dengan database.

Contoh Laravel:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    protected $fillable = [
        'name',
        'description',
        'price',
        'stock'
    ];
}
```

Penjelasan:
- `Product`: Model yang mewakili tabel products.
- `extends Model`: Menggunakan fitur Eloquent Laravel.
- `$fillable`: Menentukan field yang boleh diisi melalui mass assignment.

### 13.3 View

View merupakan bagian yang bertanggung jawab menampilkan data kepada pengguna.

Pada Laravel, View biasanya menggunakan Blade.

Contoh:

```blade
<h1>Daftar Produk</h1>

@foreach ($products as $product)
    <p>{{ $product->name }}</p>
@endforeach
```

Penjelasan:
- `@foreach`: Melakukan perulangan data produk.
- `{{ $product->name }}`: Menampilkan nama produk.

Pada REST API yang menggunakan Laravel sebagai backend dan frontend terpisah, View tidak harus dibuat di Laravel. Backend dapat mengembalikan JSON kepada frontend.

### 13.4 Controller

Controller bertugas menerima request dari client, menghubungkan request dengan proses aplikasi, dan mengembalikan response.

Contoh:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Product;

class ProductController extends Controller
{
    public function index()
    {
        return response()->json([
            'success' => true,
            'data' => Product::all()
        ]);
    }
}
```

Penjelasan:
- `ProductController`: Controller untuk mengelola request produk.
- `index()`: Method untuk mengambil seluruh produk.
- `Product::all()`: Mengambil semua data produk dari database.
- `response()->json()`: Mengembalikan response dalam format JSON.

### 13.5 Alur MVC pada REST API

```text
Client / Postman
       |
       v
     Route
       |
       v
   Controller
       |
       v
     Model
       |
       v
    Database
       |
       v
   Controller
       |
       v
   JSON Response
```

Penjelasan:
1. Client mengirim request.
2. Route menentukan Controller yang menangani request.
3. Controller memproses request.
4. Model berinteraksi dengan database.
5. Database mengembalikan data.
6. Controller mengirim response JSON kepada client.

---

## 14. Controller, Service, dan Repository

Pada aplikasi backend yang semakin kompleks, Controller dapat menjadi terlalu banyak berisi proses.

Untuk mengatasinya, kode dapat dipisahkan menjadi beberapa layer.

Tiga layer yang digunakan dalam praktik ini adalah:

- Controller Layer.
- Service Layer.
- Repository Layer.

### 14.1 Controller Layer

**Pengertian:**

Controller adalah layer yang bertanggung jawab menangani request dan response dari client.

**Tugas Controller:**
- Menerima request.
- Melakukan validasi input.
- Memanggil Service.
- Mengembalikan response kepada client.

Controller sebaiknya tidak dipenuhi proses bisnis dan query database.

### 14.2 Service Layer

**Pengertian:**

Service adalah layer yang bertanggung jawab menjalankan business logic atau proses bisnis aplikasi.

**Tugas Service:**
- Menjalankan proses bisnis.
- Mengatur alur proses aplikasi.
- Menghubungkan Controller dengan Repository.
- Menggabungkan beberapa proses jika dibutuhkan.

Contoh proses bisnis:
- Menghitung total harga pesanan.
- Memeriksa stok sebelum transaksi.
- Mengatur proses pembuatan produk.

### 14.3 Repository Layer

**Pengertian:**

Repository adalah layer yang bertanggung jawab mengelola akses data dari database.

**Tugas Repository:**
- Mengambil data.
- Menyimpan data.
- Mengubah data.
- Menghapus data.
- Menjalankan query database.

Repository membantu memisahkan proses pengambilan data dari business logic.

### 14.4 Perbedaan Controller, Service, dan Repository

| Layer | Tanggung Jawab | Contoh |
|---|---|---|
| Controller | Menangani request dan response | Menerima request POST |
| Service | Menjalankan business logic | Mengatur proses pembuatan produk |
| Repository | Mengakses database | Menyimpan produk ke database |

### 14.5 Alur Controller → Service → Repository

```text
Client / Postman
       |
       v
     Route
       |
       v
  Controller
       |
       v
    Service
       |
       v
  Repository
       |
       v
    Database
```

Penjelasan:
1. Client mengirim request.
2. Route mengarahkan request ke Controller.
3. Controller memanggil Service.
4. Service menjalankan business logic.
5. Service memanggil Repository untuk mengakses data.
6. Repository berinteraksi dengan database.
7. Hasil proses dikembalikan ke Service.
8. Service mengembalikan hasil ke Controller.
9. Controller mengirim response kepada client.

---

# BAGIAN 5 — IMPLEMENTASI MODULAR PADA LARAVEL

## 15. Refactoring

### 15.1 Pengertian Refactoring

Refactoring adalah proses memperbaiki dan menyusun ulang struktur kode tanpa mengubah fungsi utama aplikasi.

Tujuannya adalah membuat kode lebih rapi, mudah dipahami, dan mudah dikembangkan.

Contohnya, kode CRUD yang sebelumnya seluruhnya berada di Controller dipisahkan menjadi Controller, Service, dan Repository.

### 15.2 Sebelum Refactoring

Contoh Controller yang menangani seluruh proses:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Product;
use Illuminate\Http\Request;

class ProductController extends Controller
{
    public function store(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:150',
            'price' => 'required|numeric',
            'stock' => 'required|integer'
        ]);

        $product = Product::create($validated);

        return response()->json([
            'success' => true,
            'message' => 'Product created successfully!',
            'data' => $product
        ], 201);
    }
}
```

Pada contoh tersebut, Controller menangani:
- Validasi request.
- Proses pembuatan data.
- Akses database.
- Response JSON.

Untuk aplikasi sederhana hal ini masih dapat digunakan. Namun, ketika proses semakin banyak, Controller akan menjadi sulit dikelola.

### 15.3 Setelah Refactoring

Kode dipisahkan menjadi tiga layer:

```text
app/
├── Http/
│   └── Controllers/
│       └── ProductController.php
├── Services/
│   └── ProductService.php
├── Repositories/
│   └── ProductRepository.php
└── Models/
    └── Product.php
```

Penjelasan folder:
- `Controllers`: Menangani request dan response.
- `Services`: Menangani proses bisnis.
- `Repositories`: Menangani akses database.
- `Models`: Merepresentasikan tabel database.

Struktur tersebut membuat setiap bagian memiliki tanggung jawab yang lebih jelas.

---

## 16. Membuat Repository

### 16.1 Membuat Folder Repository

Laravel tidak menyediakan perintah bawaan khusus untuk membuat Repository.

Buat folder dan file secara manual atau melalui terminal.

Contoh PowerShell:

```powershell
mkdir app\Repositories
New-Item app\Repositories\ProductRepository.php
```

Penjelasan:
- `mkdir`: Membuat folder.
- `New-Item`: Membuat file baru.
- `ProductRepository.php`: File yang berisi fungsi akses database produk.

### 16.2 Implementasi ProductRepository

```php
<?php

namespace App\Repositories;

use App\Models\Product;

class ProductRepository
{
    public function getAllProducts()
    {
        return Product::all();
    }

    public function getProductById($id)
    {
        return Product::find($id);
    }

    public function createProduct($data)
    {
        return Product::create($data);
    }

    public function updateProduct($product, $data)
    {
        $product->update($data);

        return $product;
    }

    public function deleteProduct($product)
    {
        return $product->delete();
    }
}
```

Penjelasan:
- `ProductRepository`: Class yang mengelola akses data produk.
- `getAllProducts()`: Mengambil seluruh produk.
- `getProductById()`: Mengambil produk berdasarkan ID.
- `createProduct()`: Menyimpan produk baru.
- `updateProduct()`: Mengubah data produk.
- `deleteProduct()`: Menghapus produk.
- `Product::all()`: Mengambil seluruh data dari tabel products.
- `Product::find($id)`: Mencari data berdasarkan primary key.
- `Product::create($data)`: Menyimpan data baru.
- `$product->update($data)`: Memperbarui data yang ditemukan.
- `$product->delete()`: Menghapus data produk.

**Intinya:** Repository hanya berfokus pada bagaimana data diakses dan dikelola.

---

## 17. Membuat Service

### 17.1 Membuat Folder Service

Buat folder dan file melalui terminal:

```powershell
mkdir app\Services
New-Item app\Services\ProductService.php
```

Penjelasan:
- `mkdir`: Membuat folder Services.
- `New-Item`: Membuat file ProductService.php.

### 17.2 Implementasi ProductService

```php
<?php

namespace App\Services;

use App\Repositories\ProductRepository;

class ProductService
{
    protected $productRepository;

    public function __construct(ProductRepository $productRepository)
    {
        $this->productRepository = $productRepository;
    }

    public function getAllProducts()
    {
        return $this->productRepository->getAllProducts();
    }

    public function getProductById($id)
    {
        return $this->productRepository->getProductById($id);
    }

    public function createProduct($data)
    {
        return $this->productRepository->createProduct($data);
    }

    public function updateProduct($product, $data)
    {
        return $this->productRepository->updateProduct($product, $data);
    }

    public function deleteProduct($product)
    {
        return $this->productRepository->deleteProduct($product);
    }
}
```

Penjelasan:
- `ProductService`: Class yang mengatur proses produk.
- `$productRepository`: Property untuk menyimpan dependency Repository.
- `__construct()`: Constructor yang menerima ProductRepository.
- `$this->productRepository`: Mengakses Repository melalui objek Service.
- `createProduct()`: Memanggil method pembuatan produk pada Repository.

### 17.3 Dependency Injection

Dependency Injection adalah teknik memberikan dependency yang dibutuhkan suatu class dari luar, bukan membuat dependency tersebut secara langsung di dalam class.

Pada contoh sebelumnya:

```php
public function __construct(ProductRepository $productRepository)
{
    $this->productRepository = $productRepository;
}
```

ProductService membutuhkan ProductRepository agar dapat mengakses data.

Repository diberikan melalui constructor.

Laravel memiliki Service Container yang dapat membantu membuat dan menyediakan dependency tersebut secara otomatis melalui dependency injection.

**Manfaat Dependency Injection:**
- Mengurangi ketergantungan langsung antar class.
- Memudahkan pengujian.
- Memudahkan penggantian implementasi.
- Membuat kode lebih fleksibel.

---

## 18. Refactoring ProductController

Setelah Repository dan Service dibuat, Controller dapat dibuat lebih sederhana.

Contoh:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Services\ProductService;

class ProductController extends Controller
{
    public function index(ProductService $productService)
    {
        $products = $productService->getAllProducts();

        return response()->json([
            'success' => true,
            'message' => 'Products retrieved successfully!',
            'data' => $products
        ], 200);
    }

    public function show($id, ProductService $productService)
    {
        $product = $productService->getProductById($id);

        if (!$product) {
            return response()->json([
                'success' => false,
                'message' => 'Product not found!'
            ], 404);
        }

        return response()->json([
            'success' => true,
            'message' => 'Product retrieved successfully!',
            'data' => $product
        ], 200);
    }

    public function store(Request $request, ProductService $productService)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:150',
            'description' => 'nullable|string',
            'price' => 'required|numeric',
            'stock' => 'required|integer'
        ]);

        $product = $productService->createProduct($validated);

        return response()->json([
            'success' => true,
            'message' => 'Product created successfully!',
            'data' => $product
        ], 201);
    }

    public function update(Request $request, $id, ProductService $productService)
    {
        $product = $productService->getProductById($id);

        if (!$product) {
            return response()->json([
                'success' => false,
                'message' => 'Product not found!'
            ], 404);
        }

        $validated = $request->validate([
            'name' => 'required|string|max:150',
            'description' => 'nullable|string',
            'price' => 'required|numeric',
            'stock' => 'required|integer'
        ]);

        $updatedProduct = $productService->updateProduct($product, $validated);

        return response()->json([
            'success' => true,
            'message' => 'Product updated successfully!',
            'data' => $updatedProduct
        ], 200);
    }

    public function destroy($id, ProductService $productService)
    {
        $product = $productService->getProductById($id);

        if (!$product) {
            return response()->json([
                'success' => false,
                'message' => 'Product not found!'
            ], 404);
        }

        $productService->deleteProduct($product);

        return response()->json([
            'success' => true,
            'message' => 'Product deleted successfully!'
        ], 200);
    }
}
```

Penjelasan:
- Controller menerima request dari client.
- Validasi input dilakukan sebelum proses bisnis dijalankan.
- Controller memanggil ProductService.
- ProductService meneruskan proses ke ProductRepository.
- Controller mengembalikan response JSON.

**Catatan:** Contoh ini memperlihatkan pemisahan layer, bukan satu-satunya cara menulis Controller Laravel. Penempatan parameter dependency dapat disesuaikan dengan standar kode project.

---

## 19. Contoh Route Product

Route digunakan untuk menghubungkan endpoint API dengan method pada Controller.

Contoh pada `routes/api.php`:

```php
use App\Http\Controllers\ProductController;
use Illuminate\Support\Facades\Route;

Route::get('/products', [ProductController::class, 'index']);

Route::get('/products/{id}', [ProductController::class, 'show']);

Route::post('/products', [ProductController::class, 'store']);

Route::put('/products/{id}', [ProductController::class, 'update']);

Route::delete('/products/{id}', [ProductController::class, 'destroy']);
```

### 19.1 Melihat Daftar Route

Jalankan perintah:

```bash
php artisan route:list
```

Perintah tersebut digunakan untuk menampilkan daftar route yang terdaftar pada aplikasi Laravel.

Contoh hasil:

```text
GET       api/products
GET       api/products/{id}
POST      api/products
PUT       api/products/{id}
DELETE    api/products/{id}
```

---

## 20. Menguji Hasil Refactoring

Setelah memisahkan Controller, Service, dan Repository, aplikasi perlu diuji kembali untuk memastikan fungsionalitasnya tetap berjalan.

Jalankan Laravel:

```bash
php artisan serve
```

Perintah tersebut menjalankan development server Laravel.

Contoh alamat:

```text
http://127.0.0.1:8000
```

### 20.1 Pengujian CRUD Menggunakan Postman

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/api/products` | Mengambil semua produk |
| GET | `/api/products/1` | Mengambil produk berdasarkan ID |
| POST | `/api/products` | Membuat produk |
| PUT | `/api/products/1` | Mengubah seluruh data produk |
| DELETE | `/api/products/1` | Menghapus produk |

Contoh request POST:

```json
{
    "name": "Keyboard",
    "description": "Mechanical keyboard",
    "price": 350000,
    "stock": 10
}
```

Contoh response:

```json
{
    "success": true,
    "message": "Product created successfully!",
    "data": {
        "id": 1,
        "name": "Keyboard",
        "description": "Mechanical keyboard",
        "price": 350000,
        "stock": 10
    }
}
```

Hasil yang diharapkan:
- Data produk berhasil disimpan.
- Response JSON dikembalikan.
- Status code `201 Created`.
- Data dapat dilihat kembali melalui endpoint GET.

### 20.2 Mengapa Harus Diuji Setelah Refactoring?

Refactoring bertujuan memperbaiki struktur kode tanpa mengubah fungsi aplikasi.

Karena itu, seluruh endpoint perlu diuji kembali untuk memastikan:
- Tidak ada error pada pemanggilan antar layer.
- Data masih dapat diambil dari database.
- Proses Create, Read, Update, dan Delete tetap berjalan.
- Response API tetap sesuai.
- Validasi tetap berfungsi.

---

# BAGIAN 6 — KONSEP PENTING UNTUK ASSESSMENT

## 21. Modularisasi Kode

Modularisasi adalah proses membagi aplikasi menjadi beberapa bagian atau modul berdasarkan tanggung jawabnya.

Contoh struktur:

```text
app/
├── Http/
│   └── Controllers/
│       └── ProductController.php
├── Models/
│   └── Product.php
├── Repositories/
│   └── ProductRepository.php
└── Services/
    └── ProductService.php
```

Manfaat:
1. Kode lebih mudah dibaca.
2. Setiap class memiliki tanggung jawab yang jelas.
3. Perubahan pada satu bagian tidak harus mengubah seluruh aplikasi.
4. Memudahkan pengujian dan pengembangan.

## 22. Separation of Concerns

Separation of Concerns adalah prinsip pemisahan tanggung jawab agar setiap bagian aplikasi hanya menangani tugas yang sesuai dengan fungsinya.

Contoh penerapan:

| Bagian | Tanggung Jawab |
|---|---|
| Route | Menentukan endpoint |
| Controller | Mengelola request dan response |
| Service | Menjalankan business logic |
| Repository | Mengelola akses database |
| Model | Merepresentasikan data |

Contohnya, ketika ingin mengubah cara mengambil data produk dari database, perubahan dapat dilakukan di Repository tanpa harus memindahkan seluruh proses ke Controller.

## 23. Perbedaan MVC dan Controller-Service-Repository

MVC dan Controller-Service-Repository bukan pola yang saling menggantikan.

MVC adalah pola yang membagi aplikasi menjadi Model, View, dan Controller.

Controller-Service-Repository merupakan pemisahan layer yang lebih lanjut untuk mengatur proses bisnis dan akses data.

Keduanya dapat digunakan bersama.

Contoh:

```text
Client
  |
  v
Route
  |
  v
Controller
  |
  v
Service
  |
  v
Repository
  |
  v
Model
  |
  v
Database
```

Pada REST API, View dapat berupa response JSON yang dikirimkan kepada client.

---

## 24. Perintah Terminal yang Dipelajari

| Perintah | Fungsi |
|---|---|
| `php artisan make:model Product` | Membuat Model Product |
| `php artisan make:controller ProductController` | Membuat Controller Product |
| `mkdir app\Services` | Membuat folder Services |
| `mkdir app\Repositories` | Membuat folder Repositories |
| `New-Item app\Services\ProductService.php` | Membuat file ProductService |
| `New-Item app\Repositories\ProductRepository.php` | Membuat file ProductRepository |
| `php artisan route:list` | Melihat daftar route |
| `php artisan serve` | Menjalankan development server |

**Catatan:** `make:model` dan `make:controller` merupakan perintah Artisan Laravel, sedangkan `mkdir` dan `New-Item` merupakan perintah PowerShell.

---

## 25. Perbedaan Istilah Penting

| Istilah | Pengertian |
|---|---|
| OOP | Paradigma pemrograman berbasis objek |
| Class | Cetak biru untuk membuat objek |
| Object | Instance dari class |
| Property | Data atau karakteristik objek |
| Method | Fungsi atau perilaku objek |
| Constructor | Method yang dijalankan ketika objek dibuat |
| Encapsulation | Melindungi dan mengatur akses data |
| Inheritance | Pewarisan property dan method |
| Polymorphism | Perilaku berbeda dengan kontrak atau method yang sama |
| Abstraction | Menyembunyikan detail implementasi |
| Interface | Kontrak method yang harus dipenuhi class |
| SOLID | Lima prinsip untuk membuat kode lebih terstruktur |
| MVC | Pola Model, View, dan Controller |
| Refactoring | Memperbaiki struktur kode tanpa mengubah fungsi utamanya |
| Modularisasi | Membagi aplikasi menjadi beberapa modul |
| Repository | Layer untuk akses data |
| Service | Layer untuk business logic |
| Controller | Layer untuk menangani request dan response |
| Dependency Injection | Memberikan dependency dari luar class |
| Separation of Concerns | Memisahkan tanggung jawab setiap bagian aplikasi |

---

## 26. Kesimpulan

Pada pembelajaran OOP & Backend Architecture, dipelajari cara menyusun program menggunakan konsep objek dan membangun struktur backend yang lebih modular.

Konsep OOP yang dipelajari meliputi Class, Object, Encapsulation, Inheritance, Polymorphism, Abstraction, dan Interface.

Selain itu, dipelajari lima prinsip SOLID untuk membantu membuat kode yang lebih fleksibel dan mudah dikembangkan.

Pada implementasi Laravel, dilakukan refactoring aplikasi CRUD dengan memisahkan tanggung jawab menjadi tiga layer:

1. **Controller:** Menangani request dan response.
2. **Service:** Menjalankan proses bisnis.
3. **Repository:** Mengelola akses database.

Dengan pemisahan tersebut, struktur aplikasi menjadi lebih terorganisasi, mudah dipelihara, dan dapat dikembangkan lebih lanjut.

---

## 27. Hasil Pembelajaran dan Deliverable

**Deliverable:** Aplikasi backend sederhana dengan struktur modular dan pemisahan tanggung jawab antara Controller, Service, dan Repository.

### Hasil Praktik

- [x] Memahami konsep dasar OOP.
- [x] Membuat Class dan Object.
- [x] Menerapkan Encapsulation.
- [x] Menerapkan Inheritance.
- [x] Memahami Polymorphism.
- [x] Menerapkan Abstraction dan Interface.
- [x] Mempelajari prinsip SOLID.
- [x] Memahami konsep MVC.
- [x] Memahami fungsi Controller, Service, dan Repository.
- [x] Melakukan refactoring CRUD Product.
- [x] Memisahkan proses bisnis dan akses database.
- [x] Menguji kembali endpoint CRUD menggunakan Postman.

### Kriteria Penyelesaian

| Kriteria | Status |
|---|---|
| Mampu menerapkan konsep dasar OOP | Selesai |
| Memahami prinsip dasar SOLID | Selesai |
| Memahami pola arsitektur backend | Selesai |
| Mampu memisahkan tanggung jawab antar layer | Selesai |
| Struktur kode terorganisasi dan dapat dikembangkan | Selesai |

**Pembelajaran 3.5 OOP & Backend Architecture telah diselesaikan.**