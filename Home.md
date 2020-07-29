Project uas ini menggunakan angular dan ci yang di integrasikan.
Membuat aplikasi buku tamu hotels


Langkah dalam pembuatan buku tamu hotels : 

1. Membuat component login dan buku
Komponen yang kita buat ini digunakan sebagai halaman utama aplikasi, untuk membuatnya masuk ke folder project, kemudian ketikkan perintah berikut:

ng g c login
ng g c buku


![image](https://user-images.githubusercontent.com/62319231/88700906-7da93580-d133-11ea-94af-4f873d2fede9.png)



2. Menginstall material desain
Untuk membuat tampilan dari aplikasi, disini saya menggunakan material desain dari google. Untuk menggunakannya kita perlu menginstallnya dulu dengan perintah berikut.

ng add @angular/material
Kemudian buat folder material di dalam folder app, lalu di folder material tersebut kita buat sebuah file dengan nama material.ts untuk memasukkan beberapa komponen material angular, sesuaikan menjadi seperti ini.


![image](https://user-images.githubusercontent.com/62319231/88701074-bea14a00-d133-11ea-94d0-e6c0b89f84ca.png)



Kemudian buka app.module.ts dan tambahkan module material desain yang sudah kita buat.



![image](https://user-images.githubusercontent.com/62319231/88701206-e85a7100-d133-11ea-898b-7c5c6c23627d.png)


Selengkapnya tentang material desain angular bisa dibaca di dokumentasi resminya https://material.angular.io/

3. Mengatur routing
Untuk memudahkan navigasi antar halaman maka kita perlu untuk mengatur routingnya.

Buka app-routing.module.ts kemudian import LoginComponent dan bukuComponent lalu tambahkan objek route di dalam Routes sehingga menjadi seperti ini.


![image](https://user-images.githubusercontent.com/62319231/88701327-1049d480-d134-11ea-94d9-4f073485e0ba.png)


Jadi ketika path nya kosong misal localhost, maka akan redirect otomatis ke localhost/login.

4. Membuat desain UI halaman utama
Nah, dibagian ini saya akan membuat desain tampilan untuk halaman utama, login, dan juga buku.

Pertama buka app.component.html hapus semua kode yang ada kemudian tambahkan sebuah toolbar.


![image](https://user-images.githubusercontent.com/62319231/88701428-353e4780-d134-11ea-9098-bea10fc7610e.png)



Lanjut ke file login.component.html kita akan membuat tampilan form login sederhana, kodenya adalah berikut.


![image](https://user-images.githubusercontent.com/62319231/88701551-5737ca00-d134-11ea-840f-a898d23fe68d.png)



Jangan lupa tambahkan css pada login.component.css dengan kode css berikut.


![image](https://user-images.githubusercontent.com/62319231/88701606-69b20380-d134-11ea-9dcd-24ff129a4d0c.png)





Selanjutnya buka file login.component.ts disini kita akan menambahkan data dan fungsi untuk login ke aplikasi buku, ini kita buat sementara saja sebelum nantinya kita masuk ke bagain backend dan database, oke sesuaikan kodenya seperti ini.

Sekarang tampilan halaman login menjadi seperti ini.


![image](https://user-images.githubusercontent.com/62319231/88701774-ae3d9f00-d134-11ea-9565-05123688df0d.png)



Kemudian kita lanjut mengatur tampilan halaman buku, buka buku.component.html kemudian tambahkan kode html berikut.


![image](https://user-images.githubusercontent.com/62319231/88701846-c7465000-d134-11ea-9f0d-b98642e08e49.png)


Jangan lupa tambahkan css pada buku.component.css


![image](https://user-images.githubusercontent.com/62319231/88701936-da592000-d134-11ea-8ced-b95823c24518.png)


Selanjutnya kita akan membuat dialog untuk menambahkan data / buku tamu. Saya menggunakan komponen dialog material desain.

Sebelumnya buat dulu komponen baru untuk tambah data, ketikka perintah berikut.

ng g c tambah-data
Setelah terbentuk filenya, buka tambah-data.component.html dan tambahkan kode berikut untuk mengatur tampilannya.


![image](https://user-images.githubusercontent.com/62319231/88809558-7ab74f00-d1de-11ea-932b-2d27e5b61af2.png)


Fungsi buatKegiatan() berfungsi untuk menampilkan dialog tambah-data yang sudah kita buat, sehingga tampilannya menjadi seperti ini.


![image](https://user-images.githubusercontent.com/62319231/88809660-96225a00-d1de-11ea-932c-b26c9c636b61.png)


selanjutnya membuat back end (codeigniter 4)
Pada bagian yang kedua ini saya akan membuat bagian back end dari aplikasi yang akan memuat CRUD. Saya akan menggunakan codeigniter 4 sebagai back end. 

5. Install codeigniter 4
Pertama download dulu coigniter 4 di https://codeigniter.com/download

Kemudian extract hasil download tersebut dan ganti nama foldernya menjadi restApi

Silahkan buka project rest api tersebut ke dalam kode editor kalian. Untuk menjalankan project codeigniter, masuk dulu ke folder projectnya lalu klik kanan open terminal or cmd dan ketikkan perintah php spark serve

Jangan lupa untuk mengganti CI_ENVIRONMENT = production menjadi CI_ENVIRONMENT = development pada file .env (jika namanya env ubah menjadi .env)


6. Koneksi ke database
Sebelumnya silahkan buat databasenya terlebih dahulu, disini saya membuat database dengan nama restapilalu di dalamnya saya buat sebuah tabel dengan nama buku yang memiliki 4 kolom(id[auto increment], nama, alamat, no_kamar) jangan lupa juga untuk isi datanya.


![image](https://user-images.githubusercontent.com/62319231/88702407-771bbd80-d135-11ea-974e-247677919119.png)


Kemudian buka file .env dan cari bagian database lalu uncomment dan sesuaikan menjadi seperti ini.

7. Membuat Model
Pada folder Models silahkan buat file baru dengan nama Mbuku.php kemudian isi dengan kode berikut.


![image](https://user-images.githubusercontent.com/62319231/88702747-ee515180-d135-11ea-9b58-1e7e7252aa32.png)


Fungsi getbuku akan kita gunakan untuk mengambil data di dalam tabel, jika id nya kosong maka semua data akan ditampilkan, namun jika id nya ada maka akan ditampilkan data berdasarkan id.

8. Membuat controller
Pada folder Controllers buat sebuah file dengan nama buku.php yang akan kita jadikan sebagai controllernya. Setelah itu sesuaikan kodenya menjadi seperti berikut.


![image](https://user-images.githubusercontent.com/62319231/88702786-01642180-d136-11ea-915d-9ffbf497cbec.png)


Disini kita menggunakan ResourceController sebagai parent dari controller yang memuat berbagai macam fungsi seperti edit, delete, dll. yang akan mempermudah kita dalam membuat CRUD.


9. Mengatur resources buku
Buka file Routes.php kemdudian tambahkan kode berikut ini dibawah $routes->get('/', 'Home::index'); sehingga menjadi seperti berikut.


![image](https://user-images.githubusercontent.com/62319231/88702870-28225800-d136-11ea-9980-08f50ccaa14b.png)


Kode diatas berfungsi untuk menangani resource controller.

10. Membuat fungsi tambah data
Buka file mbuku.php dan tambahkan fungsi berikut ini.


![image](https://user-images.githubusercontent.com/62319231/88702975-53a54280-d136-11ea-9201-43f265e1fddf.png)


Fungsi insertData berfungsi untuk melakukan insert/menambah data ke dalam database.

11. Menambahkan fungsi show dan edit
Masih di controller buku.php tambahkan kode berikut.


![image](https://user-images.githubusercontent.com/62319231/88703166-91a26680-d136-11ea-9787-f127b9a4917d.png)



Kode diatas bergungsi untuk manampilkan detail dari data berdasarkan id.

12. Menambah fungsi update
Buka file model mbuku.php kemudian tambahkan fungsi updatebuku untuk melakukan update pada data.

Kemudian bukan file buku.php dan tambahkan fungsi update berikut.


![image](https://user-images.githubusercontent.com/62319231/88703293-b5fe4300-d136-11ea-828b-51bcbb47b912.png)



13. Menambahkan fungsi delete
Terakhir kita tambahkan fungsi untuk menghapus data, buka mbuku.php dan tambahkan fungsi deletebuku berikut.

![Screenshot (278)](https://user-images.githubusercontent.com/62319231/88703426-e514b480-d136-11ea-9f4e-9e4f9b09487a.png)



14. Koneksi ke rest api
Sekarang kita akan coba untuk melakukan koneksi antara angular dengan rest api yang sudah kita buat.

Karena kita masih menggunakan local server, maka perlu disediakan web server lokal dan yang akan kita gunakan adalah xampp. 

Lalu tambahkan module http client ke dalam app.module.ts.

![image](https://user-images.githubusercontent.com/62319231/88703582-12f9f900-d137-11ea-8d0d-bcc9ceff0b6f.png)


Selanjutnya buat api service pada angular dengan perintah berikut.

ng g service api
Maka akan terbentuk dua file yaitu api.service.ts dan api.service.spec.ts. Di dalam file api.service.ts tambahkan dan sesuaikan kodenya sehingga menjadi seperti ini.

![image](https://user-images.githubusercontent.com/62319231/88703647-286f2300-d137-11ea-91b4-d1add3f692c1.png)


![image](https://user-images.githubusercontent.com/62319231/88703681-36bd3f00-d137-11ea-9ad8-800510355ea9.png)


apiUrl merupakan base url dari rest api yang sudah kita buat yang di dalamnya bisa mengakses fungsi CRUD, sedangkan fungsi baca() merupakan sebuah fungsi yang akan kita gunakan untuk membaca data dari api.

Kemudian buka file buku.component.ts dan tambah dan sesauikan kodenya menjadi seperti ini.


![image](https://user-images.githubusercontent.com/62319231/88703729-4e94c300-d137-11ea-9063-f7efbf8eab4b.png)



fungsi getData() kita gunakan untuk mengambil atau membaca data dari api ke aplikasi angular yang kita buat.

15. Menampilkan data ke user interface
Setelah front end dan backend berhasil kita integrasikan, sekarang kita tinggal menampilkan datanya ke dalam user interface yang sudah kita buat.

Buka file buku.component.html dan sesuaikan kode yang ada menjadi seperti berikut.


![image](https://user-images.githubusercontent.com/62319231/88703996-a7fcf200-d137-11ea-9341-d311d3060e17.png)



16. Membuat fungsi insert data
Buka file api.service.ts kemudian tambahkan fungsi simpan() dengan method http post untuk membuat data baru, sehingga fungsinya seperti berikut.

  }
Fungsi diatas akan memanggil method create yang sudah dibuat pada codeigniter 4 karena menggunakan ResourceController sebagai parent dari controller dalam pembuatan rest. Ada juga method show, edit, dan delete.

Lalu buka `tambah-data.component.ts dan sesuaikan kodenya menjadi seperti berikut.


![image](https://user-images.githubusercontent.com/62319231/88704042-bea34900-d137-11ea-88bb-a4a70c38b510.png)



17. Membuat fungsi edit data
Buka kembali file api.service.ts dan tambahkan fungsi ubah seperti berikut.


![image](https://user-images.githubusercontent.com/62319231/88704146-e4305280-d137-11ea-9626-6be374ecfe0a.png)


18. Penutup
kita sudah menyelesaikan project membuat aplikasi menggunakan angular sebagai front end dan codeigniter 4 sebagai back end. 

Untuk hasilnya seperti berikut.

Halaman login :


![image](https://user-images.githubusercontent.com/62319231/88704340-25286700-d138-11ea-96a7-6fa7a6ca6619.png)


Ketika login berhasil masuk ke halaman buku yang membuat CRUD :

![image](https://user-images.githubusercontent.com/62319231/88810326-6e7fc180-d1df-11ea-9079-57b847c87c4b.png)


ketika akan menambahkan dftr tamu : 

![image](https://user-images.githubusercontent.com/62319231/88810443-89523600-d1df-11ea-85c4-f35533009dc7.png)


NOTE : 

untuk integrasi angular dan ci sudah sesuai dengan modul dan materi yang di telah sampaikan. tetapi terdapat masalah dalam pengecekan integrasi seperti gambar di bawah. 

![image](https://user-images.githubusercontent.com/62319231/88810777-ffef3380-d1df-11ea-99c2-95f055306fef.png)


tetapi ketika saya mencoba di  leptop yang berbeda hasil nya berjalan dan sesuai.
seperti contoh gambar d bawah ini.


![akmal](https://user-images.githubusercontent.com/62319231/88810988-3927a380-d1e0-11ea-8d9f-8b869fdc5da9.jpeg)

Mungkin bisa di koreksi kembali salah tepat nya dimana.
Mohon maaf apabila proses pengerjaan dan penyampian masih belum sempurna dan kurang tepat waktu di karenakan jaringan dan proses pengerjaan nya.

Terima kasih 💯 

