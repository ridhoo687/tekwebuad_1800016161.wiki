Pertama kita edit dulu file app.component.html seperti pada texteditor berikut Screenshot 
![image](https://user-images.githubusercontent.com/62318150/78165823-17a6ed00-7476-11ea-914b-e70b55b1ba8e.png)
lalu kita ng serve untuk menjalankan sever dan hasilnya seperti dibawah
![image](https://user-images.githubusercontent.com/62318150/78165858-22fa1880-7476-11ea-8c75-d19fd1d25246.png)
setelah itu kita gitbash folder minggu lalu untuk membuat folder baru dengan angular dengan perintah "ng g component pages/home" seperti terminal git dibawah ini.
![image](https://user-images.githubusercontent.com/62318150/78165878-2beaea00-7476-11ea-9aa2-c9eadea02436.png)
lalu pada file app-routing.modules.ts kita import dulu HomeComponent dan kita tambahkan path: 'home' seperti gambar dibawah ini 
![image](https://user-images.githubusercontent.com/62318150/78165924-3c02c980-7476-11ea-94be-15037b23bac9.png)
dan pada app.component.html kita tambahkan routerLink seperti yang saya block pada gambar dibawah
![image](https://user-images.githubusercontent.com/62318150/78165952-44f39b00-7476-11ea-9a91-f23f6b59e273.png)
dan seperti ini lah hasilnya ketika kita buka localhost:4200/home
![image](https://user-images.githubusercontent.com/62318150/78165983-4fae3000-7476-11ea-9aaf-766f57d222a5.png)

selanjutnya coba kita bikin folder student dengan cara manual, pertama kita bikin folder student lalu kita copas isi folder home dan diganti kata depanya dengan student seperti digambar ![image](https://user-images.githubusercontent.com/62318150/78166006-5a68c500-7476-11ea-976e-dc6d16b4202c.png)

setelah itu pada file student.component.ts yang sebelumnya menggunakan kata home kita ganti namanya menjadi student seperti gambar dibawah 
![image](https://user-images.githubusercontent.com/62318150/78166036-6785b400-7476-11ea-86e4-cd231a33fd09.png)

setelah itu pada app-routing.modules.ts kita tambahkan path student seperti ini 
![image](https://user-images.githubusercontent.com/62318150/78166065-70768580-7476-11ea-952a-117cbdb24490.png)

kita tambahkan juga routerlink student pada app.component.html. 
![image](https://user-images.githubusercontent.com/62318150/78166087-78362a00-7476-11ea-81e9-089de3570d63.png)

dan pada app.moduls.ts kita tambahkan deklarasi student dan import file student.

![image](https://user-images.githubusercontent.com/62318150/78166107-7f5d3800-7476-11ea-8d63-7d0c0a468641.png)

dan inilah hasil routingnya. 
![image](https://user-images.githubusercontent.com/62318150/78166134-871cdc80-7476-11ea-921a-1afd9f6d3eb1.png)

selanjutnya kita tambahkan folder teacher dengan metode pembuatan folder menggunakan gitbash dengan perintah seperti berikut 
![image](https://user-images.githubusercontent.com/62318150/78166153-8e43ea80-7476-11ea-85f2-cbceb8899616.png)

dan pada app routing modules kita tambahkan path teacher.
![image](https://user-images.githubusercontent.com/62318150/78166185-96038f00-7476-11ea-8db7-38ea87f4cd5e.png)

pada app.component.html kita tambahkan routerlink teacher
![image](https://user-images.githubusercontent.com/62318150/78166212-9ef46080-7476-11ea-9e6d-83ba2874af7a.png)

pada app.modules.ts kita tambahkan deklarasi TeacherComponent dan Import folder Teacher 
![image](https://user-images.githubusercontent.com/62318150/78166255-addb1300-7476-11ea-864b-a7ef773688d9.png)

dan inilah hasil akhirnya ![image](https://user-images.githubusercontent.com/62318150/78166284-b895a800-7476-11ea-9cf4-ae36fa6cedbd.png)

