Routing adalah salah satu fitur angular dimana routing ini biasanya digunakan untuk navigasi sebuah web.  Navigasi ini berfungsi untuk berpindah dari page satu ke page yang lain. Berikut cara-caranya :
1. Buka aplikasi command prompt keti ng serve untuk menjalankan perintah angular

![1](https://user-images.githubusercontent.com/62319893/78178805-65c5eb80-748a-11ea-9c40-46843b0a8dc5.PNG) 

2. Kita buat file praktikum129.html 

![2](https://user-images.githubusercontent.com/62319893/78178813-678faf00-748a-11ea-86e5-c54dc7f95e98.PNG)

3. Pada app.component.ts dibagian templateURL diisi dengan file praktikum129.html

![3](https://user-images.githubusercontent.com/62319893/78178816-68284580-748a-11ea-82a3-9e91e96eeedf.PNG)

4. Tambahkan Home dan Student pada laman praktikum129 

![4](https://user-images.githubusercontent.com/62319893/78178820-68c0dc00-748a-11ea-9d28-f97d1d106d27.PNG)

5. Kemudian buat laman home pada get bash dengan mengetik _ng generate component pages/home --modul=app.module_  dan pada kali ini saya membuat laman secara automatis jadi untuk laman student juga kita buat dengan perintah _ng generate component pages/home --modul=app.module_ 

![5](https://user-images.githubusercontent.com/62319893/78178728-4c24a400-748a-11ea-9b79-d304de20a9a2.PNG)
![6](https://user-images.githubusercontent.com/62319893/78178733-4e86fe00-748a-11ea-89ad-3986052b3ff5.PNG)

6. Pada bagian _app.routing.modules.ts_ tambahkan _path:home_ agar dapat berpindah ke home page 

![7](https://user-images.githubusercontent.com/62319893/78178735-4fb82b00-748a-11ea-9082-43cf43d56c23.PNG)

7. Agar ketika diklik dapat langsung menuju page yang diinginkann makan kita dapat menambahkan router link pada file praktikum129.html 

![8 r](https://user-images.githubusercontent.com/62319893/78178739-50e95800-748a-11ea-948f-2018c3a2db67.PNG)
![8 router link home work](https://user-images.githubusercontent.com/62319893/78178743-5181ee80-748a-11ea-834c-a59b45a8e5d2.PNG)

8. Lalu edit pada bagian home.component.html dengan kata "Tampilan untuk laman home" 

![8 tampilan halaman home](https://user-images.githubusercontent.com/62319893/78178747-52b31b80-748a-11ea-8137-dc8f06955cef.PNG)

9. Kemudian untuk bagian laman student kita tambahkan _path:student_ pada app-routing.module.ts 

![9 student routing module](https://user-images.githubusercontent.com/62319893/78178749-53e44880-748a-11ea-815e-ed1039dbcd80.PNG)

10. Pada file praktikum.html tambahkan router link untuk page student 

![10 link work](https://user-images.githubusercontent.com/62319893/78178752-55157580-748a-11ea-852c-3b7bd5c9fce2.PNG)

11. Tambahkan student component pada app.module.ts 

![10 student module](https://user-images.githubusercontent.com/62319893/78178754-5646a280-748a-11ea-8ca7-00ebe2eaf3c3.PNG)

12. Tambahkan router link agar dapat berpindah ke page student 

![10 link work](https://user-images.githubusercontent.com/62319893/78178752-55157580-748a-11ea-852c-3b7bd5c9fce2.PNG)

13. Kemudian kita akan menambakan halaman yaitu halaman teacher dengan mengetik _ng generate component pages/teacer --module=app.module_ 

![11 halaman teacher](https://user-images.githubusercontent.com/62319893/78178761-58106600-748a-11ea-925b-0f6d4bdb8927.PNG)

14. Tambahkan teacher component pada app.module.ts

![12 modul ts import](https://user-images.githubusercontent.com/62319893/78178770-5a72c000-748a-11ea-9b34-be51b0a351ef.PNG)

15. Tambahkan juga path:teacher pada app-routing.module,ts

![12 routing teacher](https://user-images.githubusercontent.com/62319893/78178771-5b0b5680-748a-11ea-8d72-e4bac9faeea3.PNG)

16. Ubah isi  file teacher.component.html dengan kalimat "Tampilan untuk halaman teacher ..."

![12](https://user-images.githubusercontent.com/62319893/78178776-5e064700-748a-11ea-9d46-7918de1e5eb5.PNG)

17. Tambahkan routerlink dan <router-outlet> teacher pada file praktikum129.html 

![12 teacher work](https://user-images.githubusercontent.com/62319893/78178773-5cd51a00-748a-11ea-9985-4ff616372dea.PNG)
 
 **Output Navigasi **

![home](https://user-images.githubusercontent.com/62319893/78178780-5fd00a80-748a-11ea-96f5-8e58c9d49fae.PNG)
![student](https://user-images.githubusercontent.com/62319893/78178783-6068a100-748a-11ea-830f-96fa71e38b4f.PNG)
![teacher](https://user-images.githubusercontent.com/62319893/78178800-63fc2800-748a-11ea-91ed-ab4c440b0815.PNG)

Kemudian Upload semua file ke git hub dengan cara :
1. Gitbash folder tekweb1800016129 lalu ketik perintah git init >> git status >> git commit -m "second commit" >> git remote >> git push github master

![1 bash](https://user-images.githubusercontent.com/62319893/78183671-8003c780-7492-11ea-835a-e0a5ac484858.PNG)
![2 bash](https://user-images.githubusercontent.com/62319893/78183664-7c704080-7492-11ea-99bc-8e53faf24be3.PNG)

2. Akan muncul pada git hub kita seperti dibawah ini:

![3 bash](https://user-images.githubusercontent.com/62319893/78183669-7ed29a80-7492-11ea-84e1-b7c8033aab0e.PNG)
