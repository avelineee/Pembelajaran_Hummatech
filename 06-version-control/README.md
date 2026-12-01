# 3.6 Version Control — Git & GitHub

## 1. Pendahuluan

Version Control merupakan sistem yang digunakan untuk mencatat, melacak, dan mengelola perubahan kode program. Dengan Version Control, developer dapat melihat riwayat perubahan, mengembalikan kode ke versi sebelumnya, serta bekerja sama dalam pengembangan aplikasi.

Pada pembelajaran ini, digunakan **Git** sebagai Version Control System dan **GitHub** sebagai platform untuk menyimpan repository secara online.

## 2. Tujuan Pembelajaran

1. Memahami konsep Version Control dan Git.
2. Memahami penggunaan repository lokal dan remote.
3. Menguasai perintah dasar Git.
4. Memahami branching dan merging.
5. Mampu menghubungkan repository lokal dengan GitHub.
6. Memahami penggunaan Conventional Commits.

## 3. Materi Pembelajaran

### 3.1 Pengenalan Git dan GitHub

- **Version Control:** Sistem untuk melacak dan mengelola perubahan kode.
- **Git:** Version Control System yang digunakan untuk mengelola riwayat perubahan project.
- **GitHub:** Platform online untuk menyimpan repository Git dan mendukung kolaborasi.

Perbedaan Git dan GitHub:

- Git berjalan pada komputer lokal dan mengelola versi kode.
- GitHub menyimpan repository secara online sehingga dapat diakses dan dibagikan.

### 3.2 Instalasi dan Konfigurasi Git

Memastikan Git sudah terinstal:

```bash
git --version
```

Mengatur identitas pengguna:

```bash
git config --global user.name "Nama Pengguna"
git config --global user.email "email@example.com"
```

Melihat konfigurasi:

```bash
git config --global --list
```

Konfigurasi nama dan email digunakan sebagai identitas author pada setiap commit.

### 3.3 Repository dan Inisialisasi Git

Repository merupakan tempat Git menyimpan file project beserta riwayat perubahannya.

Jenis repository:

- **Local Repository:** Repository yang tersimpan di komputer lokal.
- **Remote Repository:** Repository yang tersimpan di server online seperti GitHub.

Membuat repository baru:

```bash
git init
```

Perintah tersebut menginisialisasi folder project agar dapat dikelola menggunakan Git.

### 3.4 Git Workflow

Git memiliki tiga area utama:

1. **Working Directory:** Tempat file project dibuat atau diubah.
2. **Staging Area:** Tempat perubahan yang dipilih sebelum dibuat commit.
3. **Local Repository:** Tempat menyimpan riwayat perubahan dalam bentuk commit.

Alur kerja Git:

```text
Working Directory
       |
    git add
       |
Staging Area
       |
   git commit
       |
Local Repository
```

### 3.5 Perintah Dasar Git

| Perintah | Fungsi |
|---|---|
| `git status` | Melihat status perubahan file |
| `git add .` | Memasukkan seluruh perubahan ke staging area |
| `git add nama-file` | Memasukkan file tertentu ke staging area |
| `git commit -m "pesan"` | Menyimpan perubahan sebagai commit |
| `git log` | Melihat riwayat commit |
| `git init` | Menginisialisasi repository Git |

Contoh penggunaan:

```bash
git status
git add .
git commit -m "feat: add product endpoint"
git log
```

### 3.6 Branching dan Merging

**Branching** adalah proses membuat cabang pengembangan agar pekerjaan dapat dilakukan secara terpisah tanpa langsung mengubah branch utama.

**Merging** adalah proses menggabungkan perubahan dari satu branch ke branch lainnya.

Perintah branching:

```bash
git branch
git branch nama-branch
git switch nama-branch
git switch -c nama-branch
```

Perbedaan `git switch` dan `git switch -c`:

**1. `git switch nama-branch`**

Digunakan untuk berpindah ke branch yang sudah tersedia.

```bash
git switch feature/product
```

Perintah tersebut memindahkan posisi kerja ke branch `feature/product`. Branch harus sudah dibuat sebelumnya.

