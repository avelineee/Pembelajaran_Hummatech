# 3.3 REST API — Laravel

## 1. Pendahuluan

REST API (Representational State Transfer Application Programming Interface) merupakan pendekatan dalam pengembangan API yang memungkinkan aplikasi saling berkomunikasi melalui protokol HTTP.

REST API digunakan untuk mengirimkan request dari client ke server dan menerima response dari server dalam format tertentu, seperti JSON.

Pada pembelajaran ini, digunakan **Laravel** sebagai framework backend untuk membangun REST API, **MySQL** sebagai database, **Laragon** sebagai lingkungan server lokal, dan **Postman** untuk menguji endpoint API.

API yang dibuat berfokus pada pengelolaan data Product dan Category menggunakan operasi CRUD (Create, Read, Update, Delete).

## 2. Tujuan Pembelajaran

1. Memahami konsep HTTP dan REST API.
2. Memahami penggunaan HTTP Methods: GET, POST, PUT, PATCH, dan DELETE.
3. Memahami endpoint dan routing pada Laravel.
4. Memahami request dan response API.
5. Memahami HTTP Status Codes.
6. Memahami format pertukaran data JSON.
7. Mengintegrasikan REST API dengan database.
8. Mengimplementasikan validasi input dan error handling dasar.
9. Mampu menguji endpoint menggunakan Postman.

## 3. Materi Pembelajaran

### 3.1 Konsep HTTP dan REST API

**HTTP (Hypertext Transfer Protocol)** merupakan protokol komunikasi yang digunakan untuk pertukaran data antara client dan server.

Dalam REST API, client mengirimkan HTTP request kepada server melalui endpoint tertentu. Server kemudian memproses request dan mengirimkan HTTP response.

Contoh alur komunikasi:

```text
Client (Postman / Frontend)
          |
          | HTTP Request
          v
     Laravel API
          |
          | Memproses Request
          v
       Database
          |
          | Hasil Query
          v
     Laravel API
          |
          | HTTP Response (JSON)
          v
         Client
```

**REST (Representational State Transfer)** merupakan gaya arsitektur untuk membangun layanan API dengan memanfaatkan prinsip komunikasi HTTP.

Karakteristik REST API:

- Menggunakan HTTP Methods untuk menentukan operasi.
- Memiliki endpoint untuk mengakses resource.
- Menggunakan format pertukaran data seperti JSON.
- Memisahkan client dan server.
- Setiap request membawa informasi yang diperlukan untuk diproses oleh server.

Contoh resource pada aplikasi toko:

- `/api/products` untuk mengelola produk.
- `/api/categories` untuk mengelola kategori.

### 3.2 HTTP Methods

HTTP Methods digunakan untuk menentukan jenis operasi yang ingin dilakukan client terhadap resource pada server.

| Method | Fungsi | Contoh |
|---|---|---|
| GET | Mengambil data | Menampilkan daftar produk |
| POST | Menambahkan data baru | Membuat produk |
| PUT | Memperbarui seluruh data resource | Mengubah seluruh informasi produk |
| PATCH | Memperbarui sebagian data resource | Mengubah harga produk |
| DELETE | Menghapus data | Menghapus produk |

#### A. GET

Digunakan untuk mengambil data dari server.

Contoh:

```http
GET /api/products
```

Fungsi: Menampilkan seluruh data produk.

#### B. POST

Digunakan untuk mengirimkan data baru ke server.

Contoh:

```http
POST /api/products
```

Body JSON:

```json
{
    "name": "Keyboard",
    "description": "Keyboard mekanik",
    "price": 250000,
    "stock": 10
}
```

Fungsi: Menambahkan produk baru ke database.

#### C. PUT

Digunakan untuk memperbarui representasi resource secara keseluruhan.

Contoh:

```http
PUT /api/products/1
```

Body JSON:

```json
{
    "name": "Keyboard Mechanical",
    "description": "Keyboard mechanical RGB",
    "price": 300000,
    "stock": 15
}
```

Fungsi: Memperbarui informasi produk berdasarkan ID.

#### D. PATCH

Digunakan untuk memperbarui sebagian informasi resource.

Contoh:

```http
PATCH /api/products/1
```

Body JSON:

```json
{
    "price": 275000
}
```

Fungsi: Mengubah harga produk tanpa mengirimkan seluruh informasi produk.

#### E. DELETE

Digunakan untuk menghapus resource dari server.

Contoh:

```http
DELETE /api/products/1
```

