Pertemuan 8: Sesi Latihan & Problem Solving
Tujuan Pembelajaran:
Pada akhir sesi ini, peserta mampu:
Mengidentifikasi dan memperbaiki bug atau error dalam program.
Mengembangkan solusi untuk meningkatkan fungsionalitas dashboard keuangan.
Melatih keterampilan problem-solving dalam pengembangan aplikasi.

1. Evaluasi dan Debugging Program
Sebelum masuk ke sesi latihan, peserta diminta untuk mengidentifikasi potensi permasalahan dalam kode yang telah dibuat.
a) Teknik Debugging
Menggunakan print statement untuk menampilkan nilai variabel pada titik-titik tertentu.
Membaca error message yang muncul saat program berjalan.
Menggunakan try-except untuk menangani error yang mungkin terjadi.
Menjalankan program secara bertahap untuk mengidentifikasi sumber kesalahan.
Contoh menangani error saat membaca database:
try:
    conn = sqlite3.connect("keuangan.db")
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM transaksi")
    data = cursor.fetchall()
    conn.close()
except Exception as e:
    print("Terjadi kesalahan:", e)


2. Studi Kasus dan Penyelesaian Masalah
Berikut beberapa skenario masalah yang akan diselesaikan:
Studi Kasus 1: Data Tidak Muncul di Tabel
Masalah: Setelah menambahkan transaksi, data tidak langsung muncul di tabel. Solusi: Tambahkan fungsi untuk memperbarui tabel setelah penambahan data.
def tambah_transaksi():
    # Proses menambahkan transaksi ke database
    update_tabel()  # Panggil fungsi untuk memperbarui tampilan tabel
Studi Kasus 2: Performa Dashboard Lambat
Masalah: Program berjalan lambat saat jumlah transaksi bertambah. Solusi: Optimalkan query database dan gunakan metode paging pada tampilan data.
cursor.execute("SELECT * FROM transaksi LIMIT 50")  # Batasi jumlah data yang diambil
Studi Kasus 3: Grafik Tidak Terupdate Otomatis
Masalah: Grafik pemasukan vs pengeluaran tidak berubah setelah transaksi baru ditambahkan. Solusi: Panggil fungsi update grafik setelah perubahan data.
def tambah_transaksi():
    # Menambahkan transaksi
    update_grafik()  # Memperbarui grafik secara otomatis

3. Latihan Mandiri
Peserta diberikan tantangan berikut untuk diselesaikan:
Menambahkan fitur pencarian transaksi berdasarkan kategori atau tanggal.
Membuat ringkasan keuangan otomatis yang menampilkan total pemasukan dan pengeluaran.
Mengembangkan sistem notifikasi jika saldo turun di bawah batas tertentu.
Menambahkan opsi ekspor laporan berdasarkan kategori transaksi.

4. Kesimpulan & Evaluasi
Hari ini kita telah belajar: 
✅ Mengenali dan memperbaiki bug dalam kode 
✅ Mengoptimalkan performa dashboard keuangan 
✅ Mengembangkan fitur tambahan berdasarkan kebutuhan pengguna
🚀 Tugas: Pilih salah satu tantangan di atas, implementasikan dalam proyek, dan lakukan presentasi hasilnya!