**2. `git switch -c nama-branch`**

Digunakan untuk membuat branch baru sekaligus berpindah ke branch tersebut.

```bash
git switch -c feature/category
```

Perintah tersebut membuat branch `feature/category`, kemudian langsung berpindah ke branch tersebut.

Perbedaannya:

| Perintah | Fungsi |
|---|---|
| `git switch nama-branch` | Berpindah ke branch yang sudah ada |
| `git switch -c nama-branch` | Membuat branch baru sekaligus berpindah |

Keterangan: Opsi `-c` merupakan singkatan dari `--create`.

Perintah merging:

```bash
git switch main
git merge nama-branch
```

Menghapus branch lokal yang sudah tidak digunakan:

```bash
git branch -d nama-branch
```

Branch membantu pengembangan fitur secara terorganisasi dan mengurangi risiko mengganggu kode utama.

### 3.7 Remote Repository dan GitHub

Remote Repository merupakan repository yang tersimpan secara online.

Menghubungkan repository lokal dengan GitHub:

```bash
git remote add origin URL_REPOSITORY
```

Melihat alamat remote:

```bash
git remote -v
```

Operasi remote repository:

| Perintah | Fungsi |
|---|---|
| `git clone URL` | Menyalin repository remote ke komputer lokal |
| `git push` | Mengirim commit lokal ke remote repository |
| `git pull` | Mengambil dan menggabungkan perubahan dari remote |
| `git remote -v` | Melihat alamat remote repository |

Contoh penggunaan:

```bash
git push -u origin main
git pull origin main
git clone URL_REPOSITORY
```

### 3.8 Conventional Commits

Conventional Commits merupakan standar penulisan pesan commit agar perubahan kode lebih konsisten dan mudah dipahami.

Format:

```text
type: description
```

Jenis Conventional Commits:

| Type | Fungsi |
|---|---|
| `feat` | Menambahkan fitur baru |
| `fix` | Memperbaiki bug |
| `docs` | Mengubah dokumentasi |
| `refactor` | Merapikan struktur kode |
| `test` | Menambahkan atau memperbaiki pengujian |
| `chore` | Perubahan pendukung project |

Contoh:

```bash
git commit -m "feat: add category endpoint"
git commit -m "fix: resolve product validation"
git commit -m "docs: update README"
git commit -m "refactor: improve product service"
git commit -m "test: add product feature tests"
```

## 4. Aktivitas Pembelajaran

Aktivitas yang dilakukan selama pembelajaran:

1. Mempelajari konsep Version Control, Git, dan GitHub.
2. Memeriksa instalasi serta konfigurasi Git.
3. Mempelajari inisialisasi repository menggunakan `git init`.
4. Memahami Working Directory, Staging Area, dan Local Repository.
5. Mempelajari dan mempraktikkan perintah dasar Git.
6. Mempelajari pengelolaan branch dan proses merge.
7. Memahami perbedaan penggunaan `git switch` dan `git switch -c`.
8. Menghubungkan repository lokal dengan GitHub.
9. Mempelajari operasi push, pull, dan clone.
10. Mempelajari dan menerapkan Conventional Commits.
11. Membuat dokumentasi hasil pembelajaran Git dan GitHub.

## 5. Kesimpulan

Melalui pembelajaran Version Control, diperoleh pemahaman mengenai penggunaan Git dan GitHub dalam pengembangan aplikasi. Git membantu mengelola perubahan kode melalui repository, staging, commit, branching, dan merging. Sementara itu, GitHub digunakan untuk menyimpan repository secara online serta mendukung kolaborasi.

Dengan memahami materi ini, proses pengembangan aplikasi menjadi lebih terorganisasi, perubahan kode lebih mudah dilacak, dan pengelolaan project dapat dilakukan dengan lebih baik.

## 6. Deliverable

- Repository GitHub berisi hasil pembelajaran dan praktik Git.
- Dokumentasi penggunaan Git dan GitHub.
- Dokumentasi perintah dasar, branching, merging, remote repository, dan Conventional Commits.