Fungsi: Menghapus produk berdasarkan ID.

### 3.3 Endpoint dan Routing

**Endpoint** merupakan alamat URL yang digunakan client untuk mengakses resource atau menjalankan operasi tertentu pada API.

**Routing** merupakan proses menentukan bagaimana server menangani request berdasarkan URL dan HTTP Method yang diterima.

Pada Laravel, routing API didefinisikan pada file:

```text
routes/api.php
```

Contoh routing:

```php
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\ProductController;

Route::get('/products', [ProductController::class, 'index']);
Route::post('/products', [ProductController::class, 'store']);
Route::get('/products/{id}', [ProductController::class, 'show']);
Route::put('/products/{id}', [ProductController::class, 'update']);
Route::patch('/products/{id}', [ProductController::class, 'partialUpdate']);
Route::delete('/products/{id}', [ProductController::class, 'destroy']);
```

Penjelasan:

- `Route::get()` digunakan untuk membuat route GET.
- `Route::post()` digunakan untuk membuat route POST.
- `Route::put()` digunakan untuk membuat route PUT.
- `Route::patch()` digunakan untuk membuat route PATCH.
- `Route::delete()` digunakan untuk membuat route DELETE.
- `'/products/{id}'` merupakan parameter dinamis untuk menentukan ID produk.
- `ProductController::class` menentukan controller yang menangani request.
- `index`, `store`, `show`, `update`, `partialUpdate`, dan `destroy` merupakan method pada controller.

#### Melihat daftar route

```bash
php artisan route:list
```

Fungsi: Menampilkan daftar route yang terdaftar pada aplikasi Laravel, termasuk HTTP Method, URI, dan controller yang digunakan.

### 3.4 Request dan Response

**Request** merupakan permintaan yang dikirimkan client kepada server.

**Response** merupakan hasil yang dikirimkan server setelah memproses request.

#### A. Request

Request dapat berisi beberapa informasi:

- URL endpoint yang dituju.
- HTTP Method.
- Header.
- Parameter.
- Request Body.

Contoh request body JSON:

```json
{
    "name": "Mouse Wireless",
    "description": "Mouse tanpa kabel",
    "price": 100000,
    "stock": 20
}
```

Pada Laravel, data request dapat diakses menggunakan objek `Request`.

Contoh:

```php
use Illuminate\Http\Request;

public function store(Request $request)
{
    $name = $request->input('name');
    $price = $request->input('price');
}
```

Fungsi:

- `Request $request`: Menerima informasi request dari client.
- `$request->input('name')`: Mengambil nilai dari field `name`.
- `$request->input('price')`: Mengambil nilai dari field `price`.

#### B. Response

Response merupakan hasil pemrosesan server yang dikirimkan kepada client.

Contoh response JSON:

```json
{
    "success": true,
    "message": "Product retrieved successfully!",
    "data": {
        "id": 1,
        "name": "Keyboard",
        "description": "Keyboard mekanik",
        "price": 250000,
        "stock": 10
    }
}
```

Pada Laravel, response JSON dapat dibuat menggunakan:

```php
return response()->json([
    'success' => true,
    'message' => 'Product retrieved successfully!',
    'data' => $product
], 200);
```

Fungsi:

- `response()->json()`: Menghasilkan response dalam format JSON.
- `success`: Menunjukkan status keberhasilan operasi.
- `message`: Memberikan informasi hasil operasi.
- `data`: Menampung data yang dikirimkan.
- `200`: Menentukan HTTP Status Code response.

### 3.5 HTTP Status Codes

HTTP Status Code merupakan kode angka yang menunjukkan hasil pemrosesan request oleh server.

#### A. 2xx — Success

| Status Code | Arti | Penggunaan |
|---|---|---|
| 200 OK | Request berhasil | Berhasil mengambil, mengubah, atau menghapus data |
| 201 Created | Resource berhasil dibuat | Berhasil menambahkan produk |

#### B. 4xx — Client Error

| Status Code | Arti | Penggunaan |
|---|---|---|
| 400 Bad Request | Request tidak valid | Format request tidak sesuai |
| 401 Unauthorized | Belum terautentikasi | Belum login atau token tidak valid |
| 403 Forbidden | Tidak memiliki izin | User tidak memiliki akses |
| 404 Not Found | Resource tidak ditemukan | ID produk tidak tersedia |
| 422 Unprocessable Content | Data tidak lolos validasi | Nama produk kosong atau harga tidak valid |

