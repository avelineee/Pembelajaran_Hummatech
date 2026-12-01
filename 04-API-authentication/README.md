# 3.4 API Authentication — Laravel & JWT

## 1. Pendahuluan

API Authentication merupakan mekanisme keamanan yang digunakan untuk memastikan bahwa pengguna yang mengakses REST API adalah pengguna yang telah terdaftar dan memiliki identitas yang valid.

Dalam pengembangan REST API, authentication diperlukan agar endpoint tertentu tidak dapat diakses oleh sembarang orang. Contohnya, pengguna harus login terlebih dahulu sebelum dapat melihat profil atau mengakses dashboard.

Pada pembelajaran ini, implementasi authentication menggunakan **JSON Web Token (JWT)** pada Laravel dengan package `php-open-source-saver/jwt-auth`.

Fitur yang dipelajari dan diimplementasikan meliputi:
- Registrasi pengguna (Register).
- Login pengguna (Login).
- Password hashing dan verification.
- Autentikasi menggunakan JWT.
- Middleware untuk melindungi endpoint.
- Authorization berdasarkan role ADMIN dan USER.
- Logout dan invalidasi token.
- Refresh Token.

---

## 2. Tujuan Pembelajaran

Setelah menyelesaikan materi ini, peserta diharapkan mampu:

1. Memahami konsep Authentication dan Authorization.
2. Memahami perbedaan Session-based dan Token-based Authentication.
3. Memahami struktur dan cara kerja JWT.
4. Menerapkan password hashing dan verification.
5. Membuat fitur Register dan Login.
6. Melindungi endpoint API menggunakan middleware.
7. Menerapkan pembatasan akses berdasarkan role pengguna.
8. Mengimplementasikan Logout dan Refresh Token.

---

## 3. Authentication dan Authorization

### 3.1 Authentication

Authentication adalah proses untuk memverifikasi identitas pengguna.

Tujuannya adalah memastikan bahwa pengguna benar-benar merupakan orang yang memiliki akun tersebut.

Contoh:
- Pengguna memasukkan email dan password.
- Sistem memeriksa apakah email terdaftar.
- Sistem memverifikasi password.
- Jika sesuai, pengguna berhasil login.

**Pertanyaan yang dijawab:** "Siapa kamu?"

### 3.2 Authorization

Authorization adalah proses menentukan hak akses pengguna setelah identitasnya berhasil diverifikasi.

Contoh:
- ADMIN dapat mengakses dashboard admin.
- USER hanya dapat mengakses fitur pengguna biasa.
- USER tidak diperbolehkan mengakses endpoint khusus ADMIN.

**Pertanyaan yang dijawab:** "Apa yang boleh kamu akses?"

### 3.3 Perbedaan Authentication dan Authorization

| Authentication | Authorization |
|---|---|
| Memverifikasi identitas pengguna | Memeriksa hak akses pengguna |
| Dilakukan saat proses login | Dilakukan saat pengguna mengakses resource |
| Menggunakan email dan password atau token | Menggunakan role dan permission |
| Menentukan apakah pengguna sudah terautentikasi | Menentukan apakah pengguna diizinkan mengakses endpoint |

Contoh alur:

1. Pengguna login menggunakan email dan password.
2. Sistem memverifikasi identitas pengguna (Authentication).
3. Pengguna mendapatkan JWT.
4. Pengguna mengakses endpoint dashboard.
5. Sistem memeriksa role pengguna (Authorization).
6. Jika role sesuai, akses diberikan. Jika tidak, akses ditolak.

---

## 4. Session-based dan Token-based Authentication

Keduanya merupakan pendekatan untuk mempertahankan status autentikasi pengguna.

### 4.1 Session-based Authentication

Session-based Authentication merupakan metode autentikasi yang menyimpan informasi sesi pengguna di server.

Alur kerja:
1. Pengguna login menggunakan email dan password.
2. Server memverifikasi data pengguna.
3. Server membuat session.
4. Identitas session disimpan di server.
5. Browser menerima session ID melalui cookie.
6. Browser mengirimkan cookie ketika melakukan request berikutnya.
7. Server memeriksa session ID untuk mengenali pengguna.

**Kelebihan:**
- Session dapat dikontrol dan dihapus langsung oleh server.
- Cocok untuk aplikasi web yang menggunakan session dan cookie.

