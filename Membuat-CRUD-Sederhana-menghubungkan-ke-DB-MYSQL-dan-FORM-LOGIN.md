Assalamu’alaikum Warahmatullahi Wabarakaatuh. 

Bismillahirrahmanirrahim. Disini saya akan menjelaskan urutan membuat CRUD sederhana.

### Apa sih CRUD ?

Yuk Simak Penjelasan dibawah ini .

CRUD adalah singkatan dari Create Read Update Delete , yang sering digunakan pada aplikasi-aplikasi pengolahan data yang kebanyakan menggunakan fungsi CRUD didalamnya . Fungsi ini digunakan untuk menambahkan data, menghapus data, serta mengupdate data.

Dalam membuat Aplikasi yang menggunakan CRUD kita menggunakan Framework Codeigniter untuk memudahkan pembagian pengerjaan.
Baiklah Langsung saja ke langkah-langkahnya:

1. Pastikan Pc/Laptop telah terinstall XAMPP, Editor Text, dan Kemudian Codeigniter
2. Disini Terdapat 4 Folder yang akan sering kita buka dalam pembuatan aplikasi CRUD ini.
Foldernya :
1. Folder Config -> menyimpan file konfigurasi . Didalam folder config terdapat 4 file yang harus kita lakukan modifikasi agar dapat dijalankan. 

 - File Pertama **autoload.php**. lakukan modifikasi seperti syntax dibawah ini : 

       $autoload['libraries'] = array('database','session'); (berfungsi agar dapat terkoneksi dengan database)

       $autoload['helper'] = array('form','url');


 - File Kedua **config.php**. lakukan modifikasi seperti syntax dibawah ini : 

       $config['base_url'] = 'http://localhost/namafolderproject/'; 

      contoh :
       ($config['base_url'] = 'http://localhost/belajarci/'; 

 - File Ketiga **database.php**. lakukan modifikasi seperti syntax dibawah ini :

  ![db](https://user-images.githubusercontent.com/62319506/87691479-cc121800-c7b4-11ea-9208-08c3327d9f70.JPG)

![phpmyadmin](https://user-images.githubusercontent.com/62319506/87691430-c1578300-c7b4-11ea-94ed-688b2994d415.JPG)

**Database untuk CRUD**

  ![tbl_user](https://user-images.githubusercontent.com/62319506/87691452-c4eb0a00-c7b4-11ea-9ea3-b3742f9eea54.JPG)

**Database untuk form login**

 ![db login](https://user-images.githubusercontent.com/62319506/87691477-cb798180-c7b4-11ea-97cd-b20b05c78f77.JPG)



 - File Keempat **routes.php**. pada file route ini kita melakukan arah dari controllernya. ini dilakukan untuk menampilkan file dari contoller yang 
    akan ditampilkan pertama kali . 
 
     contoh : $route['default_controller'] = 'login'; 
     ( ini berarti ketika localhost dijalankan maka yang akan ditampilkan adalah controller dengan nama file login )
 

2. Folder Controller -> berfungsi sebagai komponen pengatur alur program. 
   - Buatlah File untuk pengontrol program 
     contohnya buat dengan Nama = User.php. pada file ini kita memasukkan berbagai fungsi yang diperlukan dalam pembuatan CRUD . seperti fungsi Simpan, 
     Edit, Tambah, Hapus. 

   ![user1](https://user-images.githubusercontent.com/62319506/87691456-c6b4cd80-c7b4-11ea-9cfe-49bdef510c63.JPG)

   ![user2](https://user-images.githubusercontent.com/62319506/87691463-c7e5fa80-c7b4-11ea-9b5b-50c5070696db.JPG)

3. Folder Model -> meyimpan Model, komponen terkait database atau penyimpanan

   - Buatlah File untuk menyimpan atau mengkoneksikan antara database dan fungsi yang ada pada controller
     contohnya buatlah sebuah file dengan nama Model_user.php. nama file harus diawali dengan huruf kapitar(besar). pada file model ini lah halaman yang 
     ada kaitan dengan database akan ditampilkan. 

   ![model_user](https://user-images.githubusercontent.com/62319506/87691409-bc92cf00-c7b4-11ea-9324-99f2439ba685.JPG)
 
4. Folder View -> meyimpan Views, kompnen tampilan HTML
   - Buatlah file-file yang dibutuhkan. dalam hal ini kita membutuhkan 3 file yaitu : 

   1. list_user.php -  merupakan halaman html yang diperlukan untuk menampilkan sebuah table yang berisi database yang telah ditambahkan baik 
      langsung menggunakan mysql atau melalui halaman form input_user atau tambah data.

    Codingan file **list_user.php**

   ![list_user](https://user-images.githubusercontent.com/62319506/87691403-bb61a200-c7b4-11ea-81d5-5f540d040fc5.JPG)

    Tampilan

   ![tampilan1](https://user-images.githubusercontent.com/62319506/87691442-c288b000-c7b4-11ea-86ac-c9d3200d2645.JPG)
    
   2. input_user.php - merupakan halaman html yang diperlukan ketika kita ingin menambahkan data melalui sebuah form

     Codingan file **input_user.php**

   ![input_user](https://user-images.githubusercontent.com/62319506/87691401-bac90b80-c7b4-11ea-97a7-087cb1eed0f2.JPG)

    Tampilannya 

   ![form_input](https://user-images.githubusercontent.com/62319506/87691388-b7ce1b00-c7b4-11ea-9733-fb226fcacdfa.JPG)

   3. edit_user.php - merupakan halaman html yang diperlukan ketika kita ingin melakukan edit atau update data melalui sebuah form

     Codingan file **edit_user.php**

   ![edit_user](https://user-images.githubusercontent.com/62319506/87691483-cd434500-c7b4-11ea-8a73-a0e34222f368.JPG)

     Tampilannya

   ![form_edit](https://user-images.githubusercontent.com/62319506/87691484-ce747200-c7b4-11ea-93ab-81ec9ad1a7d6.JPG)

    

### Menggabungkan dengan FORM LOGIN yang telah dibuat.
langkah yang dilakukan adalah :
1. Copy file controller yang ada pada project login yang telah dibuat dan paste di dalam folder controller pada project yang baru.
2. Kemudian lakukan perubahan pada file **router.php** dimana default controllernya diarahkan ke controller/login.php atau file project form.
3. Copy Codingan yang terdapat dalam file model di form login. Kemudian paste ke dalam file Model/Model_user.php pada project CRUD . letakkan dibagian 
   atas. seperti pada gambar dibawah ini.

![penggabungan form login di model_user](https://user-images.githubusercontent.com/62319506/87691424-c0beec80-c7b4-11ea-82d2-922aa14be1de.JPG)

4. Copy file view/login_view.php ke folder view project CRUD. Jangan lakukan perubahan
   Berikut codingan yang terdapat pada file login_view.php
   
   ![penggabungan form login di login_view1](https://user-images.githubusercontent.com/62319506/87691412-bd2b6580-c7b4-11ea-8035-61d736dc9e2d.JPG)

   ![penggabungan form login di login_view2](https://user-images.githubusercontent.com/62319506/87691416-be5c9280-c7b4-11ea-9cc6-a937d525fb5e.JPG)

   ![penggabungan form login di login_view3](https://user-images.githubusercontent.com/62319506/87691422-bf8dbf80-c7b4-11ea-8320-8ca92ae4823c.JPG)

5. Copy Folder Assets kedalam Project CRUD. hal ini bertujuan agar file dari tampilan form login yang dicopy dapat berfungsi dengan baik. Disini form 
   login menggunakan template Bootstrap.

   ![assets](https://user-images.githubusercontent.com/62319506/87691475-cae0eb00-c7b4-11ea-83fa-7d4f3cf7b198.JPG)


### Hasil Dari Project yang dibuat

- **Tampilan Awal** 

![Login - Google Chrome 16_07_2020 23_38_40](https://user-images.githubusercontent.com/62319506/87698785-26fc3d00-c7be-11ea-804d-18ba76a51822.png)

- **Tampilan setelah Login berhasil**

![Login - Google Chrome 16_07_2020 23_38_49](https://user-images.githubusercontent.com/62319506/87698780-25cb1000-c7be-11ea-8bc7-6061c1e84296.png)

- **Tampilan Ketika Ingin Menambah Data**

![form_input](https://user-images.githubusercontent.com/62319506/87691388-b7ce1b00-c7b4-11ea-9733-fb226fcacdfa.JPG)

- **Tampilan ketika Ingin mengedit**

![form_edit](https://user-images.githubusercontent.com/62319506/87691484-ce747200-c7b4-11ea-93ab-81ec9ad1a7d6.JPG)

- **Ketika Dilakukan Penghapusan data**

![Login - Google Chrome 16_07_2020 23_39_05](https://user-images.githubusercontent.com/62319506/87698773-24014c80-c7be-11ea-9969-8e8821c58bb6.png)

Maka Di Database juga akan terhapus

![localhost _ 127 0 0 1 _ user _ tbl_user _ phpMyAdmin 5 0 2 - Personal - Microsoft​ Edge 16_07_2020 23_39_17](https://user-images.githubusercontent.com/62319506/87698765-206dc580-c7be-11ea-9467-3404e15f86fb.png)


**Catatan :**

Maaf jika banyak kekurangan dan kesalahan. Dan kesempurnaan hanya milik Allah semata. Sekian dan terima kasih. Semoga Bermanfaat. 

Alhamdulillah

Wassalamu’alaikum Warahmatullahi Wabarakaatuh. 
