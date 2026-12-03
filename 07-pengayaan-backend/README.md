# 3.7 Materi Pengayaan Backend

## 1. Pendahuluan

Materi Pengayaan Backend merupakan pembelajaran lanjutan yang bertujuan untuk memahami berbagai permasalahan yang umum terjadi dalam pengembangan backend, khususnya terkait performa, efisiensi pengolahan data, pengelolaan request, pemrosesan tugas, serta pemantauan aplikasi.

Pada materi ini, pembelajaran dilakukan melalui identifikasi permasalahan, analisis penyebab, penerapan solusi, dan pengujian langsung menggunakan Laravel pada project `belajar-laravel-api`.

## 2. Tujuan Pembelajaran

1. Memahami permasalahan yang dapat memengaruhi performa aplikasi backend.
2. Mengoptimalkan proses pengambilan dan pengolahan data dari database.
3. Memahami teknik peningkatan performa backend dan REST API.
4. Menerapkan pemrosesan tugas secara asynchronous menggunakan Background Job.
5. Memahami pengelolaan antrean tugas dan penjadwalan proses otomatis.
6. Menerapkan logging dan monitoring untuk membantu proses analisis serta troubleshooting aplikasi.

---

# 3. Materi Pembelajaran

## 3.1 Database Query Optimization

### A. Pengertian

Database Query Optimization merupakan proses mengoptimalkan query database agar pengambilan dan pengolahan data dapat berjalan lebih efisien. Optimasi dilakukan dengan mengurangi query yang tidak diperlukan, membatasi data yang diambil, serta mempercepat proses pencarian data.

### B. Materi yang Dipelajari

#### 1. N+1 Query Problem

**Pengertian:**

N+1 Query Problem merupakan kondisi ketika aplikasi menjalankan satu query untuk mengambil data utama, kemudian menjalankan query tambahan secara berulang untuk mengambil data relasi dari setiap record.

Permasalahan ini dapat menyebabkan jumlah query meningkat dan memperlambat performa aplikasi.

**Contoh sebelum optimasi:**

```php
$products = Product::all();

foreach ($products as $product) {
    $product->category;
}
```

Kode tersebut mengambil seluruh produk, kemudian mengakses kategori setiap produk secara terpisah.

**Solusi menggunakan Eager Loading:**

```php
$products = Product::with('category')->get();
```

Eager Loading menggunakan `with()` untuk mengambil data relasi secara lebih efisien sehingga mengurangi query berulang.

**Aksi Praktik:**
- Membuat relasi antara model Product dan Category.
- Menguji pengambilan data menggunakan `Product::all()`.
- Menghitung jumlah query menggunakan `DB::enableQueryLog()`.
- Membandingkan hasilnya dengan penggunaan `Product::with('category')->get()`.

**Hasil Pengujian:**

| Metode | Jumlah Query |
|---|---:|
| Tanpa Eager Loading | 6 |
| Menggunakan Eager Loading | 2 |

Hasil menunjukkan bahwa penggunaan Eager Loading berhasil mengurangi jumlah query dari 6 menjadi 2 pada data pengujian.

#### 2. Slow Query dan Query Optimization

**Pengertian:**

Slow Query merupakan query database yang membutuhkan waktu relatif lama untuk dijalankan. Kondisi ini dapat disebabkan oleh pengambilan data berlebihan, query yang kurang efisien, atau tidak adanya index pada kolom pencarian.

Query Optimization dilakukan dengan memperbaiki struktur query agar proses pengambilan data menjadi lebih efisien.

**Contoh query yang mengambil seluruh kolom:**

```php
Product::all();
```

**Contoh query yang hanya mengambil kolom tertentu:**

```php
Product::select('name', 'price')->get();
```

Penggunaan `select()` membantu mengurangi data yang diambil apabila aplikasi hanya membutuhkan kolom tertentu.