**Kekurangan:**
- Server perlu mengelola penyimpanan session.
- Pengelolaan session dapat menjadi lebih kompleks ketika aplikasi berjalan di banyak server.

### 4.2 Token-based Authentication

Token-based Authentication merupakan metode autentikasi yang menggunakan token sebagai bukti bahwa pengguna telah berhasil login.

Alur kerja:
1. Pengguna login.
2. Server memverifikasi email dan password.
3. Server menghasilkan token.
4. Client menyimpan token.
5. Client mengirimkan token pada request berikutnya.
6. Server memverifikasi token.
7. Jika valid, request dapat diproses.

Pada praktik ini, token yang digunakan adalah JWT.

**Kelebihan:**
- Cocok digunakan untuk REST API.
- Tidak harus menyimpan session pengguna di server.
- Token dapat dikirim melalui HTTP Authorization Header.

**Kekurangan:**
- Token yang dicuri dapat disalahgunakan selama masih valid.
- Perlu pengelolaan masa berlaku dan invalidasi token.

### 4.3 Perbedaan Session-based dan Token-based

| Session-based | Token-based |
|---|---|
| Menggunakan session ID | Menggunakan token |
| Data session dikelola server | Informasi dapat disimpan dalam token |
| Umumnya menggunakan cookie | Umumnya menggunakan Authorization Header |
| Server mengelola session | Server memverifikasi token |

---

## 5. JSON Web Token (JWT)

### 5.1 Pengertian JWT

JSON Web Token (JWT) adalah standar token berbentuk JSON yang digunakan untuk mengirimkan informasi atau klaim antar pihak secara aman.

JWT sering digunakan dalam REST API untuk membuktikan bahwa pengguna telah berhasil melakukan autentikasi.

Setelah pengguna berhasil login, server menghasilkan JWT yang nantinya digunakan untuk mengakses endpoint yang dilindungi.

### 5.2 Struktur JWT

JWT terdiri dari tiga bagian yang dipisahkan oleh tanda titik (`.`).

```text
xxxxx.yyyyy.zzzzz
```

Ketiga bagian tersebut adalah:

**1. Header**

Berisi informasi mengenai tipe token dan algoritma yang digunakan untuk tanda tangan digital.

Contoh:

```json
{
    "typ": "JWT",
    "alg": "HS256"
}
```

**2. Payload**

Berisi informasi atau klaim mengenai token, seperti identitas pengguna dan waktu kedaluwarsa.

Contoh:

```json
{
    "sub": 1,
    "iat": 1796100000,
    "exp": 1796103600
}
```

Keterangan:
- `sub`: Subject, biasanya berisi ID pengguna.
- `iat`: Issued At, waktu token dibuat.
- `exp`: Expiration Time, waktu token kedaluwarsa.

**3. Signature**

Merupakan tanda tangan digital yang digunakan untuk memverifikasi bahwa token dibuat oleh pihak yang memiliki secret key dan tidak mengalami perubahan.

Signature dibuat berdasarkan header, payload, dan secret key.

**Catatan:** Payload JWT hanya di-encode, bukan otomatis dienkripsi. Karena itu, jangan menyimpan password atau informasi rahasia di dalam payload.

### 5.3 Cara Kerja JWT

1. Pengguna mengirimkan email dan password.
2. Server memverifikasi data login.
3. Jika benar, server membuat JWT.
4. JWT dikirimkan kepada client.
5. Client menyimpan token dengan aman.
6. Client mengirimkan token setiap kali mengakses endpoint yang dilindungi.
7. Server memverifikasi signature dan masa berlaku token.
8. Jika token valid, pengguna dapat mengakses endpoint.

### 5.4 Authorization Header

JWT umumnya dikirimkan melalui HTTP Authorization Header.

Contoh:

```http
Authorization: Bearer <token>
```

Keterangan:
- `Authorization`: Header untuk mengirimkan informasi autentikasi.
- `Bearer`: Menunjukkan bahwa request menggunakan bearer token.
- `<token>`: JWT yang diperoleh setelah login.

---

## 6. Password Hashing dan Verification

### 6.1 Pengertian Password Hashing

