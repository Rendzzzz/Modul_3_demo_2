# 🍔 QuickBite Food Delivery System

## 📋 Deskripsi Proyek

QuickBite adalah aplikasi sistem pemesanan dan pengiriman makanan berbasis Java yang memungkinkan pelanggan untuk memesan makanan dari berbagai restoran dengan sistem perhitungan biaya yang komprehensif. Aplikasi ini dilengkapi dengan fitur loyalty points, diskon bertingkat, dan perhitungan otomatis untuk biaya pengiriman berdasarkan jarak.

**Versi:** 2.0  
**Mata Kuliah:** Pemrograman Lanjut  
**Modul:** 3 - Modern Programming Environment and Documentation Style  
**Universitas:** Universitas Muhammadiyah Malang

---

## 🎯 Fitur Utama

### 1. **Manajemen Customer**
- Registrasi customer baru
- Login customer existing
- Sistem poin loyalty
- Penyimpanan data customer (ID, nama, alamat, telepon)

### 2. **Manajemen Menu**
- Katalog menu dari berbagai restoran
- Kategori menu (Main Course, Appetizer, Beverage, Dessert)
- Status ketersediaan item
- Informasi harga dan restoran penyedia

### 3. **Sistem Pemesanan**
- Pemilihan multiple item menu
- Pengaturan quantity pesanan
- Catatan khusus untuk setiap item
- Perhitungan otomatis subtotal

### 4. **Sistem Pembayaran**
- Multiple metode pembayaran (Cash, E-Wallet, Transfer Bank)
- Perhitungan biaya pengiriman berdasarkan jarak
- Biaya platform (5%)
- Pajak (10%)
- Sistem diskon bertingkat

### 5. **Sistem Diskon Bertingkat**
- Pembelian ≥ Rp 50.000 → Diskon 5%
- Pembelian ≥ Rp 75.000 → Diskon 10%
- Pembelian ≥ Rp 100.000 → Diskon 15%

### 6. **Loyalty Points**
- Setiap Rp 10.000 pembelian = 1 poin loyalty
- Poin dapat digunakan untuk diskon di pemesanan berikutnya

### 7. **Estimasi Pengiriman**
- Perhitungan waktu pengiriman otomatis
- Formula: 15 menit persiapan + (jarak × 5 menit)

---

## 🏗️ Struktur Kelas

### 1. **Class Customer**
Merepresentasikan data pelanggan dalam sistem.

**Atribut:**
- `customerId`: ID unik customer
- `nama`: Nama lengkap customer
- `alamat`: Alamat pengiriman
- `noTelepon`: Nomor telepon customer
- `poinLoyalty`: Poin loyalty yang dimiliki

**Method Utama:**
- `tambahPoin(int poin)`: Menambah poin loyalty
- `gunakanPoin(int poin)`: Menggunakan poin untuk diskon

### 2. **Class FoodItem**
Merepresentasikan item makanan dalam menu.

**Atribut:**
- `itemId`: ID unik item
- `nama`: Nama makanan
- `harga`: Harga makanan
- `kategori`: Kategori makanan
- `restoran`: Nama restoran penyedia
- `tersedia`: Status ketersediaan

### 3. **Class OrderItem**
Merepresentasikan item dalam pesanan.

**Atribut:**
- `foodItem`: Referensi ke FoodItem
- `quantity`: Jumlah pesanan
- `catatan`: Catatan khusus

**Method Utama:**
- `getSubtotal()`: Menghitung subtotal item

### 4. **Class Order**
Merepresentasikan pesanan customer.

**Atribut:**
- `orderId`: ID unik pesanan
- `customer`: Referensi ke Customer
- `items`: List OrderItem
- `orderTime`: Waktu pemesanan
- `statusPesanan`: Status pesanan
- `jarak`: Jarak pengiriman (km)
- `metodePembayaran`: Metode pembayaran

**Method Perhitungan:**
- `hitungTotalMakanan()`: Total harga makanan
- `hitungBiayaPengiriman()`: Biaya ongkir berdasarkan jarak
- `hitungBiayaPlatform()`: 5% dari total makanan
- `hitungPajak()`: 10% dari total makanan
- `hitungDiskon()`: Diskon bertingkat
- `hitungTotalAkhir()`: Total pembayaran akhir
- `hitungEstimasiWaktu()`: Estimasi waktu pengiriman

### 5. **Class QuickBiteFoodDelivery** (Main Class)
Class utama yang mengatur alur aplikasi.

**Method Utama:**
- `main()`: Entry point aplikasi
- `initializeData()`: Inisialisasi data menu dan customer
- `prosesLogin()`: Login/registrasi customer
- `prosesOrder()`: Proses pemesanan
- `tampilkanMenu()`: Menampilkan katalog menu
- `pilihMetodePembayaran()`: Memilih metode pembayaran
- `tampilkanStruk()`: Menampilkan struk pemesanan

---

## 🔧 Persyaratan Sistem

- **Java Development Kit (JDK):** Version 8 atau lebih tinggi
- **IDE:** IntelliJ IDEA, Eclipse, atau Visual Studio Code
- **Operating System:** Windows, macOS, atau Linux

