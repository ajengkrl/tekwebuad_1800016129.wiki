## **Membuat Buku Alamat**
A.	**Memulai Angular**
1.	Instal angular dan NodeJs terlebih dahulu apabila belum mempunyai instalasi tersebut.
2.	Membuat project baru pada angular dengan menggunakan CMD  NodeJS >>ng new buku-alamat untuk membuat project buku-alamat >>ketik y unuk mangatur navigasi halaman >> pilih CSS untuk style desain>>lalu jalankan cd buku-alamat
1, 2,
3.	ng new buku-alamat tadi menghasilkan folder buku-alamat
3
4.	Kemudian ng serve untuk menjalankan  aplikasi buku-alamat lalu buka localhost:4200 pada browser 
4,5, aaaaaaaaaaaaa

B.	**Memasang Template**
1.	Ketik ng add @angular/material pada CMD >> pilih thema yang kita inginkan
6,7
2.	Untuk menerapkan template pada aplikasi kita perlu memasang beberapa komponen UI kedalam aplikasi, dengan cara:
a.	Memasukkan komponen material desain pada app.module.ts dengan mengimport material design component seperti dibawah ini.
8 mat toll bar
b.	Kemudian masukkan komponen desain pada app.component.html 
Bbbbbbbbbbb

C.	**Membuat Desain UI**
1.	Menambahan CSS pada file  app.component.css  dengan kode seperti dibawah ini, lalu ketik >>
ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk meliat output
9,10
2.	Menambahkan modul komponen Button  pada app.module.ts seperti dibawah ini;
8 mat tool bar 
3.	Menambahkan button pada app.component.html  didalam toolbar 
Mat tolllabhbd

D.	**Membuat Card Daftar Alamat**
1.	Memasukkan komponen card, list, dan icon  pada app.module.ts
11
2.	Membuat desain card pada app.component.html  dan memasukkan gambar pada folder assets agar gambar tersebut dapat muncul paada list yang kita buat, lalu ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output.
12 ,13, 14
3.	Kemudian menambahkan CSS pada  app.component.css untuk membuat tampilan card.
Card padding

E.	**Membuat List Menu**
1.	Menambahkan kode untuk menampilkan card dan list seperti dibawah ini pada app.module.ts 
15
2.	Kemudian pada app.component.html  menambahkan kode detail, edit, dan delete.
16
3.	Terdapat error pada saat menjalankan dikarenakan kurang menambahkan </mat-menu>.
17, 18 
4.	Ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output.
19

F.	**Menambahkan Dialog Penambahan Alamat**
1.	Menambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts.
20
2.	Kemudian membuat component baru untuk membuat desain dialog, melalui CMD dengan mengetik ng generate component tambah-alamat .
21
3.	Secara otomatis system Angular menambahkan kode baru pada app.module.ts .
22
4.	Lalu tambahkan komponen tersebut pada atribut EntryComponent yang ada pada app.module.ts 
23
5.	Membuat desai HTML dengan menambahkan alamat baru pada file tambah-alamat.component.html dengan kode seperti dibawah ini;
24
6.	Menambahkan perintah untuk menampilkan dialog pada file app.component.ts .
25
7.	Menambahkan perintah (click)=”tambahAlamat()” pada file app.compnent.html 
26 
8.	ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output.
27 output tam

G.	**Membuat Dialog Detail Alamat**
1.	Membuat komponen baru dengan mengetik pada CMD ng generate component detail-alamat 
28
2.	Menambahlan kode HTML pada  detail-alamat.html 
29
3.	Menambahkan DetailAlamatComponent pada EntryComponents pada file app.module.ts 
30
4.	Menambahkan komponen DetaailAlamatComponent pada  app.component.ts untuk membuka dialog.
31
5.	Menambahkan detailAlamat() melalui tombol DETAIL untuk memanggil fungsi detailAlamat()
32
6.	Ketika ng serve mengalami error pada  app.component.ts dikarenakan terdapat titik pada line 6
33,
7.	ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output
34

H.	**Membuat Dialog Konfirmasi Hapus Data**
1.	Membuat komponen dialog-konfirmasi dengan ketik ng c dialog-konfirmasi pada CMD
35
2.	Menambahkan DialogKonfirmasiCOmponent pada atribut EntryComponents pada file app.module.ts 
36
3.	Import komponen DialogKonfirmasiComponent pada app.component.ts  
37
4.	Menmbahkan kode HTML pada file dialog-konfirmasi.html  
38
5.	Menambahkan fungsi konfirmasi() pada ddialog-konfirmasi.component.ts untuk memberikan nilai true
39
6.	Terjadi error ketika menjalankan ng serve karena belum mem-public dialog  pada construct
40, public dialog
8.	ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output
41

I.	**Membuat API dengan Condeigniter**
1.	Download file dari repositori github https://github.com/faridsurya/restapi_codeigniter3  kemudian ekstrak file dan simpan pada folder htdocs pada XAMPP dengan nama rest-api.
44 pak farid, 43

J.	**Mengatur Koneksi HTTP Angular**
1.	Memasang modul HTTP pada app.module.ts seperti dibawah 
45 app modul ts
2.	Membuat api.service.rs  dengan menjalankan perintah ng g service api pada CMD pada menjalankan perintah ini mengalami error dikarenakan saya salah mengetik perintah, lalu saya ulang Kembali dan berhasil.
46, 47
3.	Menambahkan import HttpCLient pada api.service.ts 
48
4.	Menambahkan kode seperti dibawah ini pada api.service.ts 
49
5.	Kemudian memanggil data pada server melalui komponen app.component.ts  dengan menambahkan kode seperti dibawah ini:
50
6.	Lalu panggil data dari server http://localhost/rest-pi/index.php/api/status .  Jalankan aplikasi angular dengan periksa halaman console pada browser bagian Network. Apabila seperti gambar dibawah ini yang menunjukkan bahwa aplikasi angular sudah derjalan dengan baik dan memperoleh respon dari server.
Ok api status
 