**Aksi Praktik:**
- Membandingkan query yang mengambil seluruh kolom dengan query yang hanya mengambil kolom yang diperlukan.
- Membuat method `getProductNames()` pada Repository.
- Menghubungkan method melalui Service dan Controller.
- Menguji endpoint melalui Postman.

**Hasil:**

Endpoint berhasil menampilkan data Product dengan kolom yang dibutuhkan, yaitu `name` dan `price`.

#### 3. Indexing

**Pengertian:**

Indexing merupakan teknik pembuatan indeks pada kolom database untuk membantu mempercepat proses pencarian dan pengambilan data berdasarkan kolom tersebut.

Index bekerja seperti indeks pada buku yang membantu menemukan informasi tanpa harus memeriksa seluruh isi satu per satu.

**Contoh penerapan pada Migration:**

```php
Schema::table('products', function (Blueprint $table) {
    $table->index('name');
});
```

Kode tersebut membuat index pada kolom `name` di tabel `products`.

**Analisis Query menggunakan EXPLAIN:**

```sql
EXPLAIN SELECT * FROM products
WHERE name = 'T-Shirt';
```

EXPLAIN digunakan untuk melihat bagaimana database menjalankan query, termasuk informasi penggunaan index dan perkiraan jumlah baris yang diperiksa.

**Aksi Praktik:**
- Membuat migration untuk menambahkan index pada kolom `name`.
- Menjalankan migration.
- Memeriksa index melalui phpMyAdmin.
- Membandingkan hasil EXPLAIN pada kolom yang memiliki index dan yang tidak memiliki index.

**Hasil:**
- Kolom `name` menggunakan index `products_name_index`.
- Kolom `description` tanpa index menunjukkan tipe akses `ALL`, yang berarti database melakukan Full Table Scan.

#### 4. Pagination

**Pengertian:**

Pagination merupakan teknik membagi data menjadi beberapa halaman agar aplikasi tidak perlu mengambil seluruh data sekaligus.

Pagination membantu mengurangi jumlah data yang dikirim dalam satu response dan membuat pengelolaan data lebih efisien.

**Contoh penerapan:**

```php
Product::paginate(5);
```

Kode tersebut mengambil maksimal 5 data Product dalam satu halaman.

**Contoh penggunaan melalui API:**

```http
GET /api/products?page=2
```

Parameter `page=2` digunakan untuk mengambil halaman kedua.

**Aksi Praktik:**
- Mengubah pengambilan data Product menggunakan `paginate(5)`.
- Menguji halaman pertama dan kedua melalui Postman.
- Memeriksa metadata pagination pada response JSON.

**Hasil:**

API berhasil menampilkan data Product secara bertahap berdasarkan halaman yang diminta.

---

## 3.2 Backend Performance

### A. Pengertian

Backend Performance merupakan kemampuan sistem backend dalam memproses request, mengambil data, dan memberikan response secara efisien.

Performa backend dipengaruhi oleh waktu eksekusi, penggunaan resource, proses database, serta mekanisme penyimpanan data sementara.

### B. Materi yang Dipelajari

#### 1. Response Time dan Bottleneck

**Pengertian:**

Response Time merupakan waktu yang dibutuhkan sistem untuk memproses request hingga memberikan response kepada client.

Bottleneck merupakan bagian dari sistem yang menjadi hambatan sehingga performa keseluruhan aplikasi menurun.

**Contoh:**

Ketika endpoint membutuhkan waktu lama untuk mengambil data, penyebabnya dapat berasal dari query database yang berat atau proses pengolahan data yang tidak efisien.

**Aksi Praktik:**
- Mengukur response time endpoint `GET /api/products` melalui Postman.
- Mengukur waktu proses pengambilan data pada Repository menggunakan `microtime(true)`.
- Membandingkan hasil pengukuran sebelum dan sesudah optimasi query.

**Contoh pengukuran:**

