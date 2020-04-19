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

![55555555](https://user-images.githubusercontent.com/62317116/79673536-bbc5bd80-8204-11ea-967c-f612cadaed6d.JPG)

Kemudian menambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts.

![6666](https://user-images.githubusercontent.com/62317116/79673642-a43b0480-8205-11ea-8a7c-5a7fbc0eecd5.JPG)

Kemudian memanggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

![777](https://user-images.githubusercontent.com/62317116/79673688-1e6b8900-8206-11ea-9453-1baabb4d0fb5.JPG)

9. Selanjutnya yaitu membuat dialog konfirmasi hapus data.

![888](https://user-images.githubusercontent.com/62317116/79673831-68a13a00-8207-11ea-8575-418e6f842f3d.JPG)

Langkah pertama yaitu  membuat komponen dialog-konfirmasi menggunakan perintah  ng g c dialog-konfirmasi, setelah itu menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog

![aa](https://user-images.githubusercontent.com/62317116/79673887-0bf24f00-8208-11ea-9966-1209c5335d3c.JPG)

![bb](https://user-images.githubusercontent.com/62317116/79673893-1b719800-8208-11ea-8f58-5722bd7b7a4f.JPG)

Kemudian menambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.

![ccc](https://user-images.githubusercontent.com/62317116/79673983-fd586780-8208-11ea-873a-a8345f203243.JPG)

Kemudian menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

![ddd](https://user-images.githubusercontent.com/62317116/79674017-5de7a480-8209-11ea-8511-f437b82f12ef.JPG)

10. Kemudian mengunduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3, kemudian mengekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Setelah itu mengbbah nama folder menjadi rest-api.

![eee](https://user-images.githubusercontent.com/62317116/79674096-3a712980-820a-11ea-9288-19a63e9163c1.JPG)

Kemudian memasang modul HTTP pada app.module.ts

![fff](https://user-images.githubusercontent.com/62317116/79674174-b8353500-820a-11ea-8a7b-9239139c5c94.JPG)

Berikutnya adalah membuat api.service.ts dengan menjalankan perintah ng g service api, setelah itu  membuat fungsi pada api.service.ts

![ggg](https://user-images.githubusercontent.com/62317116/79674221-24b03400-820b-11ea-9b1b-7cb21fe574de.JPG)

Setelah itu, memanggil data pada server melalui komponen app.component.ts

![123](https://user-images.githubusercontent.com/62317116/79674270-91c3c980-820b-11ea-8c7b-b952efa6d070.JPG)

![1234](https://user-images.githubusercontent.com/62317116/79674274-9d16f500-820b-11ea-951a-4aa3bb7dedad.JPG)

11. Selanjutnya yaitu Menampilkan Data Server.Langkah pertama yaitu Membuat Mysql database.

![hhh](https://user-images.githubusercontent.com/62317116/79674384-def46b00-820c-11ea-81b1-2412e32f1006.JPG)

Kemudian menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter.

![iii](https://user-images.githubusercontent.com/62317116/79674431-68a43880-820d-11ea-9aba-4e6f11df8b5f.JPG)

12. Selanjutnya yaitu Menampilkan Data pada Aplikasi Angular, langkah pertama yaitu mengupdate file api.service.ts

![jjj](https://user-images.githubusercontent.com/62317116/79674513-19aad300-820e-11ea-9f7f-9bbcd0e4ea8c.JPG)

kemudian mengupdate file app.component.ts.

![kkk](https://user-images.githubusercontent.com/62317116/79674559-73130200-820e-11ea-9f14-f202c914b025.JPG)

kemudian mengupdate file app.component.html

![lll](https://user-images.githubusercontent.com/62317116/79674612-02201a00-820f-11ea-88eb-093727e5fec2.JPG)

![mmm](https://user-images.githubusercontent.com/62317116/79674631-2ed43180-820f-11ea-9862-f079c3d81458.JPG)

13. Selanjutnya yaitu Menambahkan Data Baru. Langkah pertama yaitu menyesuaikan kode pada file file api.service.ts.

![ooo](https://user-images.githubusercontent.com/62317116/79676308-e6694380-820f-11ea-84cd-6c830edd1248.JPG)

kemudian menyesuaikan kode pada file tambah-alamat.component.ts.

![ppp](https://user-images.githubusercontent.com/62317116/79676439-698a9980-8210-11ea-9688-10559a543381.JPG)

kemudian menyesuaikan file tambah-alamat.component.html

![qqq](https://user-images.githubusercontent.com/62317116/79676464-c1290500-8210-11ea-9c2a-55d550f9f63a.JPG)

kemudian menambahkan modul Form pada app.module.ts

![rrr](https://user-images.githubusercontent.com/62317116/79676511-37c60280-8211-11ea-977e-8ea7075f9f6d.JPG)

kemudian menyesuaikan kode pada file app.component.ts

![vvv](https://user-images.githubusercontent.com/62317116/79676551-896e8d00-8211-11ea-88c7-f9e198bba934.JPG)

14. Selanjutnya yaitu menampilkan data, langkah pertama yaitu menyesuaikan trigger pada tombol yang membuka dialog detail data pada file app.component.html.

![www](https://user-images.githubusercontent.com/62317116/79676596-d7839080-8211-11ea-8388-bf83457e571e.JPG)

selanjutnya menyesuaikan kode pada file app.component.ts 

![aa](https://user-images.githubusercontent.com/62317116/79676618-0f8ad380-8212-11ea-9d78-280177384021.JPG)

selanjutnya menyesuaikan kode pada file detail-alamat.component.ts

![bb](https://user-images.githubusercontent.com/62317116/79676648-62fd2180-8212-11ea-8edc-251d97ff03c1.JPG)

selanjutnya menyesuaikan kode pada file detail-alamat.component.html

![ccc](https://user-images.githubusercontent.com/62317116/79676679-b8393300-8212-11ea-9a14-5997e6ad56eb.JPG)

15. Selanjutnya yaitu memperbarui data, langkah pertama yaitu memastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item) pada file app.component.html

![ddd](https://user-images.githubusercontent.com/62317116/79676720-16661600-8213-11ea-9d06-11cf05f24f11.JPG)

selanjutnya menyesuaikan kode pada app.component.ts

![eee](https://user-images.githubusercontent.com/62317116/79676730-3dbce300-8213-11ea-8f4a-9798f5894354.JPG)

selanjutnya menyesuaikan pada file tambah-alamat.component.ts

![fff](https://user-images.githubusercontent.com/62317116/79676761-870d3280-8213-11ea-9fcc-92288499eecb.JPG)

selanjutnya menyesuaikan kode pada file app.component.ts

![ggg](https://user-images.githubusercontent.com/62317116/79676781-b754d100-8213-11ea-8116-da94ac9ec45d.JPG)

16. Selanjutnya yaitu menghapus data, langkah pertama yaitu melakukan modifikasi pada app.component.ts.

![hhh](https://user-images.githubusercontent.com/62317116/79676800-e2d7bb80-8213-11ea-9425-43eb33341f38.JPG)

selanjutnya memastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.

![iii](https://user-images.githubusercontent.com/62317116/79676815-16b2e100-8214-11ea-996e-946ee16b6b2e.JPG)

17. Tahap terakhir yaitu mendistribusikan aplikasi Angular agar dapat dijalankan pada browser dengan menjalankan perintah ng build --base-href ./

![last](https://user-images.githubusercontent.com/62317116/79676832-5aa5e600-8214-11ea-8765-9e77926f34db.JPG).

18. Dan ini hasil akhirnya

![kkk](https://user-images.githubusercontent.com/62317116/79676853-9345bf80-8214-11ea-9345-789c84cdd95e.JPG)















