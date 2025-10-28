# praktikum_api_crud
# Laporan Praktikum: Buat laporan yang mencakup: 
1. Tujuan Praktikum. 
2. Dasar Teori (penjelasan singkat tentang API, REST, JSON, http package). 
3. Langkah-langkah implementasi (disertai screenshot hasil setiap bagian penting). 
4. Analisis Kode (jelaskan bagian-bagian penting dari kode Anda). 
5. Kesimpulan dan Saran.
# jawaban 
1. Tujuan Praktikum: 
- Memahami konsep dasar API (Application Programming Interface) dan REST API.
- Menggunakan package http di Flutter untuk melakukan permintaan (request) ke API eksternal.
- Melakukan operasi CRUD (Create, Read, Update, Delete) terhadap data melalui API.
- Mengurai data JSON (parsing) dan mengubahnya menjadi objek Dart (Model).
- Menampilkan data dari API ke dalam UI Flutter menggunakan widget seperti ListView.
- Mengimplementasikan styling dasar pada komponen UI untuk menyajikan data dengan rapi.

2. penjelasan
   - API (Application Programming Interface)
     API merupakan aturan, dan alat yang digunakan untuk membangun serta menghubungkan berbagai aplikasi. Dalam praktikum ini, API berperan sebagai penghubung antara aplikasi Flutter (sebagai klien) dengan server (sebagai backend), sehingga keduanya dapat saling bertukar data baik untuk mengambil informasi maupun mengirimkan data ke server
   - REST (Representational State Transfer)
     REST adalah gaya arsitektur yang digunakan dalam pengembangan API. REST menggunakan metode HTTP seperti GET, POST, PUT, dan DELETE untuk mengakses dan mengelola data di server
   - JSON (JavaScript Object Notation)
     JSON adalah format data yang digunakan untuk pertukaran informasi antara aplikasi dan server. Formatnya sederhana, berbentuk pasangan key-value.
   - http package
     http adalah package di Flutter yang digunakan untuk mengirim permintaan (request) dan menerima respons (response) dari API. Melalui package ini, aplikasi dapat melakukan komunikasi dengan server menggunakan metode HTTP seperti GET, POST, PUT, dan DELETE untuk mengelola data dari API.

 3.  Langkah-langkah implementasi (disertai screenshot hasil setiap bagian penting) dan analisis kode (jelaskan bagian-bagian penting dari kode Anda). 
    -  membuat proyek selanjutnya menambahkan di pubsoec.yaml yaitu menambahkan http: ^1.2.1 agar bisa masukin library eksternal agar bisa terhubung ke internet, mengirim
     dan menerima data API, melakukan komunikasi antara client (Flutter) dan server (backend) dan bisa mengambil, mengirim, mengedit, atau menghapus data dari server (API)
    - membuat model data(user model) seperti di materi, code terletak di file user_model.dart
    - membuat file api_service untuk mengambil daftar pengguna serta menampilkannya hanya code untuk ambil daftar pengguna saja
    - Memodifikasi main untuk menampilkan data pengguna
di main ini masih sementara masih hanya nampilkan list pengguna serta menghasilkan halaman daftar pengguna yang belum ada untuk tombol update dan delete
    - setelah membuat seperti diatas untuk tampilannya seperti dibawah, belum ada tombol edit dan hapus hanya menampilkan lis-list pengguna dan tombol FAB