```php
$start = microtime(true);

$products = Product::paginate(5);

$end = microtime(true);

$time = ($end - $start) * 1000;

logger("Database query time: {$time} ms");
```

**Hasil Pengujian:**

Pada salah satu pengujian, waktu pengambilan data tercatat sekitar 248 ms. Setelah query diubah agar hanya mengambil kolom yang diperlukan, hasil pengukuran menjadi sekitar 96 ms.

Hasil tersebut menunjukkan bahwa pemilihan kolom dapat membantu mengurangi waktu eksekusi pada pengujian yang dilakukan.

#### 2. Resource Usage

**Pengertian:**

Resource Usage merupakan penggunaan sumber daya komputer oleh aplikasi atau sistem, seperti CPU, RAM, dan penyimpanan.

Penggunaan resource yang terlalu tinggi dapat memengaruhi performa komputer dan proses pengembangan aplikasi.

**Aksi Praktik:**
- Membuka Windows Task Manager.
- Mengamati penggunaan CPU dan Memory.
- Memeriksa penggunaan resource oleh aplikasi seperti Chrome, VS Code, Postman, dan Laragon.
- Mengidentifikasi aplikasi yang menggunakan resource cukup besar.

**Hasil:**

Melalui pengamatan Task Manager, penggunaan RAM terlihat cukup tinggi. Hal ini menunjukkan bahwa penggunaan resource komputer perlu diperhatikan ketika menjalankan beberapa aplikasi pengembangan secara bersamaan.

#### 3. Caching

**Pengertian:**

Caching merupakan teknik menyimpan data sementara agar data yang sama dapat diakses kembali tanpa harus menjalankan proses pengambilan data dari awal.

Caching dapat membantu mengurangi beban database dan mempercepat response aplikasi.

**Contoh penerapan Laravel Cache:**

```php
use Illuminate\Support\Facades\Cache;

public function getCachedProducts()
{
    return Cache::remember('products', 60, function () {
        return Product::all()->toArray();
    });
}
```

Keterangan:
- `products` merupakan cache key.
- `60` merupakan waktu penyimpanan cache dalam detik.
- `Product::all()->toArray()` merupakan proses pengambilan data ketika cache belum tersedia atau sudah kedaluwarsa.

**Cache Invalidation:**

Cache Invalidation merupakan proses menghapus cache ketika data asli mengalami perubahan agar data yang disimpan tidak menjadi usang.

```php
Cache::forget('products');
```

Kode tersebut menghapus cache dengan key `products`.

**Aksi Praktik:**
- Membuat method `getCachedProducts()` pada Repository.
- Menghubungkan proses melalui Service dan Controller.
- Membuat endpoint `/api/products/cached`.
- Menguji response pertama dan kedua melalui Postman.
- Menerapkan `Cache::forget()` setelah proses Create, Update, dan Delete Product.

**Hasil Pengujian:**

Pada pengujian awal, response pertama membutuhkan sekitar 800 ms, sedangkan request berikutnya sekitar 84 ms.

Setelah menggunakan Redis, hasil pengujian tercatat sekitar 300 ms pada request pertama dan 39 ms pada request berikutnya.

Hasil tersebut menunjukkan bahwa caching dapat membantu mempercepat pengambilan data pada pengujian yang dilakukan.

#### 4. Redis

**Pengertian:**

Redis merupakan penyimpanan data berbasis struktur data di memory yang dapat digunakan untuk berbagai kebutuhan, termasuk caching dan pengelolaan antrean.

Redis memungkinkan aplikasi mengambil data cache tanpa harus selalu melakukan query ke database utama.

**Aksi Praktik:**
- Menginstal dan menjalankan Memurai sebagai Redis-compatible server pada Windows.
- Memeriksa koneksi menggunakan `memurai-cli.exe`.
- Menginstal Predis melalui Composer.
- Mengatur konfigurasi Redis pada file `.env`.
- Menguji koneksi Redis menggunakan Laravel Tinker.
- Mengubah `CACHE_STORE` menjadi `redis`.

