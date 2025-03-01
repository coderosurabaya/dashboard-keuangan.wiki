## Pertemuan 1 : Pengenalan Python & Dasar-Dasar Pemrograman yang dibutuhkan untuk membuat Dashboard Keuangan

### Tujuan Pembelajaran

Pada akhir sesi ini, peserta mampu:
1. Memahami dasar-dasar Python seperti variabel, tipe data, operator, dan kontrol alur.
2. Menggunakan fungsi untuk menyusun kode yang lebih modular.
3. Membuat program sederhana terkait perhitungan keuangan.

### 1. Pengenalan Python

Python adalah bahasa pemrograman yang populer dan mudah dipelajari. Beberapa kelebihan Python:
- Sintaks yang sederhana dan mudah dibaca.
- Memiliki banyak pustaka untuk berbagai keperluan.
- Cocok untuk pemula dan digunakan dalam berbagai bidang seperti data science, web development, dan aplikasi desktop.

#### 1.1 Menjalankan Python
- Bisa dijalankan melalui **IDLE Python**, **Jupyter Notebook**, atau **VS Code**.
- Coba jalankan kode berikut untuk memastikan Python terinstal:
```python
print("Hello, World!")
```

### 2. Variabel & Tipe Data
Variabel digunakan untuk menyimpan nilai/data.

#### 2.1 Mendeklarasikan Variable
```python
saldo = 100000   # Integer
nama = "Ali"     # String
bunga = 0.05     # Float
aktif = True     # Boolean
```

#### 2.2 Tipe Data dalam Python
| Tipe Data  | Contoh |
|------------|--------|
| Boolean    | True, False   | 
| Dictionary | "nama": "Ali", "saldo": 100000}   | 
| Float      | 3.14, 0.99, -0.5   |
| Integer    | 10, -5, 100   |
| List       | [10, 20, 30]   |
| String     | "Python", 'Dashboard'   |

### 3. Operator Dasar
Python memiliki berbagai operator untuk melakukan operasi matematika dan logika.

#### 3.1 Operator Aritmetika
```python
saldo = 100000
pemasukan = 50000
pengeluaran = 30000

saldo_akhir = saldo + pemasukan - pengeluaran
print("Saldo Akhir:", saldo_akhir)
```

#### 3.2 Operator Perbandingan & Logika
```python
print(100 > 50)   # True
print(200 <= 100) # False
print(True and False)  # False
print(False or True)   # True
```

### 4. Struktur Kontrol (Percabangan & Perulangan)
#### Percabangan (if-else)
Digunakan untuk menjalankan kode berdasarkan kondisi tertentu.
```python
saldo = 100000
if saldo > 50000:
    print("Saldo mencukupi")
else:
    print("Saldo kurang")
```

#### 4.2 Perulangan (for, while)
Digunakan untuk mengulang eksekusi kode.

**For loop:**
```python
for i in range(5):
    print("Transaksi ke-", i+1)
```

**While loop:**
```python
saldo = 100000
while saldo > 0:
    print("Saldo saat ini:", saldo)
    saldo -= 20000  # Mengurangi saldo setiap iterasi
```

### 5. Fungsi dalam Python
Fungsi membantu mengorganisir kode agar lebih rapi dan modular.
```python
def hitung_saldo_awal(pemasukan, pengeluaran):
    return pemasukan - pengeluaran

saldo = hitung_saldo_awal(50000, 30000)
print("Saldo awal:", saldo)
```

### 6. Praktik : Program Kalkulator Keuangan Sederhana
Buat program sederhana yang menghitung saldo akhir berdasarkan pemasukan dan pengeluaran pengguna.
- Kalkulator Keuangan dengan fitur penjumlahan/pengurangan saldo
```python
def tambah_saldo(saldo, jumlah):
    return saldo + jumlah

def kurangi_saldo(saldo, jumlah):
    if saldo >= jumlah:
        return saldo - jumlah
    else:
        print("Saldo tidak mencukupi!")
        return saldo

saldo = 100000  # Saldo awal

while True:
    print("\nSaldo saat ini:", saldo)
    print("1. Tambah Saldo")
    print("2. Kurangi Saldo")
    print("3. Keluar")
    pilihan = input("Pilih menu (1/2/3): ")
    
    if pilihan == "1":
        jumlah = float(input("Masukkan jumlah pemasukan: "))
        saldo = tambah_saldo(saldo, jumlah)
    elif pilihan == "2":
        jumlah = float(input("Masukkan jumlah pengeluaran: "))
        saldo = kurangi_saldo(saldo, jumlah)
    elif pilihan == "3":
        break
    else:
        print("Pilihan tidak valid, coba lagi!")

print("Terima kasih telah menggunakan kalkulator keuangan!")
```

### Latihan :
1. Tambahkan kondisi untuk memberikan peringatan jika saldo negatif.
2. Modifikasi program agar bisa dijalankan dalam loop sehingga bisa mencatat lebih dari satu transaksi.

### 7. Kesimpulan
Hari ini kita telah belajar: 
- [x] Dasar-dasar Python: variabel, tipe data, operator 
- [x] Struktur kontrol: if-else, for, while 
- [x] Cara membuat fungsi 
- [x] Program sederhana untuk menghitung saldo keuangan

Pada pertemuan berikutnya, kita akan belajar tentang struktur data Python dan cara menyimpan data transaksi!
**🚀Tugas** : Modifikasi program kalkulator keuangan dengan menambahkan validasi input.
























