## **Membuat Buku Alamat**

Nama : Ajeng Kurnia Ilahi
Nim  : 1800016129

A.	**Memulai Angular**
1.	Instal angular dan NodeJs terlebih dahulu apabila belum mempunyai instalasi tersebut.
2.	Membuat project baru pada angular dengan menggunakan CMD  NodeJS >>ng new buku-alamat untuk membuat project buku-alamat >>ketik y unuk mangatur navigasi halaman >> pilih CSS untuk style desain>>lalu jalankan cd buku-alamat
![1](https://user-images.githubusercontent.com/62319893/80083734-23bb3180-8580-11ea-94f2-503f84507e9f.PNG)
![2 succses buku](https://user-images.githubusercontent.com/62319893/80083739-24ec5e80-8580-11ea-87e3-89945b583230.PNG)

3.	ng new buku-alamat tadi menghasilkan folder buku-alamat
![3 cd buku](https://user-images.githubusercontent.com/62319893/80083741-261d8b80-8580-11ea-92bc-a62a95f6be84.PNG)

4.	Kemudian ng serve untuk menjalankan  aplikasi buku-alamat lalu buka localhost:4200 pada browser 
![4 ng serve](https://user-images.githubusercontent.com/62319893/80083748-274eb880-8580-11ea-8b5d-eaef15d25a2b.PNG)
![5 suces ng serve](https://user-images.githubusercontent.com/62319893/80083750-27e74f00-8580-11ea-866b-cd52aafabd45.PNG)
![aaaaaaaaaaaaaaaaaaaaa](https://user-images.githubusercontent.com/62319893/80083701-1b62f680-8580-11ea-84b0-dfaab1787010.PNG)

B.	**Memasang Template**
1.	Ketik ng add @angular/material pada CMD >> pilih thema yang kita inginkan
![6 angular material tema](https://user-images.githubusercontent.com/62319893/80083752-29187c00-8580-11ea-8d1d-72f12fedd896.PNG)
![7 sukses material](https://user-images.githubusercontent.com/62319893/80083758-29b11280-8580-11ea-985c-f11730a1f189.PNG)

2.	Untuk menerapkan template pada aplikasi kita perlu memasang beberapa komponen UI kedalam aplikasi, dengan cara:
a.	Memasukkan komponen material desain pada app.module.ts dengan mengimport material design component seperti dibawah ini.
![8 mat tool bar baru](https://user-images.githubusercontent.com/62319893/80083767-2c136c80-8580-11ea-8cd7-aadd6fdbd92c.PNG)

b.	Kemudian masukkan komponen desain pada app.component.html 
![bbbbbbbbbbbbbbb](https://user-images.githubusercontent.com/62319893/80083707-1c942380-8580-11ea-99b2-2c1c4fac2627.PNG)

C.	**Membuat Desain UI**
1.	Menambahan CSS pada file  app.component.css  dengan kode seperti dibawah ini, lalu ketik >>
ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk meliat output
![9 tambah spcer meteriaal](https://user-images.githubusercontent.com/62319893/80083772-2d449980-8580-11ea-8fd7-5e5283c177d9.PNG)
![10 output bukuuu](https://user-images.githubusercontent.com/62319893/80083776-2ddd3000-8580-11ea-85dd-458977316bd8.PNG)

2.	Menambahkan modul komponen Button  pada app.module.ts seperti dibawah ini;
![8 mat tool bar baru](https://user-images.githubusercontent.com/62319893/80083767-2c136c80-8580-11ea-8cd7-aadd6fdbd92c.PNG)
 
3.	Menambahkan button pada app.component.html  didalam toolbar 
![mat tollbaaaaaaaaaaaaaaaar](https://user-images.githubusercontent.com/62319893/80083725-1f8f1400-8580-11ea-8fd1-b52405ca27e1.PNG)

D.	**Membuat Card Daftar Alamat**
1.	Memasukkan komponen card, list, dan icon  pada app.module.ts.
![11 car list icon pada app module ts](https://user-images.githubusercontent.com/62319893/80083780-2f0e5d00-8580-11ea-8c5c-a9f7da25b78e.PNG)

2.	Membuat desain card pada app.component.html  dan memasukkan gambar pada folder assets agar gambar tersebut dapat muncul paada list yang kita buat, lalu ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output.
![12 div  avatarrrrrr](https://user-images.githubusercontent.com/62319893/80083284-a42d6280-857f-11ea-9584-62bb6c51eebf.PNG)
![13 output avatarrrr](https://user-images.githubusercontent.com/62319893/80083295-a7285300-857f-11ea-8409-05cb2bd3acf0.PNG)
![14 avatar ada gambarnya](https://user-images.githubusercontent.com/62319893/80083298-a7c0e980-857f-11ea-90e4-39fee3984bb0.PNG)

3.	Kemudian menambahkan CSS pada  app.component.css untuk membuat tampilan card.
Card padding

E.	**Membuat List Menu**
1.	Menambahkan kode untuk menampilkan card dan list seperti dibawah ini pada app.module.ts 
![15 mat menu modul buat list](https://user-images.githubusercontent.com/62319893/80083299-a8f21680-857f-11ea-898b-5eb70b144980.PNG)

2.	Kemudian pada app.component.html  menambahkan kode detail, edit, dan delete.
![16 mat menu pada htmml](https://user-images.githubusercontent.com/62319893/80083300-a98aad00-857f-11ea-9d45-4d5ced9a15b8.PNG)

3.	Terdapat error pada saat menjalankan dikarenakan kurang menambahkan </mat-menu>.
![17 error karena kurrag mat](https://user-images.githubusercontent.com/62319893/80083307-ab547080-857f-11ea-99eb-387a13edf6c1.PNG)
![18 kurnag matt](https://user-images.githubusercontent.com/62319893/80083309-ac859d80-857f-11ea-98e8-6ae8ac6931b7.PNG)
 
4.	Ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output.
![19 outputnyaaaaaa benar](https://user-images.githubusercontent.com/62319893/80083310-adb6ca80-857f-11ea-8b99-aca53bb37328.PNG)

F.	**Menambahkan Dialog Penambahan Alamat**
1.	Menambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts.
![20 matformmm app module ts](https://user-images.githubusercontent.com/62319893/80083315-aee7f780-857f-11ea-9a43-536654c34b4d.PNG)

2.	Kemudian membuat component baru untuk membuat desain dialog, melalui CMD dengan mengetik ng generate component tambah-alamat .
![21 ng generate](https://user-images.githubusercontent.com/62319893/80083317-b0192480-857f-11ea-87f5-81b96b75f0af.PNG)

3.	Secara otomatis system Angular menambahkan kode baru pada app.module.ts .
![22 app module update sendiri](https://user-images.githubusercontent.com/62319893/80083320-b1e2e800-857f-11ea-9717-cb293a97e982.PNG)

4.	Lalu tambahkan komponen tersebut pada atribut EntryComponent yang ada pada app.module.ts 
![23 entry component tambah alamat](https://user-images.githubusercontent.com/62319893/80083326-b27b7e80-857f-11ea-9305-84c1a80c0f6d.PNG)

5.	Membuat desai HTML dengan menambahkan alamat baru pada file tambah-alamat.component.html dengan kode seperti dibawah ini;
![24 tambah kodingan tambah alamat html](https://user-images.githubusercontent.com/62319893/80083332-b3acab80-857f-11ea-84eb-ea0bec5504b0.PNG)

6.	Menambahkan perintah untuk menampilkan dialog pada file app.component.ts .
![25 app module ts](https://user-images.githubusercontent.com/62319893/80083338-b5766f00-857f-11ea-903b-05ef8fc93b2a.PNG)

7.	Menambahkan perintah (click)=”tambahAlamat()” pada file app.compnent.html 
![26 membuat tambahan pada component html click buat alamat](https://user-images.githubusercontent.com/62319893/80083346-b7403280-857f-11ea-8ee3-dcac351a6775.PNG)

8.	ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output.
![27 output tambah alamat](https://user-images.githubusercontent.com/62319893/80083349-b8715f80-857f-11ea-929f-f53197060ea0.PNG)

G.	**Membuat Dialog Detail Alamat**
1.	Membuat komponen baru dengan mengetik pada CMD ng generate component detail-alamat 
![28 detai alamat  ng generate](https://user-images.githubusercontent.com/62319893/80083354-b9a28c80-857f-11ea-9e89-b3887cc9125e.PNG)

2.	Menambahlan kode HTML pada  detail-alamat.html 
![29 tambah detail alamat pada html](https://user-images.githubusercontent.com/62319893/80083358-bad3b980-857f-11ea-8b05-93f7ff8b09f2.PNG)

3.	Menambahkan DetailAlamatComponent pada EntryComponents pada file app.module.ts 
![30 tambah alamat detail alamat pada enry component](https://user-images.githubusercontent.com/62319893/80083363-bc04e680-857f-11ea-89dd-b311541895f4.PNG)

4.	Menambahkan komponen DetaailAlamatComponent pada  app.component.ts untuk membuka dialog.
![31 tambah detail alamatpada component  ts](https://user-images.githubusercontent.com/62319893/80083377-bdceaa00-857f-11ea-8e84-629bffa1fa0d.PNG)

5.	Menambahkan detailAlamat() melalui tombol DETAIL untuk memanggil fungsi detailAlamat()
![32 tambah click detail alamat pada](https://user-images.githubusercontent.com/62319893/80083381-bf986d80-857f-11ea-8a1f-ffed0f5cbd1a.PNG)

6.	Ketika ng serve mengalami error pada  app.component.ts dikarenakan terdapat titik pada line 6
![33 error component ts](https://user-images.githubusercontent.com/62319893/80083386-c0c99a80-857f-11ea-91ec-3393f7e30258.PNG)

7.	ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output
![34 output detail alamat](https://user-images.githubusercontent.com/62319893/80083388-c1fac780-857f-11ea-86bc-3e4eea9b2a28.PNG)

H.	**Membuat Dialog Konfirmasi Hapus Data**
1.	Membuat komponen dialog-konfirmasi dengan ketik ng c dialog-konfirmasi pada CMD
![35 ng g c dialog konfirmasi](https://user-images.githubusercontent.com/62319893/80083393-c32bf480-857f-11ea-9ff0-c019f68546de.PNG)


2.	Menambahkan DialogKonfirmasiCOmponent pada atribut EntryComponents pada file app.module.ts 
![36 entry component dialogkonfirmasi component](https://user-images.githubusercontent.com/62319893/80083397-c45d2180-857f-11ea-9cc2-a6e24e3eb0b0.PNG)

3.	Import komponen DialogKonfirmasiComponent pada app.component.ts  
![37  konfirmasi hapus component ts](https://user-images.githubusercontent.com/62319893/80083401-c58e4e80-857f-11ea-84b5-61f938c0e66a.PNG)

4.	Menmbahkan kode HTML pada file dialog-konfirmasi.html  
![38 tambah kode html pada ialog konfirmaasi html](https://user-images.githubusercontent.com/62319893/80083406-c6bf7b80-857f-11ea-84e2-65364c0b55bf.PNG)

5.	Menambahkan fungsi konfirmasi() pada ddialog-konfirmasi.component.ts untuk memberikan nilai true
![39 tambaan true pada dialog konfirmasi](https://user-images.githubusercontent.com/62319893/80083408-c7f0a880-857f-11ea-8424-991cabf798e8.PNG)

6.	Terjadi error ketika menjalankan ng serve karena belum mem-public dialog  pada construct
![40 error dialog closed](https://user-images.githubusercontent.com/62319893/80083411-c921d580-857f-11ea-9066-38369ad3b245.PNG)
![publikasi dialog](https://user-images.githubusercontent.com/62319893/80083732-228a0480-8580-11ea-9ae6-b822e7734ceb.PNG)

8.	ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output
![41 nggk jadi hapus di dbrowsernya](https://user-images.githubusercontent.com/62319893/80083413-ca530280-857f-11ea-9ae1-502b068dfaec.PNG)

I.	**Membuat API dengan Condeigniter**
1.	Download file dari repositori github https://github.com/faridsurya/restapi_codeigniter3  kemudian ekstrak file dan simpan pada folder htdocs pada XAMPP dengan nama rest-api.
![44 pak fariddddddddddddddddddddd](https://user-images.githubusercontent.com/62319893/80083426-cde68980-857f-11ea-9765-e5b77e0f891a.PNG)
![43 folder rest-api](https://user-images.githubusercontent.com/62319893/80083422-ccb55c80-857f-11ea-85dc-add02b4c6954.PNG)


J.	**Mengatur Koneksi HTTP Angular**
1.	Memasang modul HTTP pada app.module.ts seperti dibawah 
![45 app module ts htttp](https://user-images.githubusercontent.com/62319893/80083433-cf17b680-857f-11ea-81b5-4e873e3e0dc9.PNG)

2.	Membuat api.service.rs  dengan menjalankan perintah ng g service api pada CMD pada menjalankan perintah ini mengalami error dikarenakan saya salah mengetik perintah, lalu saya ulang Kembali dan berhasil.
![46 error kelenihan generate](https://user-images.githubusercontent.com/62319893/80083440-d212a700-857f-11ea-911e-4be8d4ccc20e.PNG)
![47 ng g service api benar](https://user-images.githubusercontent.com/62319893/80083446-d3dc6a80-857f-11ea-87a8-b22c46638ac4.PNG)

3.	Menambahkan import HttpCLient pada api.service.ts 
![48 api seris ts](https://user-images.githubusercontent.com/62319893/80083451-d50d9780-857f-11ea-9418-cf2594310873.PNG)

4.	Menambahkan kode seperti dibawah ini pada api.service.ts 
![49 memanggil servis ts return](https://user-images.githubusercontent.com/62319893/80083454-d63ec480-857f-11ea-9f87-113d2a7f011a.PNG)

5.	Kemudian memanggil data pada server melalui komponen app.component.ts  dengan menambahkan kode seperti dibawah ini:
![50 kode tambahan api status component ts](https://user-images.githubusercontent.com/62319893/80083458-d76ff180-857f-11ea-90cf-4e1e72aa7ee3.PNG)

6.	Lalu panggil data dari server http://localhost/rest-pi/index.php/api/status .  Jalankan aplikasi angular dengan periksa halaman console pada browser bagian Network. Apabila seperti gambar dibawah ini yang menunjukkan bahwa aplikasi angular sudah derjalan dengan baik dan memperoleh respon dari server.
![oke api status](https://user-images.githubusercontent.com/62319893/80083728-20c04100-8580-11ea-9bba-a9083a1081ea.PNG)
 
K.	**Menampilkan Data Server**
1.	Membuat MySQL database dengan buat data dummy pada MysQL database. Buka aplikasi Phpmyadmin  melalui browser dengan alamat localhost/phpmyadmin . Kemudian buat database baru dengan nama buku-alamat. 
![53 dataabse buku-alamat](https://user-images.githubusercontent.com/62319893/80083473-db037880-857f-11ea-94b6-1e1329691571.PNG)
![54 create table](https://user-images.githubusercontent.com/62319893/80083474-dc34a580-857f-11ea-95cf-7ca9ed8988c3.PNG)
![55 isi table](https://user-images.githubusercontent.com/62319893/80083478-dd65d280-857f-11ea-94a5-4c6452b2fa5c.PNG)
![56 primary](https://user-images.githubusercontent.com/62319893/80083486-df2f9600-857f-11ea-84a9-5e46a74bf4d4.PNG)
![57 jadi primary](https://user-images.githubusercontent.com/62319893/80083488-e060c300-857f-11ea-8159-3f97b618d5fa.PNG)

2.	Membuat data sample dengan mengeksekusi kode sql seperti pada gambar dibawah ini,
![58 data base hasanuddin](https://user-images.githubusercontent.com/62319893/80083495-e191f000-857f-11ea-871f-0e273c8dd5e5.PNG)
![59 id nullllll](https://user-images.githubusercontent.com/62319893/80083499-e35bb380-857f-11ea-8fed-2ea4072c6903.PNG)

3.	Menyediakan data pada API Codeigniter agar API dapat  membaca data yang tersimpan dalam Mysql dengan membuka file application/confiq/database.php  dan isikan buku-alamat pada atribut database
![60 data base php](https://user-images.githubusercontent.com/62319893/80083505-e48ce080-857f-11ea-8891-40df57164212.PNG)

4.	Membuka file application/controllers/Api.php 
![61 controller](https://user-images.githubusercontent.com/62319893/80083508-e5be0d80-857f-11ea-9c88-d7ebd4af01c2.PNG)

L.	**Menampilkan Data Pada Apliasi Angular**
1.	Update file api.service.ts seperti gambar dibawah ini
![62 app service ts](https://user-images.githubusercontent.com/62319893/80083512-e787d100-857f-11ea-9901-37c2bddf6a0a.PNG)

2.	Update file app.component.ts
![63 component ts gnti get dta](https://user-images.githubusercontent.com/62319893/80083518-e8b8fe00-857f-11ea-989e-adafdfe98337.PNG)

3.	Jalankan aplikasi Angular untuk memeriksa apakah data alamat yang disediakan oleh API Condeigniter sudah tersedia dengan memriksa Network pada Browser. Pada tahap ini mengalami error dikarenakan belum mengisi buku-alamat pada database
![64 error network](https://user-images.githubusercontent.com/62319893/80083527-ea82c180-857f-11ea-89a1-12ac6fa9ccfa.PNG)
![65 nambah buku-alamat](https://user-images.githubusercontent.com/62319893/80083535-eb1b5800-857f-11ea-83d3-cce5d8d032b7.PNG)

4.	Kemudian error kembali dikarenakan salah ketik  tanda buku-alamat
![66 errorr](https://user-images.githubusercontent.com/62319893/80083540-ec4c8500-857f-11ea-9ca9-d1ebf6b073fa.PNG)
![67 erro lg](https://user-images.githubusercontent.com/62319893/80083546-ee164880-857f-11ea-8886-a1d90e0263be.PNG)
![68 gara kura tanda buku alamat](https://user-images.githubusercontent.com/62319893/80083551-ef477580-857f-11ea-80d2-8ef3938d0adb.PNG)

5.	ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output
![69 yeyayyyy buku alamat aman](https://user-images.githubusercontent.com/62319893/80083556-f078a280-857f-11ea-812d-f54e1f1e0de6.PNG)

6.	Update file app.component.html  seperti gambar dibawah ini
![70 mat liene item](https://user-images.githubusercontent.com/62319893/80083563-f2dafc80-857f-11ea-8bfd-5ae82972ae2a.PNG)

7.	ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output
![71 hasanuddin uye](https://user-images.githubusercontent.com/62319893/80083566-f4a4c000-857f-11ea-8a37-44ad22fd94e8.PNG)

M.	**Menambahkan Data Baru**
1.	Masukkan kode pada file api.service.ts seperti gambar dibawah ini;
![72 menambah data baru aapp service tss](https://user-images.githubusercontent.com/62319893/80083573-f66e8380-857f-11ea-9d7d-2c54e115b882.PNG)

2.	Edit kode pada file tambah-alamat.component.ts seperti gambar dibawah ini;
![73 ubah data component ts](https://user-images.githubusercontent.com/62319893/80083589-f9697400-857f-11ea-8e1c-05a5462ea5ef.PNG)

3.	Edir kode pada file tambah-alamat.component.html seperti gambar dibawah ini;
![74 component html nya](https://user-images.githubusercontent.com/62319893/80083592-fa020a80-857f-11ea-81c5-d64492bc210d.PNG)

4.	Kemudian tambahkan Form pada app.module.ts seperti gambar dibawah ini;
![75 form module ts](https://user-images.githubusercontent.com/62319893/80083596-fb333780-857f-11ea-8be7-86fbb39de7f9.PNG)

N.	**Membuat List Daftar Alamat Otomatis Diperbarui**
1.	Update data pada file app.component.ts seperti pada gambar dibawah ini;
![76 nambah get data](https://user-images.githubusercontent.com/62319893/80083599-fcfcfb00-857f-11ea-8452-75e3f1e49a25.PNG)

O.	**Menampilkan Data**
1.	Menyesuaikan trigger pada tombol yang membuka dialog detail pada file app.component.html  seperti pada gambar dibawah ini;
![77 click edit alamat](https://user-images.githubusercontent.com/62319893/80083604-fec6be80-857f-11ea-9063-077d70449829.PNG)

2.	Update kode pada file app.component.ts  seperti pada gambar dibawah ini;
![78 data item](https://user-images.githubusercontent.com/62319893/80083612-00908200-8580-11ea-8bc0-c65c871af3a7.PNG)

3.	Update kode pada file detail-alamat.component.ts seperti pada gambar dibawah ini;
![79 detail alamat](https://user-images.githubusercontent.com/62319893/80083619-01c1af00-8580-11ea-998d-2cbb3a5380e6.PNG)

4.	Update kode pada file  detai-alamat.component.html  seperti pada gambar dibawah ini;
![80 data item alamat kota porpinsisss](https://user-images.githubusercontent.com/62319893/80083620-02f2dc00-8580-11ea-9dc3-fdcf35ba600c.PNG)

P.	**Memperbarui Data**
1.	Pastikan tombol edit data sudh memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item))
![77 click edit alamat](https://user-images.githubusercontent.com/62319893/80083604-fec6be80-857f-11ea-9063-077d70449829.PNG)

2.	Update kode pada  app.component.ts seperti pada gambar dibawah ini;
![81 app component data data](https://user-images.githubusercontent.com/62319893/80083628-05553600-8580-11ea-95a2-68c0192b4f7d.PNG)

3.	Update file  taambah-alamat.component.ts seperti pada gambar dibawah ini;
![82 tambah alamat component ts  daata any](https://user-images.githubusercontent.com/62319893/80083632-06866300-8580-11ea-992d-8b1178e6fcd6.PNG)

4.	Memodifikasi file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada dengan menyesuaikann kode pada  app.component.ts  seperti dibahwah ini;
![83 data null](https://user-images.githubusercontent.com/62319893/80083634-07b79000-8580-11ea-98a9-8b40f4e41175.PNG)

Q.	**Menghapus Data**
1.	Memodifikasi file  app.component.ts seperti gambar dibawah ini;
2.	Memastikan perintah hapus pada tombol sudh dilengkapi parameter id data
![84 dialog konfirmasi](https://user-images.githubusercontent.com/62319893/80083638-08e8bd00-8580-11ea-9dd0-adb7cf0ab0be.PNG)

3.	Pada saat menjalankan angular terdpat error pada app.component.ts pada line 69 dikarekan kelebihan tanda
![85 error karna tanda](https://user-images.githubusercontent.com/62319893/80083646-0ab28080-8580-11ea-88b6-5401a1c4fbde.PNG)

4.	Kemudian saat di jalankan lagi terdapat error pada tambah-alamatt.component.ts  dikarenakan pada import belum dimasukkan Inject , error pada app.component.ts  karena pada Konfirmasi hapus belum diberi id
![86 onniitititigfdjd](https://user-images.githubusercontent.com/62319893/80083647-0be3ad80-8580-11ea-8756-48009000018d.PNG)

5.	Lalu error kembali pada  tambah-alamat.component.ts  pada line 13, 21 dikarenakan duplicate ng0nInit(){}
![87 error duplicate ngoinit](https://user-images.githubusercontent.com/62319893/80083649-0d14da80-8580-11ea-9c29-80a2cf7e6284.PNG)

6.	Ketika dijalankan kembali error kembali pada app.component.ts  dikarenkn kurang tulisan item pada KonfirmasiHapus
![89 error pada component ts kurang item pada konfirmasi hapus](https://user-images.githubusercontent.com/62319893/80083656-0f773480-8580-11ea-93c8-3954bae1611c.PNG)

7.	Kemudian ketika dijalan kan kembali dapat berjalan Compiled Successfully

 
R.	**Mendistribusikan Aplikasi ke Website**
1.	Dengan menjalankan perintah ng build –base-href ./ pada CMD
![91 ng build](https://user-images.githubusercontent.com/62319893/80083664-11d98e80-8580-11ea-950d-8e54ccedbe20.PNG)

2.	Kemudian file yang dihasilkan yaitu dist,  isi dari file tersebut adalah buku-alamat.
![93 dist](https://user-images.githubusercontent.com/62319893/80083671-13a35200-8580-11ea-92ef-d6ce28602c88.PNG)

3.	Pindahkan file buku-alamat pada htdocs
![94 bukujjfdfd](https://user-images.githubusercontent.com/62319893/80083674-14d47f00-8580-11ea-91a8-79830069ff75.PNG)

4.	Aplikasi buku-alamat dapat dijalankan di browser dengan alamat localhost/buku-alamat
![95 output](https://user-images.githubusercontent.com/62319893/80083684-1736d900-8580-11ea-8f80-7fb713f51b18.PNG)

S.	**Upload File Ke Github**
1.	Jalankan perintah >> git init >> git status untuk mengetahui status, karena sebelumnya saya sudah add file buku-alamat ke gitbash jadi saat saya ingin me-gitbash file buku-alamat yang sama terjadi reintializing 
2.	Kemudian saya menjalan kan perintah>> git pull origin master dengan menghasilkan pemberitahuan bahwa file yang tergabung idak terkait pada history
3.	Lalu saya git pull origin master –allow-unrelated-histories agar file tersebut dapat terbaca pada history 
![96 git hub nya reintal](https://user-images.githubusercontent.com/62319893/80083690-18680600-8580-11ea-9009-85b532d8c47f.PNG)

4.	Lalu saya menjalankan perintah git status untuk mengetahui file sudah commited atau tidak, dan ada beberapa file belum commited kemudian saya menjalankan perintah git add . untuk memasukkan semua file
![97 git status nya](https://user-images.githubusercontent.com/62319893/80083692-19993300-8580-11ea-85b5-aa429c4edef9.PNG)

5.	Kemudian git commit -m “first commit” >> git remote add origin (link gihutb) >>git remote >> git remote rename origin github (sya menjalan kan perinth ini karena melalui link Https tidak bisa jadi saya menggunkan link SSH >> git remote add github (link github ) >> git push -u github master.
![98 akhir](https://user-images.githubusercontent.com/62319893/80083697-1a31c980-8580-11ea-8e4a-5ad22febf3ae.PNG)



## **Membuat Buku Alamat**
A.	**Memulai Angular**
1.	Instal angular dan NodeJs terlebih dahulu apabila belum mempunyai instalasi tersebut.
2.	Membuat project baru pada angular dengan menggunakan CMD  NodeJS >>ng new buku-alamat untuk membuat project buku-alamat >>ketik y unuk mangatur navigasi halaman >> pilih CSS untuk style desain>>lalu jalankan cd buku-alamat
![1](https://user-images.githubusercontent.com/62319893/80083734-23bb3180-8580-11ea-94f2-503f84507e9f.PNG)
![2 succses buku](https://user-images.githubusercontent.com/62319893/80083739-24ec5e80-8580-11ea-87e3-89945b583230.PNG)

3.	ng new buku-alamat tadi menghasilkan folder buku-alamat
![3 cd buku](https://user-images.githubusercontent.com/62319893/80083741-261d8b80-8580-11ea-92bc-a62a95f6be84.PNG)

4.	Kemudian ng serve untuk menjalankan  aplikasi buku-alamat lalu buka localhost:4200 pada browser 
![4 ng serve](https://user-images.githubusercontent.com/62319893/80083748-274eb880-8580-11ea-8b5d-eaef15d25a2b.PNG)
![5 suces ng serve](https://user-images.githubusercontent.com/62319893/80083750-27e74f00-8580-11ea-866b-cd52aafabd45.PNG)
![aaaaaaaaaaaaaaaaaaaaa](https://user-images.githubusercontent.com/62319893/80083701-1b62f680-8580-11ea-84b0-dfaab1787010.PNG)

B.	**Memasang Template**
1.	Ketik ng add @angular/material pada CMD >> pilih thema yang kita inginkan
![6 angular material tema](https://user-images.githubusercontent.com/62319893/80083752-29187c00-8580-11ea-8d1d-72f12fedd896.PNG)
![7 sukses material](https://user-images.githubusercontent.com/62319893/80083758-29b11280-8580-11ea-985c-f11730a1f189.PNG)

2.	Untuk menerapkan template pada aplikasi kita perlu memasang beberapa komponen UI kedalam aplikasi, dengan cara:
a.	Memasukkan komponen material desain pada app.module.ts dengan mengimport material design component seperti dibawah ini.
![8 mat tool bar baru](https://user-images.githubusercontent.com/62319893/80083767-2c136c80-8580-11ea-8cd7-aadd6fdbd92c.PNG)

b.	Kemudian masukkan komponen desain pada app.component.html 
![bbbbbbbbbbbbbbb](https://user-images.githubusercontent.com/62319893/80083707-1c942380-8580-11ea-99b2-2c1c4fac2627.PNG)

C.	**Membuat Desain UI**
1.	Menambahan CSS pada file  app.component.css  dengan kode seperti dibawah ini, lalu ketik >>
ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk meliat output
![9 tambah spcer meteriaal](https://user-images.githubusercontent.com/62319893/80083772-2d449980-8580-11ea-8fd7-5e5283c177d9.PNG)
![10 output bukuuu](https://user-images.githubusercontent.com/62319893/80083776-2ddd3000-8580-11ea-85dd-458977316bd8.PNG)

2.	Menambahkan modul komponen Button  pada app.module.ts seperti dibawah ini;
![8 mat tool bar baru](https://user-images.githubusercontent.com/62319893/80083767-2c136c80-8580-11ea-8cd7-aadd6fdbd92c.PNG)
 
3.	Menambahkan button pada app.component.html  didalam toolbar 
![mat tollbaaaaaaaaaaaaaaaar](https://user-images.githubusercontent.com/62319893/80083725-1f8f1400-8580-11ea-8fd1-b52405ca27e1.PNG)

D.	**Membuat Card Daftar Alamat**
1.	Memasukkan komponen card, list, dan icon  pada app.module.ts.
![11 car list icon pada app module ts](https://user-images.githubusercontent.com/62319893/80083780-2f0e5d00-8580-11ea-8c5c-a9f7da25b78e.PNG)

2.	Membuat desain card pada app.component.html  dan memasukkan gambar pada folder assets agar gambar tersebut dapat muncul paada list yang kita buat, lalu ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output.
![12 div  avatarrrrrr](https://user-images.githubusercontent.com/62319893/80083284-a42d6280-857f-11ea-9584-62bb6c51eebf.PNG)
![13 output avatarrrr](https://user-images.githubusercontent.com/62319893/80083295-a7285300-857f-11ea-8409-05cb2bd3acf0.PNG)
![14 avatar ada gambarnya](https://user-images.githubusercontent.com/62319893/80083298-a7c0e980-857f-11ea-90e4-39fee3984bb0.PNG)

3.	Kemudian menambahkan CSS pada  app.component.css untuk membuat tampilan card.
Card padding

E.	**Membuat List Menu**
1.	Menambahkan kode untuk menampilkan card dan list seperti dibawah ini pada app.module.ts 
![15 mat menu modul buat list](https://user-images.githubusercontent.com/62319893/80083299-a8f21680-857f-11ea-898b-5eb70b144980.PNG)

2.	Kemudian pada app.component.html  menambahkan kode detail, edit, dan delete.
![16 mat menu pada htmml](https://user-images.githubusercontent.com/62319893/80083300-a98aad00-857f-11ea-9d45-4d5ced9a15b8.PNG)

3.	Terdapat error pada saat menjalankan dikarenakan kurang menambahkan </mat-menu>.
![17 error karena kurrag mat](https://user-images.githubusercontent.com/62319893/80083307-ab547080-857f-11ea-99eb-387a13edf6c1.PNG)
![18 kurnag matt](https://user-images.githubusercontent.com/62319893/80083309-ac859d80-857f-11ea-98e8-6ae8ac6931b7.PNG)
 
4.	Ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output.
![19 outputnyaaaaaa benar](https://user-images.githubusercontent.com/62319893/80083310-adb6ca80-857f-11ea-8b99-aca53bb37328.PNG)

F.	**Menambahkan Dialog Penambahan Alamat**
1.	Menambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts.
![20 matformmm app module ts](https://user-images.githubusercontent.com/62319893/80083315-aee7f780-857f-11ea-9a43-536654c34b4d.PNG)

2.	Kemudian membuat component baru untuk membuat desain dialog, melalui CMD dengan mengetik ng generate component tambah-alamat .
![21 ng generate](https://user-images.githubusercontent.com/62319893/80083317-b0192480-857f-11ea-87f5-81b96b75f0af.PNG)

3.	Secara otomatis system Angular menambahkan kode baru pada app.module.ts .
![22 app module update sendiri](https://user-images.githubusercontent.com/62319893/80083320-b1e2e800-857f-11ea-9717-cb293a97e982.PNG)

4.	Lalu tambahkan komponen tersebut pada atribut EntryComponent yang ada pada app.module.ts 
![23 entry component tambah alamat](https://user-images.githubusercontent.com/62319893/80083326-b27b7e80-857f-11ea-9305-84c1a80c0f6d.PNG)

5.	Membuat desai HTML dengan menambahkan alamat baru pada file tambah-alamat.component.html dengan kode seperti dibawah ini;
![24 tambah kodingan tambah alamat html](https://user-images.githubusercontent.com/62319893/80083332-b3acab80-857f-11ea-84eb-ea0bec5504b0.PNG)

6.	Menambahkan perintah untuk menampilkan dialog pada file app.component.ts .
![25 app module ts](https://user-images.githubusercontent.com/62319893/80083338-b5766f00-857f-11ea-903b-05ef8fc93b2a.PNG)

7.	Menambahkan perintah (click)=”tambahAlamat()” pada file app.compnent.html 
![26 membuat tambahan pada component html click buat alamat](https://user-images.githubusercontent.com/62319893/80083346-b7403280-857f-11ea-8ee3-dcac351a6775.PNG)

8.	ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output.
![27 output tambah alamat](https://user-images.githubusercontent.com/62319893/80083349-b8715f80-857f-11ea-929f-f53197060ea0.PNG)

G.	**Membuat Dialog Detail Alamat**
1.	Membuat komponen baru dengan mengetik pada CMD ng generate component detail-alamat 
![28 detai alamat  ng generate](https://user-images.githubusercontent.com/62319893/80083354-b9a28c80-857f-11ea-9e89-b3887cc9125e.PNG)

2.	Menambahlan kode HTML pada  detail-alamat.html 
![29 tambah detail alamat pada html](https://user-images.githubusercontent.com/62319893/80083358-bad3b980-857f-11ea-8b05-93f7ff8b09f2.PNG)

3.	Menambahkan DetailAlamatComponent pada EntryComponents pada file app.module.ts 
![30 tambah alamat detail alamat pada enry component](https://user-images.githubusercontent.com/62319893/80083363-bc04e680-857f-11ea-89dd-b311541895f4.PNG)

4.	Menambahkan komponen DetaailAlamatComponent pada  app.component.ts untuk membuka dialog.
![31 tambah detail alamatpada component  ts](https://user-images.githubusercontent.com/62319893/80083377-bdceaa00-857f-11ea-8e84-629bffa1fa0d.PNG)

5.	Menambahkan detailAlamat() melalui tombol DETAIL untuk memanggil fungsi detailAlamat()
![32 tambah click detail alamat pada](https://user-images.githubusercontent.com/62319893/80083381-bf986d80-857f-11ea-8a1f-ffed0f5cbd1a.PNG)

6.	Ketika ng serve mengalami error pada  app.component.ts dikarenakan terdapat titik pada line 6
![33 error component ts](https://user-images.githubusercontent.com/62319893/80083386-c0c99a80-857f-11ea-91ec-3393f7e30258.PNG)

7.	ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output
![34 output detail alamat](https://user-images.githubusercontent.com/62319893/80083388-c1fac780-857f-11ea-86bc-3e4eea9b2a28.PNG)

H.	**Membuat Dialog Konfirmasi Hapus Data**
1.	Membuat komponen dialog-konfirmasi dengan ketik ng c dialog-konfirmasi pada CMD
![35 ng g c dialog konfirmasi](https://user-images.githubusercontent.com/62319893/80083393-c32bf480-857f-11ea-9ff0-c019f68546de.PNG)


2.	Menambahkan DialogKonfirmasiCOmponent pada atribut EntryComponents pada file app.module.ts 
![36 entry component dialogkonfirmasi component](https://user-images.githubusercontent.com/62319893/80083397-c45d2180-857f-11ea-9cc2-a6e24e3eb0b0.PNG)

3.	Import komponen DialogKonfirmasiComponent pada app.component.ts  
![37  konfirmasi hapus component ts](https://user-images.githubusercontent.com/62319893/80083401-c58e4e80-857f-11ea-84b5-61f938c0e66a.PNG)

4.	Menmbahkan kode HTML pada file dialog-konfirmasi.html  
![38 tambah kode html pada ialog konfirmaasi html](https://user-images.githubusercontent.com/62319893/80083406-c6bf7b80-857f-11ea-84e2-65364c0b55bf.PNG)

5.	Menambahkan fungsi konfirmasi() pada ddialog-konfirmasi.component.ts untuk memberikan nilai true
![39 tambaan true pada dialog konfirmasi](https://user-images.githubusercontent.com/62319893/80083408-c7f0a880-857f-11ea-8424-991cabf798e8.PNG)

6.	Terjadi error ketika menjalankan ng serve karena belum mem-public dialog  pada construct
![40 error dialog closed](https://user-images.githubusercontent.com/62319893/80083411-c921d580-857f-11ea-9066-38369ad3b245.PNG)
![publikasi dialog](https://user-images.githubusercontent.com/62319893/80083732-228a0480-8580-11ea-9ae6-b822e7734ceb.PNG)

8.	ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output
![41 nggk jadi hapus di dbrowsernya](https://user-images.githubusercontent.com/62319893/80083413-ca530280-857f-11ea-9ae1-502b068dfaec.PNG)

I.	**Membuat API dengan Condeigniter**
1.	Download file dari repositori github https://github.com/faridsurya/restapi_codeigniter3  kemudian ekstrak file dan simpan pada folder htdocs pada XAMPP dengan nama rest-api.
![44 pak fariddddddddddddddddddddd](https://user-images.githubusercontent.com/62319893/80083426-cde68980-857f-11ea-9765-e5b77e0f891a.PNG)
![43 folder rest-api](https://user-images.githubusercontent.com/62319893/80083422-ccb55c80-857f-11ea-85dc-add02b4c6954.PNG)


J.	**Mengatur Koneksi HTTP Angular**
1.	Memasang modul HTTP pada app.module.ts seperti dibawah 
![45 app module ts htttp](https://user-images.githubusercontent.com/62319893/80083433-cf17b680-857f-11ea-81b5-4e873e3e0dc9.PNG)

2.	Membuat api.service.rs  dengan menjalankan perintah ng g service api pada CMD pada menjalankan perintah ini mengalami error dikarenakan saya salah mengetik perintah, lalu saya ulang Kembali dan berhasil.
![46 error kelenihan generate](https://user-images.githubusercontent.com/62319893/80083440-d212a700-857f-11ea-911e-4be8d4ccc20e.PNG)
![47 ng g service api benar](https://user-images.githubusercontent.com/62319893/80083446-d3dc6a80-857f-11ea-87a8-b22c46638ac4.PNG)

3.	Menambahkan import HttpCLient pada api.service.ts 
![48 api seris ts](https://user-images.githubusercontent.com/62319893/80083451-d50d9780-857f-11ea-9418-cf2594310873.PNG)

4.	Menambahkan kode seperti dibawah ini pada api.service.ts 
![49 memanggil servis ts return](https://user-images.githubusercontent.com/62319893/80083454-d63ec480-857f-11ea-9f87-113d2a7f011a.PNG)

5.	Kemudian memanggil data pada server melalui komponen app.component.ts  dengan menambahkan kode seperti dibawah ini:
![50 kode tambahan api status component ts](https://user-images.githubusercontent.com/62319893/80083458-d76ff180-857f-11ea-90cf-4e1e72aa7ee3.PNG)

6.	Lalu panggil data dari server http://localhost/rest-pi/index.php/api/status .  Jalankan aplikasi angular dengan periksa halaman console pada browser bagian Network. Apabila seperti gambar dibawah ini yang menunjukkan bahwa aplikasi angular sudah derjalan dengan baik dan memperoleh respon dari server.
![oke api status](https://user-images.githubusercontent.com/62319893/80083728-20c04100-8580-11ea-9bba-a9083a1081ea.PNG)
 
K.	**Menampilkan Data Server**
1.	Membuat MySQL database dengan buat data dummy pada MysQL database. Buka aplikasi Phpmyadmin  melalui browser dengan alamat localhost/phpmyadmin . Kemudian buat database baru dengan nama buku-alamat. 
![53 dataabse buku-alamat](https://user-images.githubusercontent.com/62319893/80083473-db037880-857f-11ea-94b6-1e1329691571.PNG)
![54 create table](https://user-images.githubusercontent.com/62319893/80083474-dc34a580-857f-11ea-95cf-7ca9ed8988c3.PNG)
![55 isi table](https://user-images.githubusercontent.com/62319893/80083478-dd65d280-857f-11ea-94a5-4c6452b2fa5c.PNG)
![56 primary](https://user-images.githubusercontent.com/62319893/80083486-df2f9600-857f-11ea-84a9-5e46a74bf4d4.PNG)
![57 jadi primary](https://user-images.githubusercontent.com/62319893/80083488-e060c300-857f-11ea-8159-3f97b618d5fa.PNG)

2.	Membuat data sample dengan mengeksekusi kode sql seperti pada gambar dibawah ini,
![58 data base hasanuddin](https://user-images.githubusercontent.com/62319893/80083495-e191f000-857f-11ea-871f-0e273c8dd5e5.PNG)
![59 id nullllll](https://user-images.githubusercontent.com/62319893/80083499-e35bb380-857f-11ea-8fed-2ea4072c6903.PNG)

3.	Menyediakan data pada API Codeigniter agar API dapat  membaca data yang tersimpan dalam Mysql dengan membuka file application/confiq/database.php  dan isikan buku-alamat pada atribut database
![60 data base php](https://user-images.githubusercontent.com/62319893/80083505-e48ce080-857f-11ea-8891-40df57164212.PNG)

4.	Membuka file application/controllers/Api.php 
![61 controller](https://user-images.githubusercontent.com/62319893/80083508-e5be0d80-857f-11ea-9c88-d7ebd4af01c2.PNG)

L.	**Menampilkan Data Pada Apliasi Angular**
1.	Update file api.service.ts seperti gambar dibawah ini
![62 app service ts](https://user-images.githubusercontent.com/62319893/80083512-e787d100-857f-11ea-9901-37c2bddf6a0a.PNG)

2.	Update file app.component.ts
![63 component ts gnti get dta](https://user-images.githubusercontent.com/62319893/80083518-e8b8fe00-857f-11ea-989e-adafdfe98337.PNG)

3.	Jalankan aplikasi Angular untuk memeriksa apakah data alamat yang disediakan oleh API Condeigniter sudah tersedia dengan memriksa Network pada Browser. Pada tahap ini mengalami error dikarenakan belum mengisi buku-alamat pada database
![64 error network](https://user-images.githubusercontent.com/62319893/80083527-ea82c180-857f-11ea-89a1-12ac6fa9ccfa.PNG)
![65 nambah buku-alamat](https://user-images.githubusercontent.com/62319893/80083535-eb1b5800-857f-11ea-83d3-cce5d8d032b7.PNG)

4.	Kemudian error kembali dikarenakan salah ketik  tanda buku-alamat
![66 errorr](https://user-images.githubusercontent.com/62319893/80083540-ec4c8500-857f-11ea-9ca9-d1ebf6b073fa.PNG)
![67 erro lg](https://user-images.githubusercontent.com/62319893/80083546-ee164880-857f-11ea-8886-a1d90e0263be.PNG)
![68 gara kura tanda buku alamat](https://user-images.githubusercontent.com/62319893/80083551-ef477580-857f-11ea-80d2-8ef3938d0adb.PNG)

5.	ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output
![69 yeyayyyy buku alamat aman](https://user-images.githubusercontent.com/62319893/80083556-f078a280-857f-11ea-812d-f54e1f1e0de6.PNG)

6.	Update file app.component.html  seperti gambar dibawah ini
![70 mat liene item](https://user-images.githubusercontent.com/62319893/80083563-f2dafc80-857f-11ea-8bfd-5ae82972ae2a.PNG)

7.	ketik >> ng serve untuk menjalan kan aplikasi >> buka localhost:4200 untuk melihat output
![71 hasanuddin uye](https://user-images.githubusercontent.com/62319893/80083566-f4a4c000-857f-11ea-8a37-44ad22fd94e8.PNG)

M.	**Menambahkan Data Baru**
1.	Masukkan kode pada file api.service.ts seperti gambar dibawah ini;
![72 menambah data baru aapp service tss](https://user-images.githubusercontent.com/62319893/80083573-f66e8380-857f-11ea-9d7d-2c54e115b882.PNG)

2.	Edit kode pada file tambah-alamat.component.ts seperti gambar dibawah ini;
![73 ubah data component ts](https://user-images.githubusercontent.com/62319893/80083589-f9697400-857f-11ea-8e1c-05a5462ea5ef.PNG)

3.	Edir kode pada file tambah-alamat.component.html seperti gambar dibawah ini;
![74 component html nya](https://user-images.githubusercontent.com/62319893/80083592-fa020a80-857f-11ea-81c5-d64492bc210d.PNG)

4.	Kemudian tambahkan Form pada app.module.ts seperti gambar dibawah ini;
![75 form module ts](https://user-images.githubusercontent.com/62319893/80083596-fb333780-857f-11ea-8be7-86fbb39de7f9.PNG)

N.	**Membuat List Daftar Alamat Otomatis Diperbarui**
1.	Update data pada file app.component.ts seperti pada gambar dibawah ini;
![76 nambah get data](https://user-images.githubusercontent.com/62319893/80083599-fcfcfb00-857f-11ea-8452-75e3f1e49a25.PNG)

O.	**Menampilkan Data**
1.	Menyesuaikan trigger pada tombol yang membuka dialog detail pada file app.component.html  seperti pada gambar dibawah ini;
![77 click edit alamat](https://user-images.githubusercontent.com/62319893/80083604-fec6be80-857f-11ea-9063-077d70449829.PNG)

2.	Update kode pada file app.component.ts  seperti pada gambar dibawah ini;
![78 data item](https://user-images.githubusercontent.com/62319893/80083612-00908200-8580-11ea-8bc0-c65c871af3a7.PNG)

3.	Update kode pada file detail-alamat.component.ts seperti pada gambar dibawah ini;
![79 detail alamat](https://user-images.githubusercontent.com/62319893/80083619-01c1af00-8580-11ea-998d-2cbb3a5380e6.PNG)

4.	Update kode pada file  detai-alamat.component.html  seperti pada gambar dibawah ini;
![80 data item alamat kota porpinsisss](https://user-images.githubusercontent.com/62319893/80083620-02f2dc00-8580-11ea-9dc3-fdcf35ba600c.PNG)

P.	**Memperbarui Data**
1.	Pastikan tombol edit data sudh memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item))
![77 click edit alamat](https://user-images.githubusercontent.com/62319893/80083604-fec6be80-857f-11ea-9063-077d70449829.PNG)

2.	Update kode pada  app.component.ts seperti pada gambar dibawah ini;
![81 app component data data](https://user-images.githubusercontent.com/62319893/80083628-05553600-8580-11ea-95a2-68c0192b4f7d.PNG)

3.	Update file  taambah-alamat.component.ts seperti pada gambar dibawah ini;
![82 tambah alamat component ts  daata any](https://user-images.githubusercontent.com/62319893/80083632-06866300-8580-11ea-992d-8b1178e6fcd6.PNG)

4.	Memodifikasi file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada dengan menyesuaikann kode pada  app.component.ts  seperti dibahwah ini;
![83 data null](https://user-images.githubusercontent.com/62319893/80083634-07b79000-8580-11ea-98a9-8b40f4e41175.PNG)

Q.	**Menghapus Data**
1.	Memodifikasi file  app.component.ts seperti gambar dibawah ini;
2.	Memastikan perintah hapus pada tombol sudh dilengkapi parameter id data
![84 dialog konfirmasi](https://user-images.githubusercontent.com/62319893/80083638-08e8bd00-8580-11ea-9dd0-adb7cf0ab0be.PNG)

3.	Pada saat menjalankan angular terdpat error pada app.component.ts pada line 69 dikarekan kelebihan tanda
![85 error karna tanda](https://user-images.githubusercontent.com/62319893/80083646-0ab28080-8580-11ea-88b6-5401a1c4fbde.PNG)

4.	Kemudian saat di jalankan lagi terdapat error pada tambah-alamatt.component.ts  dikarenakan pada import belum dimasukkan Inject , error pada app.component.ts  karena pada Konfirmasi hapus belum diberi id
![86 onniitititigfdjd](https://user-images.githubusercontent.com/62319893/80083647-0be3ad80-8580-11ea-8756-48009000018d.PNG)

5.	Lalu error kembali pada  tambah-alamat.component.ts  pada line 13, 21 dikarenakan duplicate ng0nInit(){}
![87 error duplicate ngoinit](https://user-images.githubusercontent.com/62319893/80083649-0d14da80-8580-11ea-9c29-80a2cf7e6284.PNG)

6.	Ketika dijalankan kembali error kembali pada app.component.ts  dikarenkn kurang tulisan item pada KonfirmasiHapus
![89 error pada component ts kurang item pada konfirmasi hapus](https://user-images.githubusercontent.com/62319893/80083656-0f773480-8580-11ea-93c8-3954bae1611c.PNG)

7.	Kemudian ketika dijalan kan kembali dapat berjalan Compiled Successfully

 
R.	**Mendistribusikan Aplikasi ke Website**
1.	Dengan menjalankan perintah ng build –base-href ./ pada CMD
![91 ng build](https://user-images.githubusercontent.com/62319893/80083664-11d98e80-8580-11ea-950d-8e54ccedbe20.PNG)

2.	Kemudian file yang dihasilkan yaitu dist,  isi dari file tersebut adalah buku-alamat.
![93 dist](https://user-images.githubusercontent.com/62319893/80083671-13a35200-8580-11ea-92ef-d6ce28602c88.PNG)

3.	Pindahkan file buku-alamat pada htdocs
![94 bukujjfdfd](https://user-images.githubusercontent.com/62319893/80083674-14d47f00-8580-11ea-91a8-79830069ff75.PNG)

4.	Aplikasi buku-alamat dapat dijalankan di browser dengan alamat localhost/buku-alamat
![95 output](https://user-images.githubusercontent.com/62319893/80083684-1736d900-8580-11ea-8f80-7fb713f51b18.PNG)

S.	**Upload File Ke Github**
1.	Jalankan perintah >> git init >> git status untuk mengetahui status, karena sebelumnya saya sudah add file buku-alamat ke gitbash jadi saat saya ingin me-gitbash file buku-alamat yang sama terjadi reintializing 
2.	Kemudian saya menjalan kan perintah>> git pull origin master dengan menghasilkan pemberitahuan bahwa file yang tergabung idak terkait pada history
3.	Lalu saya git pull origin master –allow-unrelated-histories agar file tersebut dapat terbaca pada history 
![96 git hub nya reintal](https://user-images.githubusercontent.com/62319893/80083690-18680600-8580-11ea-9009-85b532d8c47f.PNG)

4.	Lalu saya menjalankan perintah git status untuk mengetahui file sudah commited atau tidak, dan ada beberapa file belum commited kemudian saya menjalankan perintah git add . untuk memasukkan semua file
![97 git status nya](https://user-images.githubusercontent.com/62319893/80083692-19993300-8580-11ea-85b5-aa429c4edef9.PNG)

5.	Kemudian git commit -m “first commit” >> git remote add origin (link gihutb) >>git remote >> git remote rename origin github (sya menjalan kan perinth ini karena melalui link Https tidak bisa jadi saya menggunkan link SSH >> git remote add github (link github ) >> git push -u github master.

![98 akhir](https://user-images.githubusercontent.com/62319893/80083697-1a31c980-8580-11ea-8e4a-5ad22febf3ae.PNG)
![95 output upload git hub](https://user-images.githubusercontent.com/62319893/80083680-169e4280-8580-11ea-9b88-19a6217cef56.PNG)




