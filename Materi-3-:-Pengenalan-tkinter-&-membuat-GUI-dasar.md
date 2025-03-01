## Pertemuan 3: Membuat Form Input untuk Mencatat Pemasukan & Pengeluaran dengan Tkinter

### Tujuan Pembelajaran:
Pada akhir sesi ini, peserta mampu:
1. Memahami dasar-dasar penggunaan Tkinter untuk membuat antarmuka grafis.
2. Membuat form input sederhana menggunakan Tkinter untuk mencatat pemasukan dan pengeluaran.
3. Menampilkan data transaksi yang telah dicatat dalam program.

### 1. Pengenalan Tkinter
Tkinter adalah pustaka bawaan Python untuk membuat GUI (Graphical User Interface). Dengan Tkinter, kita bisa membuat form input, tombol, label, dan berbagai elemen antarmuka lainnya.

**Contoh sederhana Tkinter:**
```python
import tkinter as tk

# Membuat jendela utama
root = tk.Tk()
root.title("Aplikasi Keuangan")

# Menjalankan aplikasi
root.mainloop()
```
Kode di atas akan menampilkan jendela kosong dengan judul "Aplikasi Keuangan".

### 2. Membuat Form Input dengan Tkinter
Kita akan membuat form input untuk mencatat pemasukan dan pengeluaran dengan beberapa komponen utama:
- **Label** untuk memberi petunjuk kepada pengguna.
- **Entry** untuk memasukkan data.
- **Button** untuk menyimpan transaksi.
- **Listbox** untuk menampilkan transaksi yang telah dicatat.

```python
import tkinter as tk
from tkinter import messagebox

# Fungsi untuk menambahkan transaksi
def tambah_transaksi():
    tanggal = entry_tanggal.get()
    tipe = var_tipe.get()
    jumlah = entry_jumlah.get()
    
    if not tanggal or not jumlah:
        messagebox.showwarning("Peringatan", "Harap isi semua kolom!")
        return
    
    transaksi = f"{tanggal} - {tipe} - Rp {jumlah}"
    listbox_transaksi.insert(tk.END, transaksi)
    
    entry_tanggal.delete(0, tk.END)
    entry_jumlah.delete(0, tk.END)

# Membuat jendela utama
root = tk.Tk()
root.title("Pencatat Keuangan")
root.geometry("400x400")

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

# Listbox untuk menampilkan daftar transaksi
listbox_transaksi = tk.Listbox(root)
listbox_transaksi.pack(fill=tk.BOTH, expand=True)

# Menjalankan aplikasi
root.mainloop()
```

### 3. Penjelasan Program
- **entry_tanggal** dan **entry_jumlah** digunakan untuk menginput data.
- **var_tipe** menggunakan radio button untuk memilih jenis transaksi.
- **button_tambah** menambahkan transaksi ke dalam listbox_transaksi.
- **listbox_transaksi** menampilkan daftar transaksi yang telah dimasukkan.
- Fungsi **tambah_transaksi()** bertanggung jawab untuk memproses input dan menampilkannya.

### 4. Latihan
1. Tambahkan fitur validasi agar jumlah yang dimasukkan hanya angka.
2. Tambahkan fitur untuk menghapus transaksi yang dipilih dari listbox.
3. Modifikasi tampilan agar lebih menarik dengan warna dan ukuran yang lebih nyaman digunakan.
4. Simpan transaksi yang telah dicatat ke dalam file teks agar tetap tersimpan setelah program ditutup.

### 5. Kesimpulan
Hari ini kita telah belajar: 

✅ Dasar-dasar Tkinter untuk membuat antarmuka GUI 

✅ Membuat form input untuk mencatat pemasukan dan pengeluaran 

✅ Menampilkan transaksi dalam Listbox

Pada pertemuan berikutnya, kita akan belajar tentang menyimpan data transaksi ke dalam file dan membaca kembali saat aplikasi dijalankan!

**🚀Tugas**: Implementasikan salah satu latihan di atas dan uji coba programnya!