**Konfigurasi `.env`:**

```env
CACHE_STORE=redis

REDIS_CLIENT=predis
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379
```

**Perintah instalasi Predis:**

```bash
composer require predis/predis
```

**Pengujian koneksi:**

```php
Illuminate\Support\Facades\Redis::ping();
```

Koneksi berhasil apabila Redis memberikan respons PONG atau status koneksi berhasil.

---

## 3.3 API Performance

### A. Pengertian

API Performance merupakan upaya meningkatkan efisiensi API dalam menerima request, memproses data, dan memberikan response kepada client.

Optimasi API dilakukan agar response lebih ringan, proses validasi lebih efisien, serta jumlah request dapat dikelola dengan baik.

### B. Materi yang Dipelajari

#### 1. Large Payload

**Pengertian:**

Payload merupakan data yang dikirim melalui request atau response API.

Large Payload merupakan kondisi ketika data yang dikirim memiliki ukuran terlalu besar sehingga dapat meningkatkan penggunaan bandwidth dan waktu pemrosesan.

**Solusi:**

Mengambil hanya kolom yang diperlukan dan menggunakan pagination untuk membatasi jumlah data dalam satu response.

**Contoh:**

```php
Product::select('id', 'name', 'price')->paginate(5);
```

**Aksi Praktik:**
- Memeriksa response Product melalui Postman.
- Membatasi kolom yang dikirim menjadi `id`, `name`, dan `price`.
- Menggunakan pagination sebanyak 5 data per halaman.
- Menguji pengambilan halaman kedua menggunakan parameter `?page=2`.

**Hasil:**

Response API berhasil menampilkan data yang lebih terfokus dan tidak mengirimkan seluruh kolom Product.

#### 2. Efficient Validation dan Processing

**Pengertian:**

Efficient Validation merupakan proses validasi input secara tepat agar hanya data yang sesuai dengan aturan yang dapat diproses oleh aplikasi.

Efficient Processing merupakan pengolahan data secara efisien dengan menghindari proses yang tidak diperlukan.

**Contoh validasi pada Laravel:**

```php
$validated = $request->validate([
    'name' => 'required|string|max:150',
    'description' => 'nullable|string',
    'price' => 'required|numeric|min:0',
    'stock' => 'required|integer|min:0',
]);
```

Keterangan:
- `required` memastikan field wajib diisi.
- `string` memastikan data berupa teks.
- `max:150` membatasi panjang nama.
- `nullable` memperbolehkan nilai kosong.
- `numeric` memastikan harga berupa angka.
- `min:0` membatasi nilai minimum.
- `integer` memastikan stock berupa bilangan bulat.

**Aksi Praktik:**
- Memeriksa aturan validasi pada ProductController.
- Menguji input yang valid dan tidak valid melalui Postman.
- Menguji nilai harga negatif.
- Menguji input harga menggunakan teks.
- Memastikan data yang tidak sesuai validasi tidak diproses ke database.

**Hasil:**

Laravel berhasil menolak input yang tidak sesuai dengan aturan validasi dan memberikan response HTTP 422 Unprocessable Content.

#### 3. Rate Limiting

**Pengertian:**

Rate Limiting merupakan mekanisme pembatasan jumlah request yang dapat dilakukan client dalam periode tertentu.

Fitur ini digunakan untuk mengendalikan penggunaan API dan membantu mencegah request berlebihan.

**Contoh penerapan:**

```php
Route::get('/products', [ProductController::class, 'index'])
    ->middleware('throttle:10,1');
```

Keterangan:
- `throttle:10,1` membatasi maksimal 10 request dalam 1 menit.
- Jika batas terlampaui, Laravel memberikan response HTTP 429 Too Many Requests.

