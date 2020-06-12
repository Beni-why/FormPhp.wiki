PHP adalah bahasa pemrograman script server-side yang didesain untuk pengembangan web. Selain itu, PHP juga bisa digunakan sebagai bahasa pemrograman umum. PHP di kembangkan pada tahun 1995 oleh Rasmus Lerdorf.

# Menjalankan program PHP
Program PHP dijalankan di Webserver. Disini kita menggunakan webserver XAMPP.
Program PHP diletakkan di c:\xampp\htdocs yang merupakan lokasi default untuk meletakkan
halaman web dan aplikasi web di XAMPP.tampilannya seperti berikut :

![1](https://user-images.githubusercontent.com/62318591/84488273-26a5e900-acca-11ea-8f4a-08a5767412c9.png)

# Input Form
Input dalam pemrograman Web dapat dilakukan melalui form dalam halaman HTML.
Tag untuk menandai form yaitu <form>... </form>.
Sedangkan Penanganan Input di PHP dapat menangani variabel input melalui dua macam environment variabel yaitu $_GET
dan $_POST.

pertama kita akan membuat tampilan seperti berikut:

![2](https://user-images.githubusercontent.com/62318591/84488277-286fac80-acca-11ea-8dcc-3a1551589ccb.png)

setelah xampp aktif kita buka notepad++ atau sublime atau software editor lainnya,kemudian ketikan kode seperti berikut:

![4](https://user-images.githubusercontent.com/62318591/84488287-2b6a9d00-acca-11ea-847d-6d83cb6f4459.png)

setelah itu simpan di folder htdocs dengan ektensi latihan.HTML dan masukan ke dalam folder yang telah kita buat.
selanjutnya kita membuat program phpnya dengan kode seperti berikut :

![5](https://user-images.githubusercontent.com/62318591/84488290-2d346080-acca-11ea-90e1-069effc1978d.png)

kemudian simpan dalam folder yang sama dengan seperti file html yang telah kita buat sebelumnya dengan ekstensi latihan1.Php.
untuk mencobanya kita bisa buka browser kita kemudian buka http://localhost/p6/latihan1.html kemudian coba masukan nama kita.maka tampilannya akan muncul seperti berikut:

![6](https://user-images.githubusercontent.com/62318591/84488294-2efe2400-acca-11ea-8a6e-6a15924d2b06.png)

selanjutnya kita mencoba latihan yang kedua yaitu membuat input namun ada checkbox atau pilihan dan di minta untuk memasuykan alamat juga seperti pada tampilan berikut ini :

![7](https://user-images.githubusercontent.com/62318591/84488299-30c7e780-acca-11ea-8a4e-d777594d88c5.png)

pertama kita menuliskan kode seperti berikut:

![8](https://user-images.githubusercontent.com/62318591/84488309-3291ab00-acca-11ea-9ff8-66d9d82779a6.png)

kemudian sama seperti langkah sebelumnya yaitu simpan file tersebut dengan ekstensi formmhs.HTML pada folder htdocs sesuai yang lkita buat tadi.
Selanjutnya kita menuliskan program Php seperti kode berikut:

![9](https://user-images.githubusercontent.com/62318591/84488316-34f40500-acca-11ea-92ce-088af13ac242.png)

simpan dengan ekstensi mhs.PHP untuk mencobanya kita bisa buka browser kita kemudian buka http://localhost/p6/formmhs.html kemudian coba masukan data sesuai permintaan maka tampilannya akan muncul seperti berikut:

![10](https://user-images.githubusercontent.com/62318591/84488260-23aaf880-acca-11ea-9f24-645ab1c88792.png)

penjelasan singkatnya Secara umum, fungsi HTML adalah untuk mengelola serangkaian data dan informasi sehingga suatu dokumen dapat diakses dan ditampilkan di Internet melalui layanan web,atau untuk membuat tampilan sebuah web.
Untuk membuat halaman web, sebenarnya PHP bukanlah bahasa pemrograman yang wajib digunakan. Kita bisa saja membuat website hanya menggunakan HTML saja. Web yang dihasilkan dengan HTML (dan CSS) ini dikenal dengan website statis, dimana konten dan halaman web bersifat tetap.
Sedangkan php biasa di gunakan untuk membuat website dinamis seperti situs web yang bisa menyesuaikan tampilan konten tergantung situasi. Website dinamis juga bisa menyimpan data ke dalam database, membuat halaman yang berubah-ubah sesuai input dari user, memproses form, dll.
Untuk pembuatan web, kode PHP biasanya di sisipkan ke dalam dokumen HTML. Karena fitur inilah PHP disebut juga sebagai Scripting Language atau bahasa pemrograman script.
