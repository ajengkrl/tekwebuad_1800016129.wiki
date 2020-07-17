Untuk membuat Login Form  dengan CRUD  kita harus menyiapkan XAMPP, Visual studio code atau lainnya, Command Promt  dll.
Jadi untuk membuat Login Form dengan CRUD ini kita tinggal melanjutkan project kita yang kemarin dengan menambahkan kodingan.
1.	Sebelumnya Database yang kemarin tetap digunakan sebagai email dan password untuk masuk

2.	Membuat file view_tambahdata.php  untuk menampilkan save data yang ditambahkan
![8 tambah data](https://user-images.githubusercontent.com/62319893/87797061-67b68d80-c874-11ea-8551-96707317a8b5.PNG)

3.	Mengedit file user.php pada controllers dengan menambahkan fungsi tambahdata
![3 user php](https://user-images.githubusercontent.com/62319893/87796983-51a8cd00-c874-11ea-897a-ff45bf4e2028.PNG)
![4 user php](https://user-images.githubusercontent.com/62319893/87796993-53729080-c874-11ea-81e7-3b0f6ff6d2af.PNG)


4.	Menambahkan fungsi saveUser pada M_user.php pada models
![5 user model](https://user-images.githubusercontent.com/62319893/87796994-54a3bd80-c874-11ea-9c7e-909b6635b68a.PNG)
![6 user model](https://user-images.githubusercontent.com/62319893/87797017-5cfbf880-c874-11ea-9ff1-f167ff54434d.PNG)

5.	Kemudian menambahkan href pada user_view agar memanggil fungsi edit di controller dengan parameter user_id
![1 user view](https://user-images.githubusercontent.com/62319893/87796978-4e154600-c874-11ea-9290-07676d57529d.PNG)
![2 user view](https://user-images.githubusercontent.com/62319893/87796981-4fdf0980-c874-11ea-9afb-3a3f7542512a.PNG)


6.	Lalu ita tambahkan fungsi edit dan update di controller user.php dengan fungsi edit untuk menampilkan form mengedit data dan fungsi update untuk mengupdate data dari form database
![3 user php](https://user-images.githubusercontent.com/62319893/87796983-51a8cd00-c874-11ea-897a-ff45bf4e2028.PNG)
![4 user php](https://user-images.githubusercontent.com/62319893/87796993-53729080-c874-11ea-81e7-3b0f6ff6d2af.PNG)

7.	Kemudian kita membuat file user_view_edit.php untuk form edit data user
![7 user edit view](https://user-images.githubusercontent.com/62319893/87797056-65543380-c874-11ea-974e-6667c7fbb42e.PNG)

8.	Lalu kita tambahkan funsi update user pada M_user.php pada models untuk dipanggil ddari controller user ketika mengupdate ke database
![5 user model](https://user-images.githubusercontent.com/62319893/87796994-54a3bd80-c874-11ea-9c7e-909b6635b68a.PNG)

9.	Kemudian kita menambakan link untuk delete pada user_view.php
![1 user view](https://user-images.githubusercontent.com/62319893/87796978-4e154600-c874-11ea-9290-07676d57529d.PNG)
![2 user view](https://user-images.githubusercontent.com/62319893/87796981-4fdf0980-c874-11ea-9afb-3a3f7542512a.PNG)

10.	Kemudian pada controller user.php ditambahkan fungi delete
![3 user php](https://user-images.githubusercontent.com/62319893/87796983-51a8cd00-c874-11ea-897a-ff45bf4e2028.PNG)
![4 user php](https://user-images.githubusercontent.com/62319893/87796993-53729080-c874-11ea-81e7-3b0f6ff6d2af.PNG)

11.	Lalu pada M_user.php pda models tambahkan fungsi deleteuser untumenghapus user id berdasarkn link yang dipilih
![5 user model](https://user-images.githubusercontent.com/62319893/87796994-54a3bd80-c874-11ea-9c7e-909b6635b68a.PNG)
![6 user model](https://user-images.githubusercontent.com/62319893/87797017-5cfbf880-c874-11ea-9ff1-f167ff54434d.PNG)