**Aksi Praktik:**
- Menambahkan middleware `throttle` pada route Product.
- Memeriksa middleware melalui `php artisan route:list -v`.
- Mengirim request berulang menggunakan Postman.
- Memeriksa response ketika batas request terlampaui.

**Hasil:**

Rate Limiting berhasil diterapkan pada endpoint Product dan membatasi jumlah request sesuai konfigurasi.

---

## 3.4 Background Processing

### A. Pengertian

Background Processing merupakan teknik menjalankan tugas di belakang layar agar proses utama aplikasi tidak harus menunggu seluruh pekerjaan selesai.

Teknik ini berguna untuk proses yang membutuhkan waktu lebih lama, seperti pengiriman email, pembuatan laporan, dan pemrosesan file.

### B. Materi yang Dipelajari

#### 1. Background Job

**Pengertian:**

Background Job merupakan tugas yang dijalankan secara asynchronous melalui sistem antrean sehingga proses dapat dikerjakan oleh worker tanpa harus menahan request utama sampai seluruh tugas selesai.

**Contoh penggunaan:**

Ketika user melakukan registrasi, aplikasi dapat langsung memberikan response berhasil, sementara proses pengiriman email verifikasi dijalankan melalui Job.

**Membuat Job:**

```bash
php artisan make:job ProcessProductJob
```

**Contoh isi Job:**

```php
public function handle(): void
{
    logger('Background Job berhasil dijalankan!');
}
```

**Mengirim Job:**

```php
ProcessProductJob::dispatch();
```

**Menjalankan Queue Worker:**

```bash
php artisan queue:work
```

**Aksi Praktik:**
- Membuat Job bernama `ProcessProductJob`.
- Menambahkan proses pencatatan log pada method `handle()`.
- Mengirim Job menggunakan `dispatch()`.
- Menjalankan Queue Worker.
- Menguji pengiriman Job melalui endpoint `/api/test-job`.

**Hasil:**

Job berhasil dikirim ke antrean dan diproses oleh Queue Worker. Log menunjukkan bahwa proses Background Job berhasil dijalankan.

#### 2. Job Scheduling

**Pengertian:**

Job Scheduling merupakan mekanisme untuk mengatur tugas agar dijalankan secara otomatis berdasarkan jadwal tertentu.

Fitur ini berguna untuk proses rutin yang tidak perlu dipicu secara manual oleh user.

**Contoh penggunaan:**
- Memeriksa event yang sudah berakhir setiap hari.
- Membuat laporan mingguan.
- Menjalankan proses pembersihan data secara berkala.

**Contoh penerapan pada `routes/console.php`:**

```php
use Illuminate\Support\Facades\Schedule;

Schedule::call(function () {
    logger('Job Scheduling berhasil dijalankan!');
})->everyMinute();
```

Keterangan:
- `Schedule::call()` mendefinisikan tugas yang akan dijalankan.
- `everyMinute()` menentukan jadwal eksekusi setiap satu menit.
- `logger()` mencatat hasil eksekusi ke Laravel log.

**Menjalankan Scheduler:**

```bash
php artisan schedule:work
```

**Aksi Praktik:**
- Menambahkan jadwal menggunakan `Schedule::call()`.
- Mengatur jadwal menggunakan `everyMinute()`.
- Menjalankan Scheduler melalui terminal.
- Memeriksa hasil eksekusi pada `storage/logs/laravel.log`.

**Hasil:**

Scheduler berhasil menjalankan tugas secara otomatis setiap menit dan mencatat aktivitasnya ke Laravel log.

#### 3. Message Queue

**Pengertian:**

Message Queue merupakan mekanisme untuk menyimpan dan mengatur tugas dalam antrean sebelum diproses oleh worker.

Queue membantu memisahkan proses utama aplikasi dari pekerjaan yang dapat dijalankan kemudian.

**Komponen utama:**