#### C. 5xx — Server Error

| Status Code | Arti | Penggunaan |
|---|---|---|
| 500 Internal Server Error | Terjadi kesalahan pada server | Kesalahan pemrosesan aplikasi |

Contoh penggunaan status code pada Laravel:

```php
return response()->json([
    'success' => true,
    'message' => 'Product created successfully!',
    'data' => $product
], 201);
```

Status code 201 digunakan karena operasi berhasil membuat resource baru.

### 3.6 Format Data JSON

**JSON (JavaScript Object Notation)** merupakan format pertukaran data yang ringan dan mudah dibaca oleh manusia maupun mesin.

JSON sering digunakan dalam REST API untuk mengirimkan data antara client dan server.

Contoh JSON object:

```json
{
    "id": 1,
    "name": "Keyboard",
    "price": 250000,
    "stock": 10,
    "is_available": true
}
```

Jenis data JSON:

| Tipe Data | Contoh |
|---|---|
| String | `"name": "Keyboard"` |
| Number | `"price": 250000` |
| Boolean | `"is_available": true` |
| Null | `"description": null` |
| Array | `"tags": ["gaming", "wireless"]` |
| Object | `"category": {"id": 1, "name": "Elektronik"}` |

Contoh JSON array:

```json
{
    "success": true,
    "message": "Products retrieved successfully!",
    "data": [
        {
            "id": 1,
            "name": "Keyboard",
            "price": 250000
        },
        {
            "id": 2,
            "name": "Mouse",
            "price": 100000
        }
    ]
}
```

JSON memiliki aturan penulisan:

- Menggunakan tanda kurung kurawal `{}` untuk object.
- Menggunakan tanda kurung siku `[]` untuk array.
- Nama properti dan string menggunakan tanda kutip ganda.
- Pasangan key dan value dipisahkan menggunakan titik dua.
- Setiap pasangan properti dipisahkan dengan koma.

### 3.7 Integrasi REST API dengan Database

REST API membutuhkan database untuk menyimpan dan mengelola data yang dikirimkan oleh client.

Pada Laravel, integrasi database dapat dilakukan menggunakan **Eloquent ORM**.

Eloquent ORM merupakan fitur Laravel yang digunakan untuk berinteraksi dengan database melalui model tanpa harus selalu menulis query SQL secara langsung.

#### A. Konfigurasi Database

Konfigurasi database Laravel dilakukan melalui file:

```text
.env
```

Contoh konfigurasi MySQL:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=belajar_laravel_api
DB_USERNAME=root
DB_PASSWORD=
```

Penjelasan:

- `DB_CONNECTION`: Jenis database yang digunakan.
- `DB_HOST`: Alamat database server.
- `DB_PORT`: Port database server.
- `DB_DATABASE`: Nama database.
- `DB_USERNAME`: Username database.
- `DB_PASSWORD`: Password database.

#### B. Membuat Model dan Migration

Model digunakan untuk merepresentasikan tabel database dan mengelola data melalui Eloquent ORM.

Migration digunakan untuk mendefinisikan struktur tabel database melalui kode PHP.

Membuat model sekaligus migration:

```bash
php artisan make:model Product -m
```

Fungsi: Membuat file model `Product` dan file migration untuk tabel products.

Contoh migration:

```php
Schema::create('products', function (Blueprint $table) {
    $table->id();
    $table->string('name', 150);
    $table->text('description')->nullable();
    $table->decimal('price', 10, 2);
    $table->integer('stock');
    $table->timestamps();
});
```

Penjelasan:

- `$table->id()`: Membuat kolom ID sebagai Primary Key auto-increment.
- `$table->string()`: Membuat kolom teks.
- `$table->text()`: Membuat kolom teks panjang.
- `nullable()`: Mengizinkan nilai NULL.
- `$table->decimal()`: Membuat kolom angka desimal.
- `$table->integer()`: Membuat kolom bilangan bulat.
- `$table->timestamps()`: Membuat kolom `created_at` dan `updated_at`.

#### C. Menjalankan Migration

```bash
php artisan migrate
```

Fungsi: Menjalankan migration untuk membuat atau memperbarui struktur tabel pada database.

Melihat status migration:

```bash
php artisan migrate:status
```

Fungsi: Melihat daftar migration yang sudah dan belum dijalankan.

#### D. Membuat Model

Contoh file `app/Models/Product.php`:

```php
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

`$fillable` digunakan untuk menentukan kolom yang boleh diisi melalui mass assignment.