---

## 📥 Instalasi dan Cara Menjalankan

### 1. Clone atau Download Repository
```bash
git clone https://github.com/username/quickbite-delivery.git
cd quickbite-delivery
```

### 2. Compile Program
```bash
javac QuickBiteFoodDelivery.java
```

### 3. Jalankan Program
```bash
java QuickBiteFoodDelivery
```

### Atau menggunakan IDE:
1. Buka project di IntelliJ IDEA atau IDE favorit Anda
2. Buka file `QuickBiteFoodDelivery.java`
3. Klik tombol Run atau tekan `Shift + F10`

---

## 📖 Cara Menggunakan Aplikasi

### 1. **Login/Registrasi**
- Masukkan nomor telepon
- Jika sudah terdaftar, sistem akan login otomatis
- Jika belum, lengkapi data registrasi (nama dan alamat)

### 2. **Input Jarak Pengiriman**
- Masukkan jarak dalam kilometer
- Jarak akan mempengaruhi biaya pengiriman dan estimasi waktu

### 3. **Pemilihan Menu**
- Lihat daftar menu yang tersedia
- Pilih nomor menu yang diinginkan
- Masukkan jumlah pesanan
- Tambahkan catatan khusus (opsional)
- Ulangi untuk item lain atau pilih 0 untuk selesai

### 4. **Pilih Metode Pembayaran**
- Pilih antara Cash, E-Wallet, atau Transfer Bank

### 5. **Struk Pemesanan**
- Sistem akan menampilkan struk lengkap
- Cek detail pesanan, total pembayaran, dan estimasi waktu
- Poin loyalty akan otomatis ditambahkan

---

## 💡 Contoh Penggunaan

### Skenario 1: Customer Baru
```
Masukkan nomor telepon: 08123456789
--- Registrasi Customer Baru ---
Nama lengkap: Ahmad Rizki
Alamat lengkap: Jl. Veteran No. 15, Malang
✓ Registrasi berhasil!

Masukkan jarak pengiriman (km): 3
[Pilih menu dan lakukan pemesanan]
```

### Skenario 2: Customer Existing
```
Masukkan nomor telepon: 081234567890
✓ Selamat datang kembali, Budi Santoso!
💎 Poin Loyalty Anda: 25

Masukkan jarak pengiriman (km): 5
[Lanjutkan pemesanan]
```

---

## 🧮 Formula Perhitungan

### 1. Biaya Pengiriman
```
Ongkir = 5.000 + (jarak × 2.000)
```

### 2. Diskon Bertingkat
```
IF total ≥ 100.000 THEN diskon = 15%
ELSE IF total ≥ 75.000 THEN diskon = 10%
ELSE IF total ≥ 50.000 THEN diskon = 5%
ELSE diskon = 0%
```

### 3. Total Akhir
```
Total = (Total Makanan - Diskon) + Pajak (10%) + Platform Fee (5%) + Ongkir
```

### 4. Poin Loyalty
```
Poin = Total Akhir / 10.000 (dibulatkan ke bawah)
```

### 5. Estimasi Waktu
```
Waktu = 15 menit + (jarak × 5 menit)
```

---

## 🎓 Konsep Pemrograman yang Diterapkan

### 1. **Object-Oriented Programming (OOP)**
- Encapsulation: Private attributes dengan getter/setter
- Class & Object: Customer, FoodItem, Order, OrderItem
- Composition: Order memiliki Customer dan List<OrderItem>

### 2. **Collections Framework**
- ArrayList untuk menyimpan menu, customers, orders, dan items

### 3. **Date and Time API**
- LocalDateTime untuk timestamp pesanan
- DateTimeFormatter untuk format tanggal

### 4. **Input/Output**
- Scanner untuk input user
- System.out untuk output ke console

### 5. **Documentation**
- JavaDoc lengkap untuk semua class dan method
- Inline comments untuk kode kompleks

---

## 📚 Dokumentasi JavaDoc

Untuk generate dokumentasi JavaDoc:

```bash
javadoc -d docs -private QuickBiteFoodDelivery.java
```

Dokumentasi akan tersedia di folder `docs/index.html`

---

## 🔄 Status Pesanan

| Status | Deskripsi |
|--------|-----------|
| PENDING | Pesanan baru dibuat, menunggu konfirmasi |
| DIPROSES | Pesanan sedang diproses oleh restoran |
| DIKIRIM | Pesanan dalam perjalanan |
| SELESAI | Pesanan telah diterima customer |
| DIBATALKAN | Pesanan dibatalkan |

---

## 🐛 Troubleshooting

### Error: "No JDK found"
**Solusi:** Install JDK dan set JAVA_HOME environment variable

### Error: "Scanner input issue"
**Solusi:** Pastikan menggunakan `scanner.nextLine()` setelah `nextInt()` atau `nextDouble()`

### Menu tidak muncul dengan benar
**Solusi:** Periksa console encoding, gunakan UTF-8
#   M o d u l _ 3 _ d e m o _ 2  
 