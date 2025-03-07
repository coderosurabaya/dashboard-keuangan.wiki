## Pertemuan 6: Menampilkan Grafik Pemasukan vs Pengeluaran dalam Dashboard

### Tujuan Pembelajaran:
Pada akhir sesi ini, peserta mampu:
1. Memahami konsep visualisasi data dalam aplikasi Python.
2. Menggunakan matplotlib untuk menampilkan grafik pemasukan dan pengeluaran.
3. Mengintegrasikan grafik dengan Tkinter dalam bentuk dashboard keuangan.

### **1. Pengenalan Visualisasi Data dengan Matplotlib**
Matplotlib adalah pustaka Python yang digunakan untuk membuat berbagai jenis grafik. Untuk menampilkan grafik pemasukan vs pengeluaran, kita akan menggunakan bar chart.

**Instalasi Matplotlib (jika belum ada):**
```python
pip install matplotlib
```

**Contoh dasar membuat grafik batang:**
```python
import matplotlib.pyplot as plt

# Data contoh
kategori = ["Pemasukan", "Pengeluaran"]
nilai = [500000, 300000]

plt.bar(kategori, nilai, color=['green', 'red'])
plt.xlabel("Kategori")
plt.ylabel("Jumlah")
plt.title("Grafik Pemasukan vs Pengeluaran")
plt.show()
```
Kode di atas akan menampilkan grafik batang sederhana dengan dua kategori: pemasukan dan pengeluaran.

### **2. Membuat Program Lengkap dengan Tkinter dan Matplotlib**
Berikut adalah program lengkap untuk menampilkan grafik pemasukan vs pengeluaran dari database SQLite dalam dashboard Tkinter.

```python
import tkinter as tk
from tkinter import ttk
import sqlite3
import matplotlib.pyplot as plt
from matplotlib.backends.backend_tkagg import FigureCanvasTkAgg

# Fungsi untuk mengambil data dari database
def ambil_data():
    conn = sqlite3.connect("keuangan.db")
    cursor = conn.cursor()
    cursor.execute("SELECT tipe, SUM(jumlah) FROM transaksi GROUP BY tipe")
    data = cursor.fetchall()
    conn.close()
    return data

# Fungsi untuk memperbarui grafik
def update_grafik():
    data = ambil_data()
    
    tipe_transaksi = []
    jumlah_transaksi = []
    
    for item in data:
        tipe_transaksi.append(item[0])
        jumlah_transaksi.append(item[1])
    
    ax.clear()
    ax.bar(tipe_transaksi, jumlah_transaksi, color=['green', 'red'])
    ax.set_xlabel("Kategori")
    ax.set_ylabel("Jumlah")
    ax.set_title("Grafik Pemasukan vs Pengeluaran")
    canvas.draw()

# Membuat jendela utama
root = tk.Tk()
root.title("Dashboard Keuangan")
root.geometry("600x500")

# Membuat frame untuk grafik
frame_grafik = tk.Frame(root)
frame_grafik.pack(pady=20)

# Membuat figure dan canvas untuk menampilkan grafik
fig, ax = plt.subplots(figsize=(5, 3))
canvas = FigureCanvasTkAgg(fig, master=frame_grafik)
canvas.get_tk_widget().pack()

# Tombol untuk memperbarui grafik
button_update = tk.Button(root, text="Perbarui Grafik", command=update_grafik)
button_update.pack()

# Memuat grafik pertama kali
update_grafik()

# Menjalankan aplikasi
root.mainloop()
```

3. Penjelasan Program
* ```ambil_data()``` mengambil data pemasukan dan pengeluaran dari database SQLite.
* ```update_grafik()``` membuat dan memperbarui grafik berdasarkan data terbaru dari database.
* ```FigureCanvasTkAgg``` digunakan untuk menampilkan grafik dalam Tkinter.
* **Tombol 'Perbarui Grafik'** memungkinkan pengguna memperbarui grafik setelah transaksi baru ditambahkan.

### **4. Latihan**
1. Tambahkan filter untuk menampilkan grafik berdasarkan rentang tanggal tertentu.
2. Gunakan pie chart sebagai alternatif tampilan grafik.
3. Tambahkan label angka pada batang grafik agar lebih informatif.
4. Ubah warna grafik secara dinamis berdasarkan nilai pemasukan/pengeluaran.

### **5. Kesimpulan**
Hari ini kita telah belajar: 

✅ Menggunakan matplotlib untuk menampilkan data dalam bentuk grafik 

✅ Menghubungkan grafik dengan database SQLite 

✅ Membuat dashboard sederhana dalam Tkinter untuk visualisasi keuangan

Pada pertemuan berikutnya, kita akan belajar tentang membuat laporan keuangan dalam format PDF atau CSV!

🚀 Tugas: Implementasikan salah satu latihan di atas dan uji coba programnya!