Hal ini membantu membatasi field yang dapat diisi ketika menggunakan metode seperti `Product::create()`.

#### E. Mengakses Data Menggunakan Eloquent

Mengambil seluruh produk:

```php
$products = Product::all();
```

Mengambil satu produk berdasarkan ID:

```php
$product = Product::find($id);
```

Menambahkan produk:

```php
$product = Product::create([
    'name' => 'Keyboard',
    'description' => 'Keyboard mekanik',
    'price' => 250000,
    'stock' => 10
]);
```

Mengubah produk:

```php
$product->update([
    'price' => 275000
]);
```

Menghapus produk:

```php
$product->delete();
```

Penjelasan:

- `Product::all()`: Mengambil seluruh data produk.
- `Product::find($id)`: Mencari produk berdasarkan Primary Key.
- `Product::create()`: Membuat record baru.
- `$product->update()`: Memperbarui record.
- `$product->delete()`: Menghapus record.

### 3.8 Validasi Input

Validasi merupakan proses memeriksa data yang dikirimkan client sebelum data diproses atau disimpan ke database.

Validasi bertujuan untuk menjaga kualitas data dan mencegah data yang tidak sesuai masuk ke dalam sistem.

Pada Laravel, validasi dapat dilakukan menggunakan method `validate()` dari objek Request.

Contoh:

```php
$request->validate([
    'name' => 'required|string|max:150',
    'description' => 'nullable|string',
    'price' => 'required|numeric',
    'stock' => 'required|integer'
]);
```

Penjelasan aturan validasi:

| Rule | Fungsi |
|---|---|
| `required` | Field wajib diisi |
| `nullable` | Field boleh bernilai NULL |
| `string` | Nilai harus berupa teks |
| `numeric` | Nilai harus berupa angka |
| `integer` | Nilai harus berupa bilangan bulat |
| `max:150` | Membatasi panjang teks maksimal 150 karakter |

Contoh penerapan pada method store:

```php
public function store(Request $request)
{
    $validated = $request->validate([
        'name' => 'required|string|max:150',
        'description' => 'nullable|string',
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
```

Jika validasi gagal pada request API, Laravel akan mengembalikan response error dengan status HTTP 422 dan informasi kesalahan validasi.

### 3.9 Error Handling

Error handling merupakan proses menangani kesalahan yang terjadi selama aplikasi berjalan agar API memberikan response yang sesuai dan mudah dipahami client.

Contoh kesalahan:

- Data tidak ditemukan.
- Input tidak memenuhi aturan validasi.
- Request tidak sesuai.
- Terjadi kesalahan pada server.

Contoh menangani data yang tidak ditemukan:

```php
public function show($id)
{
    $product = Product::find($id);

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
```

Penjelasan:

- `Product::find($id)`: Mencari produk berdasarkan ID.
- `if (!$product)`: Memeriksa apakah produk tidak ditemukan.
- `404`: Mengirimkan status Not Found.
- `200`: Mengirimkan status OK jika data ditemukan.

Error handling membantu API memberikan informasi kesalahan yang jelas tanpa membuat client harus memahami proses internal server.

### 3.10 CRUD pada REST API

CRUD merupakan singkatan dari:

- **Create:** Menambahkan data.
- **Read:** Membaca atau menampilkan data.
- **Update:** Mengubah data.
- **Delete:** Menghapus data.

Dalam Laravel, operasi CRUD dapat diimplementasikan melalui Controller dan Model.

Membuat controller:

```bash
php artisan make:controller ProductController
```

Fungsi: Membuat controller untuk menangani request dan response terkait resource Product.

Contoh implementasi CRUD:

#### A. READ — Menampilkan seluruh produk

```php
public function index()
{
    $products = Product::all();

    return response()->json([
        'success' => true,
        'message' => 'Products retrieved successfully!',
        'data' => $products
    ], 200);
}
```

Endpoint:

```http
GET /api/products
```

#### B. READ — Menampilkan satu produk

```php
public function show($id)
{
    $product = Product::find($id);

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
```

Endpoint:

```http
GET /api/products/1
```

#### C. CREATE — Menambahkan produk

```php
public function store(Request $request)
{
    $validated = $request->validate([
        'name' => 'required|string|max:150',
        'description' => 'nullable|string',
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
```

Endpoint:

```http
POST /api/products
```

#### D. UPDATE — Memperbarui seluruh informasi produk

