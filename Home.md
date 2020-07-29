Bagian 1 membuatfront end (angular)

1.Membuat component login dan todo Komponen yang dibuat digunakan untuk halaman pertama aplikasi,jika ingin membuatnya masuk ke folder project.
2.Menginstall material desain Untuk membuattampilan dari aplikasi,saya menggunakan material desain dari google.
3.Mengatur routing untuk memudahkan navigasi antar halaman maka dari itu kita perlu untuk mengatur routingnya.
4.Membuat desain UI halaman utama Dibagian ini saya membuat tampilan untuk memunculkan halaman utama,login dan juga todo

Bagian 2 membuat back end (codeigniter 4) 5. Install codeigniter 4 Pertama kali yang saya lakukan dengan mendownload aplikasi coigniter Lalu setelah mendownload ganti nama folder. Setelah itu silahkan membuka project rest api tersebut ke dalam kode editor favorite kalian.untuk menjalankannya project codeigniter. Dan jangan lupa mengganti CI_ENVIRONMENT = production menjadi CI_ENVIRONMENT = development pada file. 6. Koneksi ke database Sebelumnya membuat database terlebih dahulu,lalu didalamnya ada table dengan nama todoyang mempunyai 4 kolom 7. Membuat model Pada folder model pilih file baru.kemudia isi. 8. Membuat controller Folder controllers buat dengan nama sesuai yg kita mau untuk sebuah file yang dijadikan sebagai controllenya. 9. Mengatur resources todo Membuka file resources lalu di tambahkan dengan kode yang telah dibuat. 10. Membuat fungsi tambah data Buka file lalu tambahkan fungsi berikut 11. Menambahakan fungsi show dan edit Masih tetap di conceller dengan menambahkan kode 12. Menambah fungsi update Buka file model,kemudian tambahkan fungsi update untuk melalukan update. 13. Menambahkan fungsi delete Terakhir tambahkan fungsi untuk menghapus data 14. Testing Untuk pengecekan apakah rest api apakah sudah berjalan dengan baikatau belum.

Bagian 3 integrasi angular dan codeigniter

15. Koneksi reat api Disini kita akan melalukan koneksi rest api yang sudah kita buat. Karena kita masih menggunakan local server,maka dari itu kita perlu sediakan web server dan disini yang akan kita gunakan adalah xampp
16. Menampilkan data user interface Setelah berhasil kita integritaskan sekarang kita tinggal menampilkan data dalam interface yang sudah dibuat.
17. Membuat fungsi insert data Jika kita ingin membuat fungsi data tinggal ditambahkan fungsi simpan dengan method http untuk membuar data baru
18. Membuat fungsi edit data Buka file dan tambahkan fungsi ubah
19. Membuat fungsi hapus data Dengan membuka file dan tambhakn dengan fungs hapus dengan method delete by id
20. Penutup Dan akhirnya kita sudah menyelesaikan project membuat aplikasi menggunakan angular sebagai front end codeigniter 4 sebagai back end.