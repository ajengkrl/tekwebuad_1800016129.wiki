Untuk membuat Login Form  dengan CRUD  kita harus menyiapkan XAMPP, Visual studio code atau lainnya, Command Promt  dll.
Jadi untuk membuat Login Form dengan CRUD ini kita tinggal melanjutkan project kita yang kemarin dengan menambahkan kodingan.
1.	Sebelumnya Database yang kemarin tetap digunakan sebagai email dan password untuk masuk

2.	Membuat file view_tambahdata.php  untuk menampilkan save data yang ditambahkan

3.	Mengedit file user.php pada controllers dengan menambahkan fungsi tambahdata

4.	Menambahkan fungsi saveUser pada M_user.php pada models

5.	Kemudian menambahkan href pada user_view agar memanggil fungsi edit di controller dengan parameter user_id

6.	Lalu ita tambahkan fungsi edit dan update di controller user.php dengan fungsi edit untuk menampilkan form mengedit data dan fungsi update untuk mengupdate data dari form database

7.	Kemudian kita membuat file user_view_edit.php untuk form edit data user

8.	Lalu kita tambahkan funsi update user pada M_user.php pada models untuk dipanggil ddari controller user ketika mengupdate ke database

9.	Kemudian menambahkan fungsi update user pada M_user.php pada models  untuk dipanggil dari controller ketika mengupdate data ke database

10.	Kemudian kita menambakan link untuk delete pada user_view

11.	Kemudian pada controller user.php ditambahkan fungi delete

12.	Lalu pada M_user.php pda models tambahkan fungsi deleteuser untumenghapus user id berdasarkn link yang dipilih