```php
public function update(Request $request, $id)
{
    $product = Product::find($id);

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

    $product->update($validated);

    return response()->json([
        'success' => true,
        'message' => 'Product updated successfully!',
        'data' => $product
    ], 200);
}
```

Endpoint:

```http
PUT /api/products/1
```

#### E. PARTIAL UPDATE — Memperbarui sebagian informasi produk

```php
public function partialUpdate(Request $request, $id)
{
    $product = Product::find($id);

    if (!$product) {
        return response()->json([
            'success' => false,
            'message' => 'Product not found!'
        ], 404);
    }

    $validated = $request->validate([
        'name' => 'sometimes|required|string|max:150',
        'description' => 'sometimes|nullable|string',
        'price' => 'sometimes|required|numeric',
        'stock' => 'sometimes|required|integer'
    ]);

    $product->update($validated);

    return response()->json([
        'success' => true,
        'message' => 'Product updated successfully!',
        'data' => $product
    ], 200);
}
```

Endpoint:

```http
PATCH /api/products/1
```

Keterangan: Rule `sometimes` membuat validasi dijalankan hanya jika field dikirimkan dalam request. Dengan demikian, client dapat mengubah sebagian field saja.

#### F. DELETE — Menghapus produk

```php
public function destroy($id)
{
    $product = Product::find($id);

    if (!$product) {
        return response()->json([
            'success' => false,
            'message' => 'Product not found!'
        ], 404);
    }

    $product->delete();

    return response()->json([
        'success' => true,
        'message' => 'Product deleted successfully!'
    ], 200);
}
```

Endpoint:

```http
DELETE /api/products/1
```

### 3.11 CRUD Category

Selain Product, pembelajaran juga mencakup pengelolaan data Category.

Category digunakan untuk mengelompokkan produk berdasarkan jenis atau kategori tertentu.

Membuat model dan migration:

```bash
php artisan make:model Category -m
```

Contoh struktur migration:

```php
Schema::create('categories', function (Blueprint $table) {
    $table->id();
    $table->string('name', 100);
    $table->text('description')->nullable();
    $table->timestamps();
});
```

Contoh `$fillable` pada model Category:

```php
protected $fillable = [
    'name',
    'description'
];
```

Endpoint Category:

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/api/categories` | Menampilkan seluruh kategori |
| POST | `/api/categories` | Menambahkan kategori |
| GET | `/api/categories/{id}` | Menampilkan kategori berdasarkan ID |
| PUT | `/api/categories/{id}` | Memperbarui seluruh data kategori |
| PATCH | `/api/categories/{id}` | Memperbarui sebagian data kategori |
| DELETE | `/api/categories/{id}` | Menghapus kategori |

CRUD Category menggunakan konsep yang sama dengan CRUD Product, tetapi disesuaikan dengan field `name` dan `description`.

### 3.12 Pengujian REST API Menggunakan Postman

**Postman** merupakan aplikasi yang digunakan untuk mengirimkan request HTTP dan menguji response dari API.

Postman membantu developer memastikan setiap endpoint berjalan sesuai dengan fungsi yang diharapkan.

#### A. Menjalankan Laravel Server

```bash
php artisan serve
```

Fungsi: Menjalankan development server Laravel secara lokal.

Secara default, aplikasi dapat diakses melalui:

```text
http://127.0.0.1:8000
```

#### B. Menguji Endpoint GET

- Method: GET
- URL: `http://127.0.0.1:8000/api/products`

Fungsi: Mengambil seluruh data produk.

#### C. Menguji Endpoint POST

- Method: POST
- URL: `http://127.0.0.1:8000/api/products`
- Body: raw
- Format: JSON

Contoh:

```json
{
    "name": "Keyboard",
    "description": "Keyboard mekanik",
    "price": 250000,
    "stock": 10
}
```

Fungsi: Mengirimkan data produk baru ke API.

#### D. Menguji Endpoint PUT

- Method: PUT
- URL: `http://127.0.0.1:8000/api/products/1`
- Body: raw JSON

Fungsi: Memperbarui seluruh informasi produk.

#### E. Menguji Endpoint PATCH

- Method: PATCH
- URL: `http://127.0.0.1:8000/api/products/1`
- Body: raw JSON

Contoh:

```json
{
    "stock": 20
}
```

Fungsi: Memperbarui sebagian informasi produk.

#### F. Menguji Endpoint DELETE

- Method: DELETE
- URL: `http://127.0.0.1:8000/api/products/1`

Fungsi: Menghapus produk berdasarkan ID.

