project kali ini menggunakan angular dan ci yang di integrasikan.

Langkah dalam pembuatan list tamu hotels : 

1. Membuat component login dan buku
Komponen yang kita buat ini digunakan sebagai halaman utama aplikasi, untuk membuatnya masuk ke folder project, kemudian ketikkan perintah berikut:

ng g c login
ng g c buku




2. Menginstall material desain
Untuk membuat tampilan dari aplikasi, disini saya menggunakan material desain dari google. Untuk menggunakannya kita perlu menginstallnya dulu dengan perintah berikut.

ng add @angular/material
Kemudian buat folder material di dalam folder app, lalu di folder material tersebut kita buat sebuah file dengan nama material.ts untuk memasukkan beberapa komponen material angular, sesuaikan menjadi seperti ini.

Kemudian buka app.module.ts dan tambahkan module material desain yang sudah kita buat.

...
...

Selengkapnya tentang material desain angular bisa dibaca di dokumentasi resminya https://material.angular.io/

3. Mengatur routing
Untuk memudahkan navigasi antar halaman maka kita perlu untuk mengatur routingnya.

Buka app-routing.module.ts kemudian import LoginComponent dan bukuComponent lalu tambahkan objek route di dalam Routes sehingga menjadi seperti ini.

Jadi ketika path nya kosong misal localhost, maka akan redirect otomatis ke localhost/login.

4. Membuat desain UI halaman utama
Nah, dibagian ini saya akan membuat desain tampilan untuk halaman utama, login, dan juga buku.

Pertama buka app.component.html hapus semua kode yang ada kemudian tambahkan sebuah toolbar.


router-outlet kita gunakan untuk menampung atau menampilkan halaman yang sudah kita routing.


Lanjut ke file login.component.html kita akan membuat tampilan form login sederhana, kodenya adalah berikut.


Jangan lupa tambahkan css pada login.component.css dengan kode css berikut.


Oiya, penting jangan lupa untuk menambahkan form module ke dalam app.module.ts supaya bisa memproses inputan pada form.


Selanjutnya buka file login.component.ts disini kita akan menambahkan data dan fungsi untuk login ke aplikasi buku, ini kita buat sementara saja sebelum nantinya kita masuk ke bagain backend dan database, oke sesuaikan kodenya seperti ini.

Sekarang tampilan halaman login menjadi seperti ini.


Kemudian kita lanjut mengatur tampilan halaman buku, buka buku.component.html kemudian tambahkan kode html berikut.

Jangan lupa tambahkan css pada todo.component.css

Selanjutnya kita akan membuat dialog untuk menambahkan data / kegiatan. Saya menggunakan komponen dialog material desain.

Sebelumnya buat dulu komponen baru untuk tambah data, ketikka perintah berikut.

ng g c tambah-data
Setelah terbentuk filenya, buka tambah-data.component.html dan tambahkan kode berikut untuk mengatur tampilannya.

Fungsi buatKegiatan() berfungsi untuk menampilkan dialog tambah-data yang sudah kita buat, sehingga tampilannya menjadi seperti ini.

buku

selanjutnya membuat back end (codeigniter 4)
Pada bagian yang kedua ini saya akan membuat bagian back end dari aplikasi yang akan memuat CRUD. Saya akan menggunakan codeigniter 4 sebagai back end. 

5. Install codeigniter 4
Pertama download dulu coigniter 4 di https://codeigniter.com/download

Kemudian extract hasil download tersebut dan ganti nama foldernya menjadi restApi

Silahkan buka project rest api tersebut ke dalam kode editor favorit kalian. Untuk menjalankan project codeigniter, masuk dulu ke folder projectnya lalu klik kanan open terminal or cmd dan ketikkan perintah php spark serve

Jangan lupa untuk mengganti CI_ENVIRONMENT = production menjadi CI_ENVIRONMENT = development pada file .env (jika namanya env ubah menjadi .env)


6. Koneksi ke database
Sebelumnya silahkan buat databasenya terlebih dahulu, disini saya membuat database dengan nama restapilalu di dalamnya saya buat sebuah tabel dengan nama buku yang memiliki 4 kolom(id[auto increment], nama, alamat, no_kamar) jangan lupa juga untuk isi datanya.

buku

Kemudian buka file .env dan cari bagian database lalu uncomment dan sesuaikan menjadi seperti ini.

7. Membuat Model
Pada folder Models silahkan buat file baru dengan nama Mbuku.php kemudian isi dengan kode berikut.

Fungsi getbuku akan kita gunakan untuk mengambil data di dalam tabel, jika id nya kosong maka semua data akan ditampilkan, namun jika id nya ada maka akan ditampilkan data berdasarkan id.

8. Membuat controller
Pada folder Controllers buat sebuah file dengan nama buku.php yang akan kita jadikan sebagai controllernya. Setelah itu sesuaikan kodenya menjadi seperti berikut.


