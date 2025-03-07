## **Pertemuan 7: Improvement & Modifikasi Dashboard**

### **Tujuan Pembelajaran:**
Pada akhir sesi ini, peserta mampu:
1. Mengevaluasi dan meningkatkan fitur dashboard keuangan.
2. Menambahkan fitur tambahan berdasarkan kebutuhan pengguna.
3. Mengoptimalkan tampilan dan fungsionalitas dashboard agar lebih interaktif.

### **1. Evaluasi Dashboard yang Sudah Dibuat**
Sebelum melakukan modifikasi, kita perlu mengevaluasi dashboard berdasarkan aspek berikut:
* **Fungsionalitas:** Apakah semua fitur berjalan dengan baik?
* **Tampilan UI:** Apakah antarmuka cukup intuitif dan mudah digunakan?
* **Efisiensi Kode:** Apakah ada cara untuk mengoptimalkan kode agar lebih efisien?

**Contoh Evaluasi**
|Aspek|Masalah yang ditemukan|Solusi yang dapat diterapkan|
|-----|----------------------|----------------------------|
|Grafik|Tidak interaktif|Gunakan ```matplotlib``` dengan ```TkAgg```|
|Form Input|Kurang responsif|Gunakan ```grid()``` untuk tata letak yang lebih fleksibel|
|Penyimpanan Data|Belum otomatis|Tambahkan fitur penyimpanan otomatis setelah input|

### **2. Modifikasi & Peningkatan Fitur**
Berdasarkan evaluasi, berikut beberapa modifikasi yang dapat dilakukan:

### **a. Menambahkan Fitur Filter Data**
Filter data berdasarkan rentang tanggal tertentu untuk memudahkan analisis transaksi.

```python
from tkinter import ttk
from tkcalendar import DateEntry

label_dari = tk.Label(root, text="Dari Tanggal:")
label_dari.pack()
entry_dari = DateEntry(root)
entry_dari.pack()

label_sampai = tk.Label(root, text="Sampai Tanggal:")
label_sampai.pack()
entry_sampai = DateEntry(root)
entry_sampai.pack()
```

### **b. Menambahkan Grafik Interaktif**
Menggunakan ```matplotlib``` dengan ```FigureCanvasTkAgg``` untuk memungkinkan pengguna memperbarui grafik secara real-time.
```python
from matplotlib.backends.backend_tkagg import FigureCanvasTkAgg
import matplotlib.pyplot as plt

def update_grafik():
    ax.clear()
    ax.bar(['Pemasukan', 'Pengeluaran'], [total_pemasukan, total_pengeluaran], color=['green', 'red'])
    canvas.draw()

fig, ax = plt.subplots()
canvas = FigureCanvasTkAgg(fig, master=root)
canvas.get_tk_widget().pack()
update_grafik()
```

### **c. Optimasi Tampilan UI dengan Frame & Styling**
Membagi tampilan ke dalam beberapa frame agar lebih terstruktur dan mudah digunakan.
```python 
frame_atas = tk.Frame(root)
frame_atas.pack(pady=10)
frame_tengah = tk.Frame(root)
frame_tengah.pack(pady=10)
frame_bawah = tk.Frame(root)
frame_bawah.pack(pady=10)
```

### **3. Latihan**
* Tambahkan fitur pencarian transaksi berdasarkan kategori atau jumlah tertentu.
* Modifikasi grafik agar dapat menampilkan tren pengeluaran bulanan.
* Tambahkan notifikasi atau pop-up ketika saldo mencapai batas tertentu.

### **4. Kesimpulan**
Hari ini kita telah belajar: 

✅ Mengevaluasi dashboard yang telah dibuat 

✅ Menambahkan fitur filter data dan grafik interaktif 

✅ Mengoptimalkan tampilan UI agar lebih menarik

Pada pertemuan berikutnya, kita akan fokus pada sesi latihan problem solving dengan studi kasus nyata!

🚀 Tugas: Implementasikan salah satu modifikasi di atas dan uji coba dalam proyek Anda!