#### G. Pengujian Validasi

Contoh mengirim request tanpa field `name`:

```json
{
    "description": "Produk percobaan",
    "price": 100000,
    "stock": 5
}
```

Hasil yang diharapkan: API memberikan status `422 Unprocessable Content` karena field `name` wajib diisi.

#### H. Pengujian Data Tidak Ditemukan

Contoh:

```http
GET /api/products/9999
```

Hasil yang diharapkan: API memberikan status `404 Not Found` jika ID tersebut tidak tersedia.

### 3.13 Dokumentasi Endpoint API

Dokumentasi endpoint digunakan untuk menjelaskan cara client berkomunikasi dengan API.

Contoh dokumentasi Product:

| Method | Endpoint | Fungsi | Status Berhasil |
|---|---|---|---|
| GET | `/api/products` | Menampilkan seluruh produk | 200 |
| POST | `/api/products` | Menambahkan produk | 201 |
| GET | `/api/products/{id}` | Menampilkan detail produk | 200 |
| PUT | `/api/products/{id}` | Memperbarui seluruh produk | 200 |
| PATCH | `/api/products/{id}` | Memperbarui sebagian produk | 200 |
| DELETE | `/api/products/{id}` | Menghapus produk | 200 |

Contoh dokumentasi Category:

| Method | Endpoint | Fungsi | Status Berhasil |
|---|---|---|---|
| GET | `/api/categories` | Menampilkan seluruh kategori | 200 |
| POST | `/api/categories` | Menambahkan kategori | 201 |
| GET | `/api/categories/{id}` | Menampilkan detail kategori | 200 |
| PUT | `/api/categories/{id}` | Memperbarui seluruh kategori | 200 |
| PATCH | `/api/categories/{id}` | Memperbarui sebagian kategori | 200 |
| DELETE | `/api/categories/{id}` | Menghapus kategori | 200 |

## 4. Aktivitas Pembelajaran

Aktivitas yang dilakukan selama pembelajaran:

1. Mempelajari konsep HTTP dan REST API.
2. Memahami HTTP Methods GET, POST, PUT, PATCH, dan DELETE.
3. Mempelajari endpoint dan routing pada Laravel.
4. Memahami request dan response dalam format JSON.
5. Mempelajari HTTP Status Codes.
6. Menghubungkan Laravel dengan database MySQL.
7. Membuat model, migration, dan controller.
8. Mengimplementasikan CRUD Product.
9. Mengimplementasikan CRUD Category.
10. Menerapkan validasi input menggunakan Laravel.
11. Menangani error seperti data tidak ditemukan dan validasi gagal.
12. Menguji endpoint menggunakan Postman.
13. Mendokumentasikan endpoint API yang telah dibuat.

## 5. Kesimpulan

Melalui pembelajaran REST API, diperoleh pemahaman mengenai komunikasi antara client dan server menggunakan protokol HTTP. Setiap operasi API menggunakan HTTP Methods yang sesuai, seperti GET untuk mengambil data, POST untuk menambahkan data, PUT dan PATCH untuk memperbarui data, serta DELETE untuk menghapus data.

Implementasi REST API menggunakan Laravel juga memberikan pemahaman mengenai routing, controller, model, migration, Eloquent ORM, validasi input, dan error handling.

Hasil praktik berupa REST API untuk pengelolaan Product dan Category yang terintegrasi dengan database MySQL serta dapat diuji menggunakan Postman.

Pembelajaran ini menjadi dasar dalam pengembangan backend karena REST API berperan sebagai penghubung antara frontend dan database melalui server.

## 6. Deliverable

- REST API Laravel dengan fitur CRUD Product.
- REST API Laravel dengan fitur CRUD Category.
- Integrasi REST API dengan database MySQL.
- Implementasi validasi input dan error handling dasar.
- Pengujian endpoint menggunakan Postman.
- Dokumentasi endpoint, HTTP Methods, request, response, dan HTTP Status Codes.

## 7. Kriteria Penyelesaian

1. Mampu menjelaskan konsep HTTP dan REST API.
2. Mampu membuat endpoint menggunakan HTTP Methods yang sesuai.
3. Mampu menghubungkan Laravel API dengan database MySQL.
4. Mampu mengimplementasikan operasi CRUD.
5. Mampu menerapkan validasi input dan menangani error dasar.
6. Mampu menguji endpoint menggunakan Postman.
7. API berjalan sesuai fungsi dan memberikan response yang sesuai.