Untuk membuat Form Login  (username/email, password )dengan framework CodeIgniter. Yang kita lakukan pertama yaitu membuka xampp dan mengaktifkan mysql dan apache. 
Lalu ketik pada search folder dengan CMD lalu enter.
![4 cmd](https://user-images.githubusercontent.com/62319893/87075141-17bf4180-c24a-11ea-878e-eea8389cedd8.PNG)

Kemudian membuat data base pada phpmyadmin.
![1 data base](https://user-images.githubusercontent.com/62319893/87075128-1261f700-c24a-11ea-8dc7-80518dc7540c.PNG)

Lalu tambahkan data pada table tersebut.

![2 tambahkan data](https://user-images.githubusercontent.com/62319893/87075132-14c45100-c24a-11ea-8d39-efa934577d71.PNG)

Kemudian membuka Framework yang sudah kita download lalu ganti nama foldernya menjadi loginforms.
Kemudian pada app>Config>Database.php kita edit isi pada nama database dan host name yang kita gunakan.
![9 database ubah](https://user-images.githubusercontent.com/62319893/87075173-23ab0380-c24a-11ea-9871-b39b9cfa93e1.PNG)
![9 database ubahh](https://user-images.githubusercontent.com/62319893/87075182-26a5f400-c24a-11ea-9aff-b20be0e6d98e.PNG)

Kemudian kita konfigurasi pada bagian Model, View dan Controller (MVC).

1.	Membuat file baru pada controller dengan nama Login.php
![3 tulisan login](https://user-images.githubusercontent.com/62319893/87075135-155ce780-c24a-11ea-80d6-97f47cfa6efc.PNG)

Pada class controller login.php ini adalah controller untuk login user. Terdapat beberapa function diantaranya:
Fungsi __construct(), fungsi ini untuk meload model login. Semua fungsi yang lain dapat menggunakan model yang diload dari fungsi ini.
Kemudian terdapat fungsi index(), sebagai fungsi utama pada controller login. Fungsi ini akan menampilkan halaman login yang diambil dari view beranda.php. Namun apabila terdapat kiriman form saat tombol login diklik, maka akan dikerjakan validasi form.
Dengan mengecek database pada fungsi check_database(), apabila sesuai maka setiap field pada database seperti nama,username, dan email akan di set ke variabel session. dan halaman akan diarahkan ke halaman user. Namun bila validasi form gagal akan menampilkan pemberitahuan ‘Username atau Password salah’
Terakhir terdapat fungsi logout_proses(), fungsi ini sebagai fungsi untuk logout dimana akan di dikosongkan (unset) variabel session. kemudian halaman akan langsung diarahkan ke halaman login kembali.



2.	Membuat file baru pada controller dengan nama User.php
![5 user login](https://user-images.githubusercontent.com/62319893/87075147-1aba3200-c24a-11ea-927f-f872ccd72d7d.PNG)
![5 user loginn](https://user-images.githubusercontent.com/62319893/87075154-1beb5f00-c24a-11ea-8fb3-7d1c399845e7.PNG)

Validasi ini berfungsi untuk mencegah pengguna masuk pada halaman user tanpa melalui login. Sistem akan mengecek apakah pengguna sudah login atau belum jika belum maka kan menampilkan pemberitahuan bahwa user tersebut harus login terlebi dahulu.
Namun apabila user sudah login maka akan diambil setiap nilai session seperti username,nama dan email. Nantinya variabel ini akan diparsing ke view user_login.php.



3.	Membuat file baru pada model dengan nama M_user.php
![6 moodel user login](https://user-images.githubusercontent.com/62319893/87075161-1e4db900-c24a-11ea-92b2-992cc6e57043.PNG)

Pada bagian Model login ini berfungsi untuk mengambil data user yang ada didalam tabel user yang mengacu pada username dan password saat pengguna login dihalaman login.



4.	Membuat file baru pada view dengan nama user_login.php
![7 view login php](https://user-images.githubusercontent.com/62319893/87075162-1f7ee600-c24a-11ea-903c-2d7d6e2bdaaa.PNG)
![7 view login phpp](https://user-images.githubusercontent.com/62319893/87075165-20b01300-c24a-11ea-83db-14eddaf41bad.PNG)

View v_login berfungsi untuk menampilkan form login untuk pengguna memasukan username dan password untuk melakukan login.



5.	Membuat file baru dengan nama beranda.php
![8 beranda php](https://user-images.githubusercontent.com/62319893/87075168-2279d680-c24a-11ea-93e0-3e958543cba4.PNG)

View beranda.php berfungsi untuk menampilkan halaman user setelah pengguna login maka akan diarahkan kehalaman ini. Halaman ini menampilkan ucapan selamat datang kepada user yang telah login. Dengan menampilkan variabel seperti nama,username.
Terdapat juga tombol logout ketika pengguna mengklik tombol ini maka function logout_proses pada controller login akan dijalankan, sehingga pengguna akan logout dan variabel session akan dikosongkan.



Output
1. Tampilan LogIn
![10 tampilan utama login](https://user-images.githubusercontent.com/62319893/87075187-27d72100-c24a-11ea-8074-5cb34df34463.PNG)

2. LogIn Gagal
![11 login gagal](https://user-images.githubusercontent.com/62319893/87075194-29a0e480-c24a-11ea-821a-e14118009360.PNG)

3. LogIn Berhasil
![12 login berhasil](https://user-images.githubusercontent.com/62319893/87075196-2c033e80-c24a-11ea-8857-72a68bf0d15b.PNG)
 
4. Menekan LogOut kembali ke tampilan LogIn
![13 pencet logot kembali login](https://user-images.githubusercontent.com/62319893/87075203-2d346b80-c24a-11ea-9168-6786a47e35db.PNG)

Lalu Upload pad Git Hub

![gitbash](https://user-images.githubusercontent.com/62319893/87081287-47267c00-c253-11ea-9a6f-99f3e0a44181.PNG)
![bukti upload](https://user-images.githubusercontent.com/62319893/87081293-4a216c80-c253-11ea-9c2e-ec1720a62fae.PNG)

