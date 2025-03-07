## Pertemuan 4: Menampilkan Daftar Transaksi dalam Tabel dengan Fitur Tambah/Hapus/Edit

### Tujuan Pembelajaran
Pada akhir sesi ini, peserta mampu:
1. Menggunakan Tkinter Treeview untuk menampilkan daftar transaksi dalam bentuk tabel.
2. Menambahkan fitur tambah, hapus, dan edit transaksi dalam tabel.
3. Memahami konsep event handling dalam Tkinter untuk mengelola interaksi pengguna.

### **1. Pengenalan Treeview**
Treeview adalah widget di Tkinter yang digunakan untuk menampilkan data dalam bentuk tabel. Kita akan menggunakannya untuk menampilkan daftar transaksi keuangan.

**Contoh program dasar Treeview:**
```python
import tkinter as tk
from tkinter import ttk

root = tk.Tk()
root.title("Contoh Treeview")

# Membuat tabel
columns = ("Tanggal", "Tipe", "Jumlah")
tree = ttk.Treeview(root, columns=columns, show='headings')

# Menentukan heading
for col in columns:
    tree.heading(col, text=col)

# Menampilkan tabel
tree.pack()
root.mainloop()
```
Kode ini menampilkan tabel kosong dengan kolom "Tanggal", "Tipe", dan "Jumlah".

### **2. Membuat Program Lengkap dengan Fitur CRUD**
Berikut adalah program lengkap untuk menampilkan daftar transaksi dalam tabel dengan fitur tambah, hapus, dan edit.
```python
import tkinter as tk
from tkinter import ttk, messagebox

# Fungsi untuk menambahkan transaksi
def tambah_transaksi():
    tanggal = entry_tanggal.get()
    tipe = var_tipe.get()
    jumlah = entry_jumlah.get()
    
    if not tanggal or not jumlah:
        messagebox.showwarning("Peringatan", "Harap isi semua kolom!")
        return
    
    tree.insert("", tk.END, values=(tanggal, tipe, jumlah))
    entry_tanggal.delete(0, tk.END)
    entry_jumlah.delete(0, tk.END)

# Fungsi untuk menghapus transaksi
def hapus_transaksi():
    selected_item = tree.selection()
    if selected_item:
        tree.delete(selected_item)
    else:
        messagebox.showwarning("Peringatan", "Pilih transaksi yang akan dihapus!")

# Fungsi untuk mengedit transaksi
def edit_transaksi():
    selected_item = tree.selection()
    if selected_item:
        values = tree.item(selected_item, "values")
        entry_tanggal.delete(0, tk.END)
        entry_tanggal.insert(0, values[0])
        var_tipe.set(values[1])
        entry_jumlah.delete(0, tk.END)
        entry_jumlah.insert(0, values[2])
        tree.delete(selected_item)
    else:
        messagebox.showwarning("Peringatan", "Pilih transaksi yang akan diedit!")

# Membuat jendela utama
root = tk.Tk()
root.title("Manajemen Transaksi Keuangan")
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

# Tombol untuk menambahkan transaksi
button_tambah = tk.Button(root, text="Tambah Transaksi", command=tambah_transaksi)
button_tambah.pack()

# Membuat tabel transaksi
columns = ("Tanggal", "Tipe", "Jumlah")
tree = ttk.Treeview(root, columns=columns, show='headings')
for col in columns:
    tree.heading(col, text=col)

# Menampilkan tabel
tree.pack()

# Tombol untuk menghapus dan mengedit transaksi
button_hapus = tk.Button(root, text="Hapus Transaksi", command=hapus_transaksi)
button_hapus.pack()
button_edit = tk.Button(root, text="Edit Transaksi", command=edit_transaksi)
button_edit.pack()

# Menjalankan aplikasi
root.mainloop()
```

### **3. Penjelasan Program**
* tree.insert() digunakan untuk menambahkan transaksi ke tabel.
* tree.selection() mengambil item yang dipilih untuk diedit atau dihapus.
* tree.delete() digunakan untuk menghapus transaksi yang dipilih.
* Saat mengedit transaksi, data lama dihapus dan diisi ulang di form input.

### **4. Latihan**
1. Tambahkan fitur pencarian transaksi berdasarkan tanggal.
2. Tambahkan fitur untuk menyimpan data transaksi ke dalam file CSV.
3. Ubah tampilan tabel agar lebih menarik dengan warna dan ukuran font yang lebih nyaman.
4. Tambahkan fitur filter untuk menampilkan hanya pemasukan atau pengeluaran.