Password hashing adalah proses mengubah password menjadi nilai hash menggunakan algoritma tertentu.

Tujuannya adalah melindungi password pengguna agar tidak disimpan dalam bentuk teks asli (plain text) di database.

Laravel menyediakan fitur hashing melalui `Hash` facade.

Contoh:

```php
use Illuminate\Support\Facades\Hash;

$password = Hash::make('password123');
```

Penjelasan:
- `Hash`: Facade Laravel untuk mengelola hashing.
- `Hash::make()`: Mengubah password menjadi hash.
- Hasil hash disimpan ke database, bukan password aslinya.

### 6.2 Password Verification

Password verification merupakan proses mencocokkan password yang dimasukkan pengguna dengan hash password yang tersimpan di database.

Contoh:

```php
Hash::check('password123', $user->password);
```

Penjelasan:
- Parameter pertama adalah password yang dimasukkan pengguna.
- Parameter kedua adalah hash password dari database.
- Menghasilkan `true` jika cocok dan `false` jika tidak cocok.

### 6.3 Perbedaan Hashing dan Encryption

| Hashing | Encryption |
|---|---|
| Bersifat satu arah | Dapat dikembalikan ke bentuk semula dengan kunci yang sesuai |
| Digunakan untuk melindungi password | Digunakan untuk melindungi data yang perlu dibaca kembali |
| Tidak memiliki proses decrypt | Memiliki proses decrypt |

**Kesimpulan:** Password sebaiknya disimpan menggunakan hashing, bukan encryption biasa atau plain text.

---

## 7. Implementasi JWT pada Laravel

### 7.1 Instalasi Package JWT

Pada praktik ini digunakan package `php-open-source-saver/jwt-auth`.

Install package menggunakan Composer:

```bash
composer require php-open-source-saver/jwt-auth
```

Perintah tersebut digunakan untuk menambahkan package JWT Authentication ke dalam project Laravel.

### 7.2 Generate JWT Secret

Jalankan perintah:

```bash
php artisan jwt:secret
```

Perintah ini menghasilkan secret key yang digunakan untuk membuat dan memverifikasi signature JWT.

Secret tersebut akan ditambahkan ke file `.env`:

```env
JWT_SECRET=your-generated-secret
```

Secret key harus dijaga kerahasiaannya dan tidak boleh dibagikan ke publik.

### 7.3 Konfigurasi Authentication Guard

Pada konfigurasi `config/auth.php`, guard API perlu menggunakan driver JWT.

Contoh konfigurasi:

```php
'guards' => [
    'api' => [
        'driver' => 'jwt',
        'provider' => 'users',
    ],
],
```

Penjelasan:
- `api`: Nama guard yang digunakan untuk autentikasi API.
- `driver`: Menentukan metode autentikasi, yaitu JWT.
- `provider`: Menentukan sumber data pengguna, yaitu users.

### 7.4 Implementasi JWT pada User Model

Model User perlu menggunakan kontrak JWT yang sesuai dengan package.

Contoh:

```php
use PHPOpenSourceSaver\JWTAuth\Contracts\JWTSubject;

class User extends Authenticatable implements JWTSubject
{
    public function getJWTIdentifier()
    {
        return $this->getKey();
    }

    public function getJWTCustomClaims()
    {
        return [];
    }
}
```

Penjelasan:
- `JWTSubject`: Kontrak yang diperlukan agar model dapat digunakan oleh JWT.
- `getJWTIdentifier()`: Menentukan identitas pengguna yang dimasukkan ke token.
- `getJWTCustomClaims()`: Menentukan klaim tambahan yang ingin dimasukkan ke token.

---

## 8. Implementasi Register dan Login

### 8.1 Register

Register adalah proses pembuatan akun baru oleh pengguna.

Pada proses ini, data pengguna disimpan ke database dan password harus di-hash terlebih dahulu.

Contoh implementasi:

```php
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;

public function register(Request $request)
{
    $validated = $request->validate([
        'name' => 'required|string|max:255',
        'email' => 'required|email|unique:users,email',
        'password' => 'required|string|min:8',
    ]);

    $user = User::create([
        'name' => $validated['name'],
        'email' => $validated['email'],
        'password' => Hash::make($validated['password']),
    ]);

    return response()->json([
        'success' => true,
        'message' => 'Register successful!',
        'data' => $user,
    ], 201);
}
```