K.	**Menampilkan Data Server**
1.	Membuat MySQL database dengan buat data dummy pada MysQL database. Buka aplikasi Phpmyadmin  melalui browser dengan alamat localhost/phpmyadmin . Kemudian buat database baru dengan nama buku-alamat. 
5, 54, 55, 56, 57
2.	Membuat data sample dengan mengeksekusi kode sql seperti pada gambar dibawah ini,
58,59
3.	Menyediakan data pada API Codeigniter agar API dapat  membaca data yang tersimpan dalam Mysql dengan membuka file application/confiq/database.php  dan isikan buku-alamat pada atribut database
60
4.	Membuka file application/controllers/Api.php 
61

L.	**Menampilkan Data Pada Apliasi Angular**
1.	Update file api.service.ts seperti gambar dibawah ini
62
2.	Update file app.component.ts
63
3.	Jalankan aplikasi Angular untuk memeriksa apakah data alamat yang disediakan oleh API Condeigniter sudah tersedia dengan memriksa Network pada Browser. Pada tahap ini mengalami error dikarenakan belum mengisi buku-alamat pada database
64, 65
4.	Kemudian error kembali dikarenakan salah ketik  tanda buku-alamat
66,67,68
5.	ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output
69
6.	Update file app.component.html  seperti gambar dibawah ini
70
7.	ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output
71
M.	**Menambahkan Data Baru**
1.	Masukkan kode pada file api.service.ts seperti gambar dibawah ini;
72
2.	Edit kode pada file tambah-alamat.component.ts seperti gambar dibawah ini;
73
3.	Edir kode pada file tambah-alamat.component.html seperti gambar dibawah ini;
74
4.	Kemudian tambahkan Form pada app.module.ts seperti gambar dibawah ini;
75
N.	**Membuat List Daftar Alamat Otomatis Diperbarui**
1.	Update data pada file app.component.ts seperti pada gambar dibawah ini;
76
O.	**Menampilkan Data**
1.	Menyesuaikan trigger pada tombol yang membuka dialog detail pada file app.component.html  seperti pada gambar dibawah ini;
77
2.	Update kode pada file app.component.ts  seperti pada gambar dibawah ini;
78
3.	Update kode pada file detail-alamat.component.ts seperti pada gambar dibawah ini;
79
4.	Update kode pada file  detai-alamat.component.html  seperti pada gambar dibawah ini;
80

P.	**Memperbarui Data**
1.	Pastikan tombol edit data sudh memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item))
77
2.	Update kode pada  app.component.ts seperti pada gambar dibawah ini;
81
3.	Update file  taambah-alamat.component.ts seperti pada gambar dibawah ini;
82
4.	Memodifikasi file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada dengan menyesuaikann kode pada  app.component.ts  seperti dibahwah ini;
83

Q.	**Menghapus Data**
1.	Memodifikasi file  app.component.ts seperti gambar dibawah ini;
2.	Memastikan perintah hapus pada tombol sudh dilengkapi parameter id data
84
3.	Pada saat menjalankan angular terdpat error pada app.component.ts pada line 69 dikarekan kelebihan tanda
85
4.	Kemudian saat di jalankan lagi terdapat error pada tambah-alamatt.component.ts  dikarenakan pada import belum dimasukkan Inject , error pada app.component.ts  karena pada Konfirmasi hapus belum diberi id
86
5.	Lalu error kembali pada  tambah-alamat.component.ts  pada line 13, 21 dikarenakan duplicate ng0nInit(){}
87
6.	Ketika dijalankan kembali error kembali pada app.component.ts  dikarenkn kurang tulisan item pada KonfirmasiHapus
89
7.	Kemudian ketika dijalan kan kembali dapat berjalan Compiled Successfully

 
R.	**Mendistribusikan Aplikasi ke Website**
1.	Dengan menjalankan perintah ng build –base-href ./ pada CMD
91
2.	Kemudian file yang dihasilkan yaitu dist,  isi dari file tersebut adalah buku-alamat.
93 
3.	Pindahkan file buku-alamat pada htdocs
94
4.	Aplikasi buku-alamat dapat dijalankan di browser dengan alamat localhost/buku-alamat
95 output

S.	**Upload File Ke Github**
1.	Jalankan perintah >> git init >> git status untuk mengetahui status, karena sebelumnya saya sudah add file buku-alamat ke gitbash jadi saat saya ingin me-gitbash file buku-alamat yang sama terjadi reintializing 
2.	Kemudian saya menjalan kan perintah>> git pull origin master dengan menghasilkan pemberitahuan bahwa file yang tergabung idak terkait pada history
3.	Lalu saya git pull origin master –allow-unrelated-histories agar file tersebut dapat terbaca pada history 
96
4.	Lalu saya menjalankan perintah git status untuk mengetahui file sudah commited atau tidak, dan ada beberapa file belum commited kemudian saya menjalankan perintah git add . untuk memasukkan semua file
97
5.	Kemudian git commit -m “first commit” >> git remote add origin (link gihutb) >>git remote >> git remote rename origin github (sya menjalan kan perinth ini karena melalui link Https tidak bisa jadi saya menggunkan link SSH >> git remote add github (link github ) >> git push -u github master.
98


