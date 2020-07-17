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

OUTPUT:
1. LOGIN berhasil
![11 login ok](https://user-images.githubusercontent.com/62319893/87797114-7604a980-c874-11ea-8118-a528cd6ab948.PNG)

2. LOGIN gagal karena email salah
![12 login nggk ok](https://user-images.githubusercontent.com/62319893/87797118-7735d680-c874-11ea-8578-3481c194e297.PNG)

3. LOGIN gagal karna email atau password salah
![13 login pw sla](https://user-images.githubusercontent.com/62319893/87797124-79983080-c874-11ea-9e5f-ea6ca089442c.PNG)

4. Masuk beranda
![14 beranda ok](https://user-images.githubusercontent.com/62319893/87796798-08f11400-c874-11ea-936a-2e0b4172257c.PNG)

5. Ketika klik edit
![15 klik edit](https://user-images.githubusercontent.com/62319893/87796821-13131280-c874-11ea-8bd3-5931587cc160.PNG)

6. Mengedit email dari niajeng menjadi ajengnia@uad.id
![16 ubah ajeng nia](https://user-images.githubusercontent.com/62319893/87796863-2625e280-c874-11ea-91e4-0f2b35387189.PNG)

7. Email berhasil diubah
![17 terubahh](https://user-images.githubusercontent.com/62319893/87796877-2aea9680-c874-11ea-9d0b-a20b8fa000a8.PNG)

8. Ketika klik delete data yang diinginkan
![18  ketik mau hapus](https://user-images.githubusercontent.com/62319893/87796892-3211a480-c874-11ea-99c7-db3f82a7d52e.PNG)

9. Data yang dipilih berhasil terhapus
![19 sudah terhapus](https://user-images.githubusercontent.com/62319893/87796895-3342d180-c874-11ea-813a-d9070cfa08c1.PNG)

10. Ketika klik menambahkan data
![20 klik menambahkan data](https://user-images.githubusercontent.com/62319893/87796900-35a52b80-c874-11ea-9cce-013d0d47e39d.PNG)

11. Menambahkan data contoh: data marni
![21 tambah data marni](https://user-images.githubusercontent.com/62319893/87796905-36d65880-c874-11ea-93c3-9e5b1a13a2f8.PNG)

12. Tampilan berhasil menambahkan
![22 marni sudah  tbh](https://user-images.githubusercontent.com/62319893/87796919-3b027600-c874-11ea-8904-fbe9ee9d15b0.PNG)

KENDALA :
Ketika membuka localhost:8080 hanya loading saja, kemudian ketika port pada apache telah diganti juga tetap sama. Lalu ketika dapat diakses ada peberitahuan bahwa file rewrite.php tidak ada pada file system >command kemudian setelah ditambahkan masih belum bisa. Dan penyebab utamanya file rewrite.pp telah di block anti virus yang dimiliki oleh pc saya. Lalu saya hapus dan localhost:8080 dapat diakses kembali.

Upload Pada GitHub   
Kali ini saya post file menggunakan upload file dimana file tersebut file yang ditambahkan dan diedit dalam penambahan pebuatan login from dengan CRUD
![upload git](https://user-images.githubusercontent.com/62319893/87804354-f2e85100-c87d-11ea-9fef-1bd12bdb19cf.PNG)
![1 uip](https://user-images.githubusercontent.com/62319893/87804361-f54aab00-c87d-11ea-87f5-e204b21e7062.PNG)
![2 uip](https://user-images.githubusercontent.com/62319893/87804367-f7ad0500-c87d-11ea-8957-553c2e7d9179.PNG)