Penjelasan:
- `Request $request`: Mengambil data yang dikirim oleh client.
- `$request->validate()`: Memvalidasi data yang masuk.
- `required`: Data wajib diisi.
- `email`: Memastikan format email valid.
- `unique:users,email`: Memastikan email belum digunakan.
- `Hash::make()`: Mengamankan password sebelum disimpan.
- `User::create()`: Membuat data pengguna baru.
- Status `201`: Menunjukkan resource berhasil dibuat.

**Catatan:** Pada implementasi sebenarnya, pastikan password tidak ikut dikirim kembali dalam response. Contoh di atas perlu menggunakan `$user->makeHidden('password')` atau mengembalikan hanya field pengguna yang aman.

### 8.2 Login

Login adalah proses autentikasi pengguna menggunakan email dan password yang telah terdaftar.

Jika data login benar, sistem akan menghasilkan JWT.

Contoh implementasi:

```php
use Illuminate\Http\Request;
use PHPOpenSourceSaver\JWTAuth\Facades\JWTAuth;

public function login(Request $request)
{
    $credentials = $request->validate([
        'email' => 'required|email',
        'password' => 'required|string',
    ]);

    if (!$token = JWTAuth::attempt($credentials)) {
        return response()->json([
            'success' => false,
            'message' => 'Invalid email or password',
        ], 401);
    }

    return response()->json([
        'success' => true,
        'message' => 'Login successful!',
        'data' => [
            'token' => $token,
            'token_type' => 'bearer',
        ],
    ], 200);
}
```

Penjelasan:
- `$credentials`: Menampung email dan password.
- `JWTAuth::attempt()`: Memeriksa kredensial dan menghasilkan token jika benar.
- `!$token`: Mengecek apakah proses login gagal.
- Status `401`: Menunjukkan autentikasi gagal.
- `token`: JWT yang harus digunakan pada request berikutnya.
- `token_type`: Jenis token yang digunakan, yaitu Bearer.

**Catatan:** `JWTAuth::attempt()` menggunakan mekanisme verifikasi password dari Laravel melalui user provider. Password yang tersimpan harus berupa hash.

---

## 9. Middleware Authentication

### 9.1 Pengertian Middleware

Middleware adalah lapisan yang berada di antara request dan aplikasi.

Middleware digunakan untuk memeriksa request sebelum diteruskan ke controller.

Dalam authentication, middleware berfungsi untuk memastikan bahwa pengguna sudah login dan memiliki token yang valid sebelum mengakses endpoint tertentu.

### 9.2 Cara Kerja Middleware JWT

1. Client mengirimkan request ke endpoint.
2. Middleware menerima request.
3. Middleware memeriksa token JWT.
4. Jika token tidak ada atau tidak valid, request ditolak.
5. Jika token valid, request diteruskan ke controller.

### 9.3 Protected Endpoint

Protected Endpoint adalah endpoint API yang hanya dapat diakses oleh pengguna yang telah terautentikasi.

Contoh:

```php
Route::middleware('auth:api')->group(function () {
    Route::get('/me', [AuthController::class, 'me']);
    Route::post('/logout', [AuthController::class, 'logout']);
});
```

Penjelasan:
- `Route::middleware()`: Menentukan middleware yang digunakan.
- `auth:api`: Menggunakan guard API untuk memeriksa autentikasi JWT.
- `group()`: Mengelompokkan beberapa route dengan middleware yang sama.
- `/me`: Endpoint untuk melihat data pengguna yang sedang login.
- `/logout`: Endpoint untuk mengakhiri sesi token.

Endpoint di dalam group hanya dapat diakses jika token valid.

---

## 10. Authorization Berdasarkan Role

### 10.1 Pengertian Role-based Authorization

Role-based Authorization merupakan metode pembatasan akses berdasarkan peran pengguna.

Pada praktik ini terdapat dua role:

| Role | Hak Akses |
|---|---|
| ADMIN | Dapat mengakses dashboard admin |
| USER | Hanya dapat mengakses fitur pengguna biasa |

### 10.2 Contoh Implementasi Role Middleware

Middleware dapat digunakan untuk memeriksa role pengguna setelah authentication berhasil.

