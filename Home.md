Pada kali ini saya membuat aplikasi buku alamat yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data. Langkah-langkah nya yaitu sebagai berikut
1. Pertama-tama Persyaratan utama sebelum melakukan instalasi Angular adalah sudah menginstal NodeJS. Jika sudah hal yang harus dilakukan pertama kali yaitu membuat project baru yaitu buku-alamat dengan memasukan perintah ng new buku-alamat.

![1](https://user-images.githubusercontent.com/62317116/79519430-14b71980-807e-11ea-999a-269ac56ef0d0.JPG)

Jika sudah, selanjutnya memasukan perintah ng serve

![2](https://user-images.githubusercontent.com/62317116/79519568-737c9300-807e-11ea-9e54-1a8536146a20.JPG)

selanjutnya masuk ke google dan tulis alamat localhost:4200

![3](https://user-images.githubusercontent.com/62317116/79519646-9f981400-807e-11ea-9243-c7a1aa79e044.JPG)

2. Selanjutnya yaitu mengintegrasikan MD kedalam project Angular dengan memasukkan perintah ng add @angular/material

![4](https://user-images.githubusercontent.com/62317116/79519757-f43b8f00-807e-11ea-853f-475b3d129773.JPG)

3. Selanjutnya yaitu memasukkan modul komponen Material Desain kedalam modul app.module.ts

![5](https://user-images.githubusercontent.com/62317116/79520590-6d3be600-8081-11ea-9200-026b909348c8.JPG)

Setelah itu yaitu memasukkan komponen desain pada app.component.html

![6](https://user-images.githubusercontent.com/62317116/79520721-99effd80-8081-11ea-913d-75802ca03df7.JPG)

4. Selanjutnya yaitu membuat desain UI
  
 ![11111111111](https://user-images.githubusercontent.com/62317116/79522019-c3f6ef00-8084-11ea-8855-2d29f59ad4f2.JPG)

, langkahnya yaitu menambahkan CSS pada file app.component.css

![7](https://user-images.githubusercontent.com/62317116/79520821-e6d3d400-8081-11ea-8b91-d48132decb51.JPG)

Selanjutnya, menambahkan modul komponen Button pada app.module.ts

![8](https://user-images.githubusercontent.com/62317116/79520990-47631100-8082-11ea-8d03-3225fcd734f5.JPG)

Selanjutnya mambahkan button pada app.component.html didalam Toolbar

![9](https://user-images.githubusercontent.com/62317116/79521099-8729f880-8082-11ea-8775-7610a7c3f99b.JPG)

5. Selanjutnya,membuat Card daftar alamat yang digunakan digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button. Langkah pertama yaitu memasukkan komponen Card, List, dan Icon kedalam app.module.ts

![10](https://user-images.githubusercontent.com/62317116/79521376-3797fc80-8083-11ea-80c8-55ddca0a098b.JPG)

Selanjutnya, membuat desain card pada app.component.html

![11](https://user-images.githubusercontent.com/62317116/79521616-cc9af580-8083-11ea-9aef-a7139c9d3e9e.JPG)

Selanjutnya yaitu menambahkan CSS pada app.component.css. 

![12](https://user-images.githubusercontent.com/62317116/79521732-11bf2780-8084-11ea-9d5e-9a47b02a7af8.JPG)

6. Selanjutnya, membuat list menu

![2222222](https://user-images.githubusercontent.com/62317116/79522241-62835000-8085-11ea-8c14-669067328fd9.JPG)

Langkahnya yang pertama yaitu menambahkan kode pada app.module.ts

![1](https://user-images.githubusercontent.com/62317116/79522613-5a77e000-8086-11ea-8fb5-f2bf2bb13f54.JPG)

![2](https://user-images.githubusercontent.com/62317116/79522626-5fd52a80-8086-11ea-9482-e9e0a004ed58.JPG)

Menambahkan kode pada app.component.html

![4](https://user-images.githubusercontent.com/62317116/79523158-b727ca80-8087-11ea-9a81-7c43e6b43543.JPG)

7. Selanjutnya yaitu membuat dialog penambahan alamat.

![33333333](https://user-images.githubusercontent.com/62317116/79522927-2bae3980-8087-11ea-98f4-cc107fcf1c3c.JPG)

Langkah yang pertama yaitu menambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts

![5](https://user-images.githubusercontent.com/62317116/79523351-28677d80-8088-11ea-9580-688fab50372d.JPG)

![6](https://user-images.githubusercontent.com/62317116/79523396-39b08a00-8088-11ea-9baf-c021c88cd8c6.JPG)

Selanjutnya yaitu membuat component baru untuk membuat desain dialog. Melalui terminal dengan memasukan perintah ng generate component tambah-alamat

![7](https://user-images.githubusercontent.com/62317116/79523610-cd825600-8088-11ea-8c74-d283bc15eadc.JPG)

Selanjutnya yaitu membuat desain HTML untuk menambahkan alamat baru Pada file tambah-alamat/tambah-alamat.component.html 

![17](https://user-images.githubusercontent.com/62317116/79523849-42559000-8089-11ea-8e26-a2b976f580b8.JPG)

Selanjutnya yaitu menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.

![18](https://user-images.githubusercontent.com/62317116/79523931-79c43c80-8089-11ea-9b4d-df1ead6a1160.JPG)

Selanjutnya menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat

![19](https://user-images.githubusercontent.com/62317116/79524111-dde70080-8089-11ea-9882-350578fbb8f1.JPG)

8. Selanjutnya yaitu membuat dialog detail alamat yang digunakan untuk menampilkan data alamat secara detail.

![444444](https://user-images.githubusercontent.com/62317116/79524550-0ae7e300-808b-11ea-886c-0dfc17e65ab4.JPG)

Langkah yang pertama yaitu Buatlah komponen baru dengan menuliskan perintah ng generate component detail-alamat pada terminal serta menambahkan kode HTML pada detail-alamat.component.html








