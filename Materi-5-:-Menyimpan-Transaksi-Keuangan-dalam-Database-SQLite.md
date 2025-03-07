## Pertemuan 5: Menyimpan Transaksi Keuangan dalam Database SQLite

### **Tujuan Pembelajaran:**
Pada akhir sesi ini, peserta mampu:
1. Memahami konsep dasar database dan SQLite dalam Python.
2. Menggunakan SQLite untuk menyimpan dan membaca transaksi keuangan.
3. Mengintegrasikan SQLite dengan Tkinter untuk menyimpan data secara permanen.

### **1. Pengenalan SQLite**
SQLite adalah database ringan yang dapat digunakan dalam aplikasi tanpa memerlukan server database tambahan. Dalam Python, SQLite dapat diakses menggunakan modul ```sqlite3.```

**Contoh dasar penggunaan SQLite:**
```python
import sqlite3

# Membuat atau menghubungkan ke database
conn = sqlite3.connect("keuangan.db")
cursor = conn.cursor()

# Membuat tabel transaksi
cursor.execute('''CREATE TABLE IF NOT EXISTS transaksi (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    tanggal TEXT,
                    tipe TEXT,
                    jumlah REAL)''')

conn.commit()
conn.close()
```
Kode di atas akan membuat database ```keuangan.db``` dengan tabel ```transaksi``` jika belum ada.

### **2. Membuat Program Lengkap dengan SQLite**
Program berikut akan menyimpan transaksi keuangan ke dalam database SQLite dan menampilkannya dalam tabel.
```python
import tkinter as tk
from tkinter import ttk, messagebox
import sqlite3

# Fungsi untuk menyimpan transaksi ke database
def simpan_transaksi():
    tanggal = entry_tanggal.get()
    tipe = var_tipe.get()
    jumlah = entry_jumlah.get()
    
    if not tanggal or not jumlah:
        messagebox.showwarning("Peringatan", "Harap isi semua kolom!")
        return
    
    conn = sqlite3.connect("keuangan.db")
    cursor = conn.cursor()
    cursor.execute("INSERT INTO transaksi (tanggal, tipe, jumlah) VALUES (?, ?, ?)", (tanggal, tipe, jumlah))
    conn.commit()
    conn.close()
    
    entry_tanggal.delete(0, tk.END)
    entry_jumlah.delete(0, tk.END)
    muat_data()

# Fungsi untuk mengambil data dari database
def muat_data():
    conn = sqlite3.connect("keuangan.db")
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM transaksi")
    rows = cursor.fetchall()
    conn.close()
    
    tree.delete(*tree.get_children())
    for row in rows:
        tree.insert("", tk.END, values=row)

# Membuat jendela utama
root = tk.Tk()
root.title("Pencatat Keuangan dengan Database")
root.geometry("500x400")

# Label dan Entry untuk tanggal
label_tanggal = tk.Label(root, text="Tanggal (DD-MM-YYYY)")
label_tanggal.pack()
entry_tanggal = tk.Entry(root)
entry_tanggal.pack()

# Radio Button untuk tipe transaksi
var_tipe = tk.StringVar(value="Pemasukan")
tk.Radiobutton(root, text="Pemasukan", variable=var_tipe, value="Pemasukan").pack()
tk.Radiobutton(root, text="Pengeluaran", variable=var_tipe, value="Pengeluaran").pack()

# Label dan Entry untuk jumlah
label_jumlah = tk.Label(root, text="Jumlah")
label_jumlah.pack()
entry_jumlah = tk.Entry(root)
entry_jumlah.pack()

# Tombol untuk menyimpan transaksi
button_simpan = tk.Button(root, text="Simpan Transaksi", command=simpan_transaksi)
button_simpan.pack()

# Membuat tabel transaksi
columns = ("ID", "Tanggal", "Tipe", "Jumlah")
tree = ttk.Treeview(root, columns=columns, show='headings')
for col in columns:
    tree.heading(col, text=col)

tree.pack()

# Memuat data dari database
muat_data()

# Menjalankan aplikasi
root.mainloop()
```

### **3. Penjelasan Program**
* ```sqlite3.connect("keuangan.db")``` membuat atau menghubungkan ke database.
* ```cursor.execute()``` digunakan untuk menjalankan perintah SQL.
* ```muat_data()``` mengambil data dari database dan menampilkannya di tabel.
* **Saat menyimpan transaksi, data dimasukkan ke database dan diperbarui dalam tabel.**

### **4. Latihan**
* Tambahkan fitur untuk menghapus transaksi dari database.
* Tambahkan fitur untuk mengedit transaksi yang sudah tersimpan.
* Ubah tampilan tabel agar lebih menarik dengan warna dan ukuran font yang lebih nyaman.
* Tambahkan fitur pencarian transaksi berdasarkan tanggal atau tipe.

### **5. Kesimpulan**
Hari ini kita telah belajar: 

✅ Menggunakan SQLite untuk menyimpan transaksi keuangan 

✅ Mengintegrasikan SQLite dengan Tkinter 

✅ Mengambil dan menampilkan data transaksi dari database

Pada pertemuan berikutnya, kita akan belajar tentang membuat laporan keuangan berdasarkan data yang telah tersimpan!

🚀 Tugas: Implementasikan salah satu latihan di atas dan uji coba programnya!