Contoh sederhana:

```php
public function handle($request, Closure $next, $role)
{
    if (!$request->user() || $request->user()->role !== $role) {
        return response()->json([
            'success' => false,
            'message' => 'Forbidden access',
        ], 403);
    }

    return $next($request);
}
```

Penjelasan:
- `$request->user()`: Mengambil pengguna yang sudah terautentikasi.
- `role`: Memeriksa role pengguna.
- `!== $role`: Memastikan role pengguna sesuai dengan role yang dibutuhkan.
- `403`: Menunjukkan pengguna tidak memiliki izin akses.
- `$next($request)`: Meneruskan request jika pemeriksaan berhasil.

Middleware tersebut perlu didaftarkan sesuai mekanisme middleware pada versi Laravel yang digunakan.

### 10.3 Contoh Penggunaan pada Route

```php
Route::middleware(['auth:api', 'role:ADMIN'])->group(function () {
    Route::get('/admin/dashboard', [DashboardController::class, 'index']);
});
```

Alur akses:
- ADMIN login dan mendapatkan token, kemudian dapat mengakses dashboard.
- USER login dan mendapatkan token, tetapi tidak dapat mengakses dashboard admin.
- Pengguna tanpa token tidak dapat mengakses dashboard.

**Penting:** Authentication dan Authorization merupakan dua pemeriksaan berbeda. Pengguna bisa saja berhasil login, tetapi tetap tidak memiliki izin untuk mengakses endpoint tertentu.

---

## 11. Logout dan Token Invalidation

### 11.1 Pengertian Logout

Logout merupakan proses mengakhiri autentikasi pengguna.

Pada JWT, logout tidak cukup hanya menghapus token dari client. Jika token masih valid, token tersebut masih berpotensi digunakan oleh pihak lain yang memilikinya.

Karena itu, pada implementasi ini dilakukan invalidasi token menggunakan mekanisme blacklist dari package JWT.

### 11.2 Implementasi Logout

Contoh:

```php
public function logout()
{
    auth('api')->logout();

    return response()->json([
        'success' => true,
        'message' => 'Logout successful!',
    ], 200);
}
```

Penjelasan:
- `auth('api')`: Mengakses guard API.
- `logout()`: Menginvalidasi token yang sedang digunakan.
- Token yang sudah diinvalidasi tidak dapat digunakan kembali untuk mengakses endpoint yang dilindungi.

### 11.3 Cara Kerja Logout

1. Pengguna mengirim request logout.
2. Client mengirimkan JWT pada Authorization Header.
3. Middleware memverifikasi token.
4. Sistem menjalankan proses logout.
5. Token dimasukkan ke mekanisme blacklist.
6. Token lama tidak dapat digunakan kembali.

---

## 12. Refresh Token

### 12.1 Pengertian Refresh Token

Refresh Token merupakan mekanisme untuk mendapatkan token baru ketika token sebelumnya perlu diperbarui.

Pada package JWT yang digunakan, proses refresh dapat menghasilkan token baru berdasarkan token yang sedang digunakan, sesuai konfigurasi masa berlaku dan refresh window.

Tujuannya adalah agar pengguna tidak harus memasukkan email dan password kembali setiap kali access token perlu diperbarui.

### 12.2 Implementasi Refresh Token

Contoh:

```php
public function refresh()
{
    $token = auth('api')->refresh();

    return response()->json([
        'success' => true,
        'message' => 'Token refreshed successfully!',
        'data' => [
            'token' => $token,
            'token_type' => 'bearer',
        ],
    ], 200);
}
```

Penjelasan:
- `auth('api')`: Menggunakan guard API.
- `refresh()`: Membuat token baru.
- `$token`: Menampung JWT baru.
- Token baru digunakan untuk request selanjutnya.

### 12.3 Alur Refresh Token

1. Pengguna telah login dan memiliki JWT.
2. Token perlu diperbarui.
3. Client mengirim request refresh dengan token yang masih memenuhi ketentuan refresh.
4. Server memverifikasi token.
5. Server menghasilkan token baru.
6. Client menggunakan token baru.
7. Token lama tidak lagi dapat digunakan sesuai mekanisme rotasi token.

