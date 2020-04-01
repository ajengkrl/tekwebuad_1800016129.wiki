Routing adalah salah satu fitur angular dimana routing ini biasanya digunakan untuk navigasi sebuah web.  Navigasi ini berfungsi untuk berpindah dari page satu ke page yang lain. Berikut cara-caranya :
1. Buka aplikasi command prompt keti ng serve untuk menjalankan perintah angular 1
2. Kita buat file praktikum129.html 2
3. Pada app.component.ts dibagian templateURL diisi dengan file praktikum129.html3
4. Tambahkan Home dan Student pada laman praktikum129 4
5. Kemudian buat laman home pada get bash dengan mengetik _ng generate component pages/home --modul=app.module_  dan pada kali ini saya membuat laman secara automatis jadi untuk laman student juga kita buat dengan perintah _ng generate component pages/home --modul=app.module_ 5,6
6. Pada bagian _app.routing.modules.ts_ tambahkan _path:home_ agar dapat berpindah ke home page 7
7. Agar ketika diklik dapat langsung menuju page yang diinginkann makan kita dapat menambahkan router link pada file praktikum129.html 8
8. Lalu edit pada bagian home.component.html dengan kata "Tampilan untuk laman home" 8 tmppll
9. Kemudian untuk bagian laman student kita tambahkan _path:student_ pada app-routing.module.ts 9 student
10. Pada file praktikum.html tambahkan router link untuk page student 10 linkggh
11. Tambahkan student component pada app.module.ts 10 atudennnntnt
12. Tambahkan _<router-outlet>_ agar dapat berpindah ke page student 10 stsyswork
13. Kemudian kita akan menambakan halaman yaitu halaman teacher dengan mengetik _ng generate component pages/teacer --module=app.module_  11 halamanaahhuj
14. Tambahkan teacher component pada app.module.ts
15. Tambahkan juga path:teacher pada app-routing.module,ts
16. Ubah isi  file teacher.component.html dengan kalimat "Tampilan untuk halaman teacher ..." 12, 12 techer work
17. Tambahkan routerlink dan <router-outlet> teacher pada file praktikum129.html 