1. **Job:** Tugas yang akan dijalankan.
2. **Queue:** Tempat penyimpanan antrean tugas.
3. **Dispatch:** Proses mengirim Job ke antrean.
4. **Worker:** Proses yang mengambil dan menjalankan Job.

**Contoh konfigurasi:**

```env
QUEUE_CONNECTION=database
```

Konfigurasi tersebut menggunakan database sebagai media penyimpanan antrean.

**Perintah menjalankan Worker:**

```bash
php artisan queue:work
```

**Aksi Praktik:**
- Memeriksa konfigurasi `QUEUE_CONNECTION` pada `.env`.
- Memastikan tabel `jobs` tersedia di database.
- Mengirim Job menggunakan `ProcessProductJob::dispatch()`.
- Menjalankan Queue Worker.
- Mengamati proses Job ketika dikirim dan diproses.

**Hasil:**

Message Queue berhasil diterapkan menggunakan database sebagai penyimpanan antrean. Queue Worker dapat mengambil dan menjalankan Job yang telah dikirim.

---

## 3.5 Logging and Monitoring

### A. Pengertian

Logging and Monitoring merupakan proses pencatatan serta pemantauan aktivitas, error, dan performa aplikasi untuk membantu developer memahami kondisi sistem.

Logging digunakan untuk mencatat informasi yang terjadi, sedangkan Monitoring digunakan untuk mengamati kondisi dan performa aplikasi.

### B. Materi yang Dipelajari

#### 1. Application Logging

**Pengertian:**

Application Logging merupakan proses mencatat aktivitas yang terjadi di dalam aplikasi, seperti proses pembuatan data, login, maupun aktivitas lainnya.

Logging membantu developer mengetahui aktivitas aplikasi dan menelusuri kejadian yang telah berlangsung.

**Contoh penerapan:**

```php
use Illuminate\Support\Facades\Log;

Log::info('Product berhasil dibuat!');
```

`Log::info()` digunakan untuk mencatat informasi dengan level INFO.

**Aksi Praktik:**
- Menambahkan Facade `Log` pada ProductController.
- Menambahkan pencatatan aktivitas setelah proses Create Product berhasil.
- Menguji endpoint menggunakan Postman.
- Memeriksa hasil pencatatan pada `storage/logs/laravel.log`.

**Hasil:**

Aktivitas pembuatan Product berhasil dicatat pada Laravel log.

#### 2. Error Monitoring

**Pengertian:**

Error Monitoring merupakan proses memantau dan mencatat error yang terjadi pada aplikasi agar developer dapat mengetahui penyebab masalah dan melakukan perbaikan.

Laravel menyediakan beberapa level logging, salah satunya `Log::error()` untuk mencatat error.

**Contoh penerapan:**

```php
try {
    $product = $productService->createProduct($validated);

} catch (\Exception $e) {

    Log::error(
        'Gagal membuat product: ' . $e->getMessage()
    );

}
```

Keterangan:
- `try` menjalankan proses yang berpotensi menimbulkan exception.
- `catch` menangkap exception yang terjadi.
- `$e->getMessage()` mengambil pesan error.
- `Log::error()` mencatat pesan error ke Laravel log.

**Aksi Praktik:**
- Menambahkan `Log::error()` pada blok `catch` ProductController.
- Melakukan simulasi exception menggunakan `throw new \Exception()`.
- Menguji response error melalui Postman.
- Memeriksa pesan error pada Laravel log.

**Hasil:**

Simulasi error berhasil ditangkap oleh blok `catch` dan pesan error berhasil dicatat ke `storage/logs/laravel.log`.

#### 3. Performance Monitoring

**Pengertian:**

Performance Monitoring merupakan proses mengukur dan memantau performa aplikasi untuk mengetahui waktu yang dibutuhkan suatu proses dalam menjalankan tugasnya.

Pengukuran ini dapat membantu mengidentifikasi proses yang membutuhkan waktu terlalu lama.

**Contoh penerapan menggunakan microtime():**

