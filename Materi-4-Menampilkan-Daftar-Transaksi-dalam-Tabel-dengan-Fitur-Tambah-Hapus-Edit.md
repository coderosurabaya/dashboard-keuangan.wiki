## Pertemuan 4: Menampilkan Daftar Transaksi dalam Tabel dengan Fitur Tambah/Hapus/Edit

### Tujuan Pembelajaran
Pada akhir sesi ini, peserta mampu:
1. Menggunakan Tkinter Treeview untuk menampilkan daftar transaksi dalam bentuk tabel.
2. Menambahkan fitur tambah, hapus, dan edit transaksi dalam tabel.
3. Memahami konsep event handling dalam Tkinter untuk mengelola interaksi pengguna.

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
