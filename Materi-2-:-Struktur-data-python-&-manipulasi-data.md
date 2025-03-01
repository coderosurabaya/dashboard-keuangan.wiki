## Pertemuan 2: Struktur Data Python (List & Dictionary) untuk Menyimpan Transaksi

### Tujuan Pembelajaran:
Pada akhir sesi ini, peserta mampu:
1. Memahami dan menggunakan struktur data List dan Dictionary dalam Python.
2. Menyimpan dan mengelola daftar transaksi keuangan menggunakan struktur data.
3. Membuat program sederhana untuk mencatat dan menampilkan transaksi keuangan.

### 1. Struktur Data dalam Python
Python menyediakan berbagai struktur data untuk menyimpan dan mengelola data, dua di antaranya adalah **List** dan **Dictionary**.

#### 1.1 List
List adalah struktur data yang dapat menyimpan banyak nilai dalam satu variabel.

**Contoh List:**
```python
transaksi = [10000, -5000, 20000, -7000]
print(transaksi)
```

**Operasi pada List:**
```python
transaksi.append(15000)  # Menambahkan transaksi baru
print(transaksi)

print(transaksi[0])  # Mengakses transaksi pertama

transaksi.remove(-5000)  # Menghapus transaksi tertentu
print(transaksi)
```

#### 1.2 Dictionary
Dictionary menyimpan data dalam pasangan key-value, sehingga lebih terstruktur dibandingkan List.

**Contoh Dictionary:**
```python
transaksi = {"tanggal": "21-02-2025", "tipe": "pemasukan", "jumlah": 50000}
print(transaksi["jumlah"])  # Mengakses jumlah transaksi
```

**Operasi pada Dictionary:**
```python
transaksi["kategori"] = "Gaji"  # Menambahkan data baru
print(transaksi)

transaksi.pop("tipe")  # Menghapus item berdasarkan key
print(transaksi)
```

### 2. Menyimpan Daftar Transaksi Keuangan
Kita dapat menggunakan List berisi Dictionary untuk menyimpan beberapa transaksi.

```python
# List untuk menyimpan transaksi
transaksi_keuangan = []

# Menambahkan transaksi
transaksi_keuangan.append({"tanggal": "21-02-2025", "tipe": "pemasukan", "jumlah": 50000})
transaksi_keuangan.append({"tanggal": "22-02-2025", "tipe": "pengeluaran", "jumlah": 20000})

# Menampilkan daftar transaksi
for transaksi in transaksi_keuangan:
    print(f"Tanggal: {transaksi['tanggal']}, Tipe: {transaksi['tipe']}, Jumlah: {transaksi['jumlah']}")
```

### 3. Program Sederhana: Pencatat Keuangan
Program ini akan memungkinkan pengguna untuk mencatat transaksi keuangan dan menampilkannya.
```python
# Program untuk mencatat transaksi keuangan
transaksi_keuangan = []

while True:
    print("\n1. Tambah Transaksi")
    print("2. Lihat Transaksi")
    print("3. Keluar")
    pilihan = input("Pilih menu (1/2/3): ")
    
    if pilihan == "1":
        tanggal = input("Masukkan tanggal (DD-MM-YYYY): ")
        tipe = input("Masukkan tipe (pemasukan/pengeluaran): ")
        jumlah = float(input("Masukkan jumlah: "))
        transaksi_keuangan.append({"tanggal": tanggal, "tipe": tipe, "jumlah": jumlah})
        print("Transaksi berhasil ditambahkan!")
    elif pilihan == "2":
        print("\nDaftar Transaksi:")
        for transaksi in transaksi_keuangan:
            print(f"Tanggal: {transaksi['tanggal']}, Tipe: {transaksi['tipe']}, Jumlah: {transaksi['jumlah']}")
    elif pilihan == "3":
        break
    else:
        print("Pilihan tidak valid, coba lagi!")

print("Terima kasih telah menggunakan pencatat keuangan!")
```

### 4. Latihan
1. Tambahkan fitur untuk menghapus transaksi berdasarkan tanggal.
2. Modifikasi program agar pengguna dapat melihat total saldo berdasarkan semua transaksi yang telah dicatat.
3. Tambahkan validasi untuk memastikan jumlah transaksi tidak negatif saat menambahkan pemasukan atau pengeluaran.
4. Buat fitur untuk menampilkan transaksi hanya berdasarkan tipe (pemasukan/pengeluaran).
5. Simpan transaksi ke dalam file agar data tetap ada setelah program ditutup.

### 
5. Kesimpulan
Hari ini kita telah belajar: 

✅ List dan Dictionary dalam Python 

✅ Menyimpan dan mengelola transaksi dalam struktur data 

✅ Membuat program pencatat transaksi keuangan sederhana

Pada pertemuan berikutnya, kita akan belajar tentang GUI dengan Tkinter untuk menampilkan transaksi dalam tampilan grafis!

**🚀Tugas**: Modifikasi program pencatat keuangan dengan menambahkan fitur penghapusan transaksi.