**Catatan:** Pada package ini, refresh token merupakan proses memperbarui JWT melalui token yang ada. Konsep ini berbeda dari sistem yang menggunakan dua token terpisah, yaitu access token dan refresh token.

---

## 13. Pengujian API Menggunakan Postman

Postman digunakan untuk menguji endpoint API, mengirim request, serta memeriksa response dari server.

### 13.1 Register

| Komponen | Nilai |
|---|---|
| Method | POST |
| Endpoint | `/api/jwt/register` |
| Body | JSON |

Contoh request:

```json
{
    "name": "Aveline",
    "email": "aveline@example.com",
    "password": "password123"
}
```

Hasil yang diharapkan:
- Status `201 Created`.
- Akun berhasil dibuat.
- Password tersimpan dalam bentuk hash.

### 13.2 Login

| Komponen | Nilai |
|---|---|
| Method | POST |
| Endpoint | `/api/jwt/login` |
| Body | JSON |

Contoh request:

```json
{
    "email": "aveline@example.com",
    "password": "password123"
}
```

Hasil yang diharapkan:
- Status `200 OK`.
- Login berhasil.
- Server mengembalikan JWT.

### 13.3 Mengakses Protected Endpoint

| Komponen | Nilai |
|---|---|
| Method | GET |
| Endpoint | `/api/jwt/me` |
| Authorization | Bearer Token |

Langkah:
1. Buka tab Authorization.
2. Pilih Bearer Token.
3. Masukkan JWT dari hasil login.
4. Kirim request.

Hasil yang diharapkan:
- Status `200 OK` jika token valid.
- Status `401 Unauthorized` jika token tidak ada, tidak valid, atau kedaluwarsa.

### 13.4 Logout

| Komponen | Nilai |
|---|---|
| Method | POST |
| Endpoint | `/api/jwt/logout` |
| Authorization | Bearer Token |

Hasil yang diharapkan:
- Status `200 OK`.
- Logout berhasil.
- Token lama tidak dapat digunakan kembali.

### 13.5 Refresh Token

| Komponen | Nilai |
|---|---|
| Method | POST |
| Endpoint | `/api/jwt/refresh` |
| Authorization | Bearer Token |

Hasil yang diharapkan:
- Status `200 OK`.
- Server memberikan token baru.
- Client menggunakan token terbaru untuk request berikutnya.

### 13.6 Pengujian Role ADMIN dan USER

| Pengguna | Endpoint Dashboard Admin | Hasil |
|---|---|---|
| ADMIN | GET `/api/admin/dashboard` | Berhasil (200) |
| USER | GET `/api/admin/dashboard` | Ditolak (403) |
| Tanpa token | GET `/api/admin/dashboard` | Ditolak (401) |

Pengujian ini memastikan bahwa sistem tidak hanya memeriksa apakah pengguna sudah login, tetapi juga memeriksa hak akses berdasarkan role.

---

## 14. HTTP Status Code pada Authentication

| Status Code | Pengertian | Contoh Penggunaan |
|---|---|---|
| 200 OK | Request berhasil | Login, logout, refresh berhasil |
| 201 Created | Resource berhasil dibuat | Register berhasil |
| 400 Bad Request | Request tidak sesuai | Format request tidak dapat diproses |
| 401 Unauthorized | Belum terautentikasi atau token tidak valid | Login gagal atau token tidak valid |
| 403 Forbidden | Tidak memiliki izin akses | USER mengakses dashboard ADMIN |
| 404 Not Found | Resource tidak ditemukan | Endpoint atau pengguna tidak ditemukan |
| 422 Unprocessable Content | Validasi gagal | Email tidak valid atau password kurang dari 8 karakter |
| 500 Internal Server Error | Kesalahan pada server | Terjadi error pada aplikasi |

**Perbedaan penting:**
- `401`: Pengguna belum berhasil membuktikan identitasnya.
- `403`: Identitas pengguna sudah diketahui, tetapi tidak memiliki izin untuk mengakses resource.

---

## 15. Dasar Pengamanan Endpoint API

Beberapa hal yang perlu diperhatikan untuk menjaga keamanan REST API:

### 15.1 Password Hashing

Jangan pernah menyimpan password dalam bentuk plain text. Gunakan `Hash::make()`.

### 15.2 Validasi Input

Setiap data yang diterima dari client harus divalidasi sebelum diproses.

