# TugasTigaBelas
# B.	Petunjuk
**1.	Buka project baru di NetBeans atau IDE yang mendukung JPA.
2.	Buat persistence unit:
•	Klik kanan pada package → New → Entity Classes from Database.
•	Pilih koneksi database yang digunakan.
•	Pilih tabel user atau akun_login yang berisi kolom seperti id, username, password, dan role.
•	Centang opsi atas dan bawah lalu klik Next, kemudian Finish.
3.	Buat Entity Class (misalnya User atau AkunLogin) sesuai dengan struktur tabel database.
4.	Buat class DAO (misalnya UserDAO) untuk operasi:
•	cekLogin(String username, String password) → memeriksa kecocokan akun di database.
5.	Buat GUI Form Login menggunakan Swing:
•	Tambahkan field username dan password serta tombol Login dan Batal.
•	Saat tombol Login ditekan, panggil method DAO untuk validasi.
•	Jika berhasil, tampilkan form utama (MainMenu atau Dashboard).
6.	Tambahkan validasi:
•	Cek apakah field kosong sebelum login.
•	Berikan pesan error jika login gagal.
7.	Jalankan program dan uji fungsi:
•	Login dengan akun yang valid.
•	Coba login dengan username atau password yang salah.
•	Tampilkan pesan sesuai kondisi login**
