# Sistem Manajemen Toko HotWheels

### Nama : Zulfikar Aryawinata
### NIM : 2409106020
### Kelas : Informatika A 2024

---

# Deskripsi Program
Program ini merupakan aplikasi berbasis Java untuk mengelola data mobil HotWheels pada sebuah toko.  
Program dibuat menggunakan konsep Pemrograman Berorientasi Objek (PBO) seperti encapsulation, inheritance, polymorphism, percabangan, dan perulangan.

Sistem memiliki fitur CRUD (Create, Read, Update, Delete) menggunakan ArrayList sebagai media penyimpanan data.

---

# Konsep PBO yang Digunakan

## 1. Encapsulation
Encapsulation diterapkan pada class `HotWheels` dengan penggunaan atribut `private` dan method getter setter.

## 2. Inheritance
Inheritance diterapkan dengan membuat class turunan dari class `HotWheels`.

Class turunan:
- `HotWheelsReguler`
- `HotWheelsPremium`

Kedua class tersebut mewarisi atribut dan method dari parent class `HotWheels`.

## 3. Polymorphism
Program menerapkan polymorphism dalam dua bentuk.

### a. Method Overloading
Method `setHarga()` memiliki parameter berbeda namun nama method yang sama.

### b. Method Overriding
Class child melakukan override terhadap method dari parent class agar dapat menampilkan informasi sesuai tipe mobil.

## 4. Percabangan
Program menggunakan percabangan `if else` dan `switch case` untuk menentukan alur program berdasarkan input pengguna.

---

# INTERFACE

## Menu Utama
![Tampilan Menu Utama](assets/menuUtama.png)

Menu utama merupakan tampilan awal program yang berisi daftar pilihan fitur
yang tersedia dalam sistem manajemen Toko HotWheels.
## Tambah Data HotWheels
![Tambah HotWheels](assets/tambahMobil.png)

Menu ini digunakan untuk menambahkan data mobil HotWheels ke dalam sistem.
Pengguna akan diminta memasukkan informasi seperti tipe mobil (Reguler atau Premium),
nama mobil, seri, harga, dan stok. Data yang berhasil dimasukkan akan disimpan ke dalam daftar mobil.
## Tampilkan Data
![Tampilkan Daftar HotWheels](assets/tampilkanData.png)

Menu ini berfungsi untuk menampilkan seluruh data mobil HotWheels yang telah tersimpan.
Informasi yang ditampilkan meliputi nama mobil, seri, harga, stok, serta tipe mobil.
## Update Data HotWheels
![Ubah Data HotWheels](assets/ubahData.png)

Menu ini digunakan untuk memperbarui data mobil yang sudah ada. Pengguna diminta memasukkan
nama mobil dan seri sebagai kunci pencarian. Jika data ditemukan, pengguna dapat mengubah harga dan stok mobil.
## Hapus Data HotWheels
![Hapus Data HotWheels](assets/hapusData.png)

Menu ini berfungsi untuk menghapus data mobil dari sistem. Pengguna perlu memasukkan nama mobil dan seri.
Jika data ditemukan, maka data tersebut akan dihapus dari daftar.
## Keluar Program
![Keluar Program](assets/keluarProgram.png)

Menu ini digunakan untuk mengakhiri program. Ketika pengguna memilih menu ini, sistem akan berhenti berjalan
dan keluar dari aplikasi.

---

# Struktur Program
- HotWheels.java: Class untuk menyimpan data mobil
- Main.java: Program utama untuk menjalankan menu CRUD
- Toko: Class untuk menyimpan fungsi dari fitur program

---

# Cara Menjalankan Program
1. Compile file Java
2. Jalankan class Main
3. Pilih menu sesuai kebutuhan