<img width="325" height="702" alt="image" src="https://github.com/user-attachments/assets/7fcc4507-1436-4df7-8037-5bcb35b44489" />

  - menambahkan di api_service penambahan code untuk membuat, perbarui dan hapus
  
  <img width="544" height="614" alt="image" src="https://github.com/user-attachments/assets/32d43c68-d481-4110-868b-22ccb3ae4eb7" />
  
  - setelah itu membuat file add_user_page bernama add_user_page.dart berfungsi untuk membuat data pengguna baru (operasi CREATE)
    Pastikan add_user_page.dart sudah diimpor di main.dart (sudah dilakukan di lst:main_read). Jalankan aplikasi, tekan tombol FAB, dan coba tambahkan user
    barudidokumentasi dibawah Sudah diimport dimain
    Hasil setelah menekan tombol FAB setelah itu mengisi nama dan pekerjaan dan menambahkan user baru
    <img width="312" height="692" alt="image" src="https://github.com/user-attachments/assets/247be96e-1a4d-444b-8212-69f881ae5055" />
    
  - Membuat edit user page, Halaman ini harus menerima objek User sebagai parameter.
    Digunakan untuk supaya dapat menerima sebuah objek user dari halaman sebelumnya dan objek ini berisi data user yang ingin diedit, Dengan cara ini, data yang ingin
    diedit sudah tersedia saat halaman dibuka dan bisa langsung ditampilkan di form.
    <img width="691" height="321" alt="image" src="https://github.com/user-attachments/assets/d1e6b710-3762-40e4-b644-e7b4cf1d075b" />

    - Buat TextEditingController yang diinisialisasi dengan data dari User tersebut. 
TextEditingController digunakan untuk mengontrol inputan di TextFormField, Setiap controller diinisialisasi dengan data dari objek User, sehingga form menampilkan data
lama. Pengguna bisa mengubah data ini sebelum menekan tombol update
   <img width="865" height="156" alt="image" src="https://github.com/user-attachments/assets/8df807b5-6532-456c-a458-374fda9c0c16" />

    - Buat tombol "Update User" yang memanggil apiService.updateUser() dengan ID dan data baru
      Tombol “Update User” adalah tombol utama di halaman edit user yang berfungsi untuk mengirim data user yang telah diubah ke API. Saat ditekan, tombol memanggil fungsi
      _submitUpdate(), yang akan memvalidasi form, mengirim data baru ke server, dan menampilkan feedback ke user. Selama proses update berlangsung, tombol diganti dengan
      indikator loading (CircularProgressIndicator) agar user tahu proses sedang berjalan. Setelah selesai atau jika terjadi error, tombol muncul kembali sehingga user bisa
      mencoba lagi. Dengan cara ini, tombol memastikan proses update berjalan lancar dan UI tetap responsif.