Disini kita menggunakan ResourceController sebagai parent dari controller yang memuat berbagai macam fungsi seperti edit, delete, dll. yang akan mempermudah kita dalam membuat CRUD.

Kemudian variabel $format bertugas untuk mengatur format data yang ditampilkan dalam hal ini adalaj JSON. Saya juga membuat objek $mbuku agar bisa mengakses fungsi yang ada di dalam model mbuku.php.  

9. Mengatur resources buku
Buka file Routes.php kemdudian tambahkan kode berikut ini dibawah $routes->get('/', 'Home::index'); sehingga menjadi seperti berikut.

Kode diatas berfungsi untuk menangani resource controller.

10. Membuat fungsi tambah data
Buka file mbuku.php dan tambahkan fungsi berikut ini.

Fungsi insertData berfungsi untuk melakukan insert/menambah data ke dalam database.

Kemudian buka controller buku.php dan tambahkan juga fungsi create untuk memanggil fungsi yang ada pada model sehingga bisa menambah data.

11. Menambahkan fungsi show dan edit
Masih di controller buku.php tambahkan kode berikut.

Kode diatas bergungsi untuk manampilkan detail dari data berdasarkan id.

12. Menambah fungsi update
Buka file model mbuku.php kemudian tambahkan fungsi updateTodo untuk melakukan update pada data.

Kemudian bukan file buku.php dan tambahkan fungsi update berikut.
.

13. Menambahkan fungsi delete
Terakhir kita tambahkan fungsi untuk menghapus data, buka mbuku.php dan tambahkan fungsi deletebuku berikut.


14. Koneksi ke rest api
Sekarang kita akan coba untuk melakukan koneksi antara angular dengan rest api yang sudah kita buat.

Karena kita masih menggunakan local server, maka perlu disediakan web server lokal dan yang akan kita gunakan adalah xampp. 



Lalu tambahkan module http client ke dalam app.module.ts.

Selanjutnya buat api service pada angular dengan perintah berikut.

ng g service api
Maka akan terbentuk dua file yaitu api.service.ts dan api.service.spec.ts. Di dalam file api.service.ts tambahkan dan sesuaikan kodenya sehingga menjadi seperti ini.


apiUrl merupakan base url dari rest api yang sudah kita buat yang di dalamnya bisa mengakses fungsi CRUD, sedangkan fungsi baca() merupakan sebuah fungsi yang akan kita gunakan untuk membaca data dari api.

Kemudian buka file buku.component.ts dan tambah dan sesauikan kodenya menjadi seperti ini.

fungsi getData() kita gunakan untuk mengambil atau membaca data dari api ke aplikasi angular yang kita buat.

16. Menampilkan data ke user interface
Setelah front end dan backend berhasil kita integrasikan, sekarang kita tinggal menampilkan datanya ke dalam user interface yang sudah kita buat.

Buka file buku.component.html dan sesuaikan kode yang ada menjadi seperti berikut.

17. Membuat fungsi insert data
Buka file api.service.ts kemudian tambahkan fungsi simpan() dengan method http post untuk membuat data baru, sehingga fungsinya seperti berikut.

  }
Fungsi diatas akan memanggil method create yang sudah dibuat pada codeigniter 4 karena menggunakan ResourceController sebagai parent dari controller dalam pembuatan rest. Ada juga method show, edit, dan delete.

Lalu buka `tambah-data.component.ts dan sesuaikan kodenya menjadi seperti berikut.

Saya menambahkan fungsi insert untuk memanggil api dan melakukan penambahan data sesaui method pada api.

Sekarang buka tambah-data.component.html kemudian tambahkan ngModel dan juga onclick sehingga menjadi seperti ini.

18. Membuat fungsi edit data
Buka kembali file api.service.ts dan tambahkan fungsi ubah seperti berikut.

Fungsi diatas akan melakukan edit data sesuai dengan id data dan kita menggunakan method put.

Lalu tambahkan fungsi editbuku pada file buku.component.ts untuk memunculkan dialog edit.

Oke jadi ketika id nya kosong maka insert data baru, namun ketika idnya ada maka akan di update sesaui id.

19. Membuat fungsi hapus data
Buka lagi file api.service.ts dan tambahkan fungs hapus dengan method delete by id seperti berikut.

Terakhir di buku.component.ts tambahkan fungsi hapusbuku dengan paramter id sehingga seperti ini.

20. Penutup
kita sudah menyelesaikan project membuat aplikasi menggunakan angular sebagai front end dan codeigniter 4 sebagai back end. 

Untuk hasilnya seperti berikut.

Halaman login :

buku

Ketika login berhasil masuk ke halaman bukuyang membuat CRUD :

buku

Tambah data :

buku

buku

Edit data :

buku

Hapus data :

buku

Thanks !!