### 15.3 Melindungi Endpoint

Gunakan middleware authentication untuk endpoint yang membutuhkan login.

### 15.4 Membatasi Hak Akses

Gunakan authorization atau role middleware untuk membatasi akses berdasarkan peran pengguna.

### 15.5 Menjaga Secret Key

Jangan membagikan `JWT_SECRET` dan jangan mengunggah file `.env` ke repository publik.

### 15.6 Menggunakan HTTPS

HTTPS mengenkripsi komunikasi antara client dan server sehingga token tidak mudah disadap selama proses pengiriman.

### 15.7 Mengatur Masa Berlaku Token

JWT sebaiknya memiliki masa berlaku agar token yang bocor tidak dapat digunakan selamanya.

### 15.8 Menghindari Informasi Sensitif

Jangan memasukkan password, secret key, atau informasi sensitif lainnya ke dalam payload JWT.

---

## 16. Istilah Penting yang Perlu Dipahami

| Istilah | Pengertian |
|---|---|
| Authentication | Proses memverifikasi identitas pengguna |
| Authorization | Proses menentukan hak akses pengguna |
| Session | Data yang digunakan server untuk mempertahankan status login |
| Token | Bukti autentikasi yang dikirimkan client |
| JWT | Standar token berbasis JSON |
| Header | Bagian JWT yang berisi metadata token |
| Payload | Bagian JWT yang berisi klaim atau informasi |
| Signature | Tanda tangan digital untuk memverifikasi token |
| Hashing | Proses mengubah data menjadi nilai hash satu arah |
| Verification | Proses memeriksa kecocokan password dengan hash |
| Middleware | Lapisan yang memeriksa request sebelum masuk ke controller |
| Protected Endpoint | Endpoint yang membutuhkan autentikasi |
| Bearer Token | Token yang dikirim melalui Authorization Header |
| Role | Peran pengguna yang menentukan hak akses |
| Blacklist | Mekanisme untuk menolak token yang telah diinvalidasi |
| Refresh Token | Mekanisme untuk memperoleh JWT baru |

---

## 17. Kesimpulan

API Authentication merupakan bagian penting dalam pengembangan REST API karena berfungsi untuk menjaga keamanan data dan membatasi akses pengguna.

Pada pembelajaran ini, implementasi authentication dilakukan menggunakan JWT pada Laravel. Fitur yang berhasil dipelajari dan diterapkan meliputi:

1. Register dan Login.
2. Password Hashing dan Verification.
3. Pembuatan dan penggunaan JWT.
4. Middleware Authentication.
5. Protected Endpoint.
6. Authorization berdasarkan role ADMIN dan USER.
7. Logout dan Token Invalidation.
8. Refresh Token.

Melalui implementasi tersebut, REST API dapat membedakan pengguna yang sudah terautentikasi, pengguna yang belum login, serta pengguna yang tidak memiliki hak akses terhadap endpoint tertentu.

---

## 18. Hasil Pembelajaran dan Deliverable

**Deliverable:** REST API yang dilengkapi fitur registrasi, login, dan autentikasi menggunakan JWT.

**Hasil praktik:**
- [x] Membuat fitur Register.
- [x] Membuat fitur Login.
- [x] Menerapkan password hashing.
- [x] Mengimplementasikan JWT.
- [x] Membuat Protected Endpoint.
- [x] Menerapkan Middleware Authentication.
- [x] Menerapkan Authorization berdasarkan role ADMIN dan USER.
- [x] Mengimplementasikan Logout dan invalidasi token.
- [x] Mengimplementasikan Refresh Token.
- [x] Menguji endpoint menggunakan Postman.

**Kriteria Penyelesaian:**

| Kriteria | Status |
|---|---|
| Memahami Authentication dan Authorization | Selesai |
| Memahami Session-based dan Token-based Authentication | Selesai |
| Memahami konsep JWT | Selesai |
| Menerapkan Password Hashing | Selesai |
| Membuat Register dan Login | Selesai |
| Menerapkan JWT Authentication | Selesai |
| Melindungi endpoint menggunakan Middleware | Selesai |
| Menguji akses berdasarkan status autentikasi | Selesai |

**Pembelajaran 3.4 API Authentication telah diselesaikan.**