![WhatsApp Image 2025-10-28 at 09 08 20_565368c2](https://github.com/user-attachments/assets/19afb76b-0cf6-434e-98e8-2def3e116eef)

      
      serta Fungsi _submitUpdate() menangani proses update data user secara lengkap. Pertama, fungsi ini memvalidasi form agar input nama dan pekerjaan tidak kosong. Jika
      valid, _isLoading diset ke true sehingga UI menampilkan indikator loading. Data user yang baru kemudian diambil dari TextEditingController dan dikirim ke API melalui
      apiService.updateUser(). Jika update berhasil, fungsi menampilkan pesan sukses dengan SnackBar dan menutup halaman edit dengan Navigator.pop(true) sebagai tanda
      sukses. Jika terjadi error, SnackBar menampilkan pesan gagal. Terakhir, _isLoading dikembalikan ke false agar tombol muncul kembali, sehingga user bisa mencoba lagi
      jika diperlukan.
      
 ![WhatsApp Image 2025-10-28 at 09 09 46_2b201586](https://github.com/user-attachments/assets/d41716fb-d38d-4217-a13d-6038ca18d68e)

      

    - Integrasikan ke UserListPage, Modifikasi onTap pada ListTile di buildUserListView untuk bernavigasi ke EditUserPage dan mengirim objek User.
      Bagian onTap pada ListTile ini berfungsi agar saat item user ditekan, aplikasi menavigasi ke halaman EditUserPage dan mengirim objek User yang dipilih.
       Setelah halaman edit selesai, kode .then((value) { if (value == true) _refreshUserList(); })
      memastikan bahwa daftar user akan diperbarui secara otomatis jika update berhasil, sehingga tampilan tetap menampilkan data terbaru.

![WhatsApp Image 2025-10-28 at 09 14 46_376851a5](https://github.com/user-attachments/assets/a24936f8-eb8e-4d5a-87f2-5124cb09a521)

    

    - TambahkanMetodedeleteUserdiapi_service.dart:
 ![WhatsApp Image 2025-10-28 at 09 12 00_1cd6e9c8](https://github.com/user-attachments/assets/417365fe-37a3-43cf-b1d0-cdbd54a2a6b3)


    - Integrasikan ke UserListPage
      Modifikasi trailing  padaListTile di build User List View untuk  menyer takanIconButtoneditdandelete.
      Bagian trailing menampilkan dua tombol di sisi kanan tiap item daftar:
      tombol edit (IconButton dengan icon edit): Saat ditekan, tombol ini menavigasi ke EditUserPage dengan mengirim objek User. Setelah halaman edit selesai
      dan mengembalikan true, daftar user akan di-refresh agar menampilkan data terbaru. Sedangkan tombol delete (IconButton dengan icon delete):
     Saat ditekan, tombol ini memanggil _showDeleteDialog(user) untuk menampilkan dialog konfirmasi penghapusan.Jika user menyetujui, data akan dihapus dan daftar diperbarui
![WhatsApp Image 2025-10-28 at 09 12 38_363ea280](https://github.com/user-attachments/assets/b002a50b-fb89-4461-98e8-8cf8600ac0c0)


      Tampilkan  Alert Dialog untuk konfirmasi sebelum menghapus.
![WhatsApp Image 2025-10-28 at 05 56 39_0da45c5c](https://github.com/user-attachments/assets/6110f390-e49b-430c-b768-4865a98b4f6e)


    - Anda perlu menambahkan  method_showDeleteDialog(User user) didalam_UserListPageState dimain.dart
![WhatsApp Image 2025-10-28 at 09 16 38_d44b1722](https://github.com/user-attachments/assets/ae582501-c2aa-44d9-81fe-d0d94b2f0f9a)


HASIL TAMPILAN SETELAH DIMODIFIKASI
- Tampilan awal lis- list user disini sudah ada tombol untuk update dan delete
  
  <img width="393" height="733" alt="image" src="https://github.com/user-attachments/assets/fbb8a450-8074-4420-86d2-0132a0c569ba" />

- Tampilan menambahkan user baru, menampilkan untuk perintah mengisi nama lengkap, dan pekerjaan dari user atau pengguna tersebut
  
  <img width="302" height="645" alt="image" src="https://github.com/user-attachments/assets/622abc3f-82ab-422f-be05-5556d0af7549" />

 jika diisi data diri
 
 <img width="302" height="648" alt="image" src="https://github.com/user-attachments/assets/b20010c8-c59c-46ec-8ad3-7c47af729ee0" />

 - Tampilan setelah dipencet tombol edit tampilan dalamnya menampilkan nama lengkap dari user tersebut dan pekerjaannya dan setelah di update di simpan atau tombol update
   
   <img width="275" height="610" alt="image" src="https://github.com/user-attachments/assets/5d41c29c-b415-4157-8d50-088259deec3f" />

- Ketika menghapus salah satu user , menampilkan validasi konfirmasi hapus dan tombol batal dan hapus
  
  ![WhatsApp Image 2025-10-28 at 05 56 39_99397675](https://github.com/user-attachments/assets/62812e52-fae5-422e-8053-7a8790737690)

  Kesimpulan 
Praktikum ini berhasil mengaitkan teori tentang API, REST, dan JSON dengan praktik langsung, termasuk penggunaan package http untuk pertukaran data. Operasi CRUD (Create,
Read, Update, Delete) dapat dijalankan dengan baik, data JSON berhasil diubah menjadi model Dart (User.fromJson) dan ditampilkan di antarmuka Flutter (ListView). Selain
fungsi utama, aspek seperti tampilan dasar dan pengelolaan state secara asinkron juga diterapkan dengan baik.





      



     


      



    
    
  










