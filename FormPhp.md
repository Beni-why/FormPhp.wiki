PHP adalah bahasa pemrograman script server-side yang didesain untuk pengembangan web. Selain itu, PHP juga bisa digunakan sebagai bahasa pemrograman umum. PHP di kembangkan pada tahun 1995 oleh Rasmus Lerdorf.

# Menjalankan program PHP
Program PHP dijalankan di Webserver. Disini kita menggunakan webserver XAMPP.
Program PHP diletakkan di c:\xampp\htdocs yang merupakan lokasi default untuk meletakkan
halaman web dan aplikasi web di XAMPP.tampilannya seperti berikut :

# Input Form
Input dalam pemrograman Web dapat dilakukan melalui form dalam halaman HTML.
Tag untuk menandai form yaitu <form>... </form>.
Sedangkan Penanganan Input di PHP dapat menangani variabel input melalui dua macam environment variabel yaitu $_GET
dan $_POST.

pertama kita akan membuat tampilan seperti berikut:

setelah xampp aktif kita buka notepad++ atau sublime atau software editor lainnya,kemudian ketikan kode seperti berikut:

setelah itu simpan di folder htdocs dengan ektensi latihan.HTML dan masukan ke dalam folder yang telah kita buat.
selanjutnya kita membuat program phpnya dengan kode seperti berikut :

kemudian simpan dalam folder yang sama dengan seperti file html yang telah kita buat sebelumnya dengan ekstensi latihan1.Php.
untuk mencobanya kita bisa buka browser kita kemudian buka http://localhost/p6/latihan1.html kemudian coba masukan nama kita.maka tampilannya akan muncul seperti berikut:

selanjutnya kita mencoba latihan yang kedua yaitu membuat input namun ada checkbox atau pilihan dan di minta untuk memasuykan alamat juga seperti pada tampilan berikut ini :

pertama kita menuliskan kode seperti berikut:

kemudian sama seperti langkah sebelumnya yaitu simpan file tersebut dengan ekstensi formmhs.HTML pada folder htdocs sesuai yang lkita buat tadi.
Selanjutnya kita menuliskan program Php seperti kode berikut:

simpan dengan ekstensi mhs.PHP untuk mencobanya kita bisa buka browser kita kemudian buka http://localhost/p6/formmhs.html kemudian coba masukan data sesuai permintaan maka tampilannya akan muncul seperti berikut:


penjelasan singkatnya Secara umum, fungsi HTML adalah untuk mengelola serangkaian data dan informasi sehingga suatu dokumen dapat diakses dan ditampilkan di Internet melalui layanan web,atau untuk membuat tampilan sebuah web.
Untuk membuat halaman web, sebenarnya PHP bukanlah bahasa pemrograman yang wajib digunakan. Kita bisa saja membuat website hanya menggunakan HTML saja. Web yang dihasilkan dengan HTML (dan CSS) ini dikenal dengan website statis, dimana konten dan halaman web bersifat tetap.
Sedangkan php biasa di gunakan untuk membuat website dinamis seperti situs web yang bisa menyesuaikan tampilan konten tergantung situasi. Website dinamis juga bisa menyimpan data ke dalam database, membuat halaman yang berubah-ubah sesuai input dari user, memproses form, dll.
Untuk pembuatan web, kode PHP biasanya di sisipkan ke dalam dokumen HTML. Karena fitur inilah PHP disebut juga sebagai Scripting Language atau bahasa pemrograman script.