```php
$start = microtime(true);

$products = Product::select(
    'id',
    'name',
    'price'
)->paginate(5);

$end = microtime(true);

$time = ($end - $start) * 1000;

Log::info(
    "Database query time: {$time} ms"
);
```

Keterangan:
- `microtime(true)` mengambil waktu saat ini dengan presisi tinggi.
- `$start` menyimpan waktu sebelum proses.
- `$end` menyimpan waktu setelah proses.
- Selisih waktu dikalikan 1000 untuk mengubah detik menjadi milidetik.
- `Log::info()` mencatat hasil pengukuran.

**Aksi Praktik:**
- Menambahkan pengukuran waktu pada ProductRepository.
- Menggunakan `microtime(true)` sebelum dan sesudah proses pengambilan data.
- Mencatat hasil pengukuran ke Laravel log.
- Menguji endpoint Product melalui Postman.
- Menganalisis hasil waktu eksekusi.

**Hasil:**

Pada pengujian, waktu eksekusi pengambilan data Product tercatat sekitar 263,63 ms.

Pengukuran tersebut merupakan durasi bagian kode yang diberi instrumentasi, bukan keseluruhan waktu response API.

#### 4. Troubleshooting

**Pengertian:**

Troubleshooting merupakan proses mengidentifikasi, menganalisis, dan memperbaiki masalah yang terjadi pada aplikasi.

Proses ini dilakukan dengan memeriksa pesan error, membaca log, menemukan sumber masalah, kemudian menguji kembali perbaikannya.

**Tahapan Troubleshooting:**

1. Mengidentifikasi masalah yang terjadi.
2. Memeriksa response API dan status HTTP.
3. Membaca pesan error pada Laravel log.
4. Menemukan bagian kode yang menyebabkan masalah.
5. Melakukan perbaikan.
6. Menguji kembali aplikasi untuk memastikan masalah telah teratasi.

**Aksi Praktik:**
- Mengamati response error melalui Postman.
- Membedakan error validasi dengan exception.
- Memeriksa pesan error pada `storage/logs/laravel.log`.
- Menggunakan informasi error untuk memahami penyebab masalah.
- Melakukan pengujian ulang setelah perbaikan.

**Hasil:**

Memahami penggunaan Laravel log dan response API sebagai sumber informasi untuk mengidentifikasi serta menganalisis masalah pada aplikasi backend.

---

# 4. Hasil Akhir Pembelajaran

Setelah menyelesaikan materi Pengayaan Backend, hasil pembelajaran yang diperoleh adalah:

1. Mampu mengidentifikasi dan mengoptimalkan query database menggunakan Eager Loading, Indexing, dan Pagination.
2. Memahami cara menganalisis waktu eksekusi dan penggunaan resource aplikasi.
3. Mampu menerapkan Caching menggunakan Laravel Cache dan Redis.
4. Mampu mengoptimalkan response API melalui pemilihan kolom, validasi, dan Rate Limiting.
5. Mampu membuat serta menjalankan Background Job, Job Scheduling, dan Message Queue.
6. Mampu mencatat aktivitas dan error aplikasi menggunakan Laravel Logging.
7. Mampu mengukur waktu eksekusi proses serta melakukan analisis awal terhadap performa aplikasi.
8. Mampu melakukan troubleshooting berdasarkan response API dan Laravel log.

## 5. Evaluasi Pembelajaran

Evaluasi dilakukan melalui praktik langsung pada project `belajar-laravel-api`, pengujian endpoint menggunakan Postman, pemeriksaan database melalui phpMyAdmin, analisis query menggunakan EXPLAIN, pengukuran waktu eksekusi, serta pengujian fitur caching dan queue.

Hasil evaluasi berupa penerapan solusi terhadap permasalahan backend dan pemahaman terhadap konsep optimasi, performa, pemrosesan tugas, serta monitoring aplikasi.

**Status Pembelajaran: Selesai**