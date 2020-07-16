### Apa sih CRUD ?

Yuk Simak Penjelasan dibawah ini .

CRUD adalah singkatan dari Create Read Update Delete , yang sering digunakan pada aplikasi-aplikasi pengolahan data yang kebanyakan menggunakan fungsi CRUD didalamnya . Fungsi ini digunakan untuk menambahkan data, menghapus data, serta mengupdate data.

Dalam membuat Aplikasi yang menggunakan CRUD kita menggunakan Framework Codeigniter untuk memudahkan pembagian pengerjaan.
Baiklah Langsung saja ke langkah-langkahnya:

1. Pastikan Pc/Laptop telah terinstall XAMPP, Editor Text, dan Kemudian Codeigniter
2. Disini Terdapat 4 Folder yang akan sering kita buka dalam pembuatan aplikasi CRUD ini.
Foldernya :
1. Config -> didalam folder config terdapat 4 file yang harus kita lakukan modifikasi agar dapat dijalankan. 
  File Pertama **autoload.php**. lakukan modifikasi seperti syntax dibawah ini : 

       $autoload['libraries'] = array('database','session'); (berfungsi agar dapat terkoneksi dengan database)

       $autoload['helper'] = array('form','url');


  File Kedua **config.php**. lakukan modifikasi seperti syntax dibawah ini : 

       $config['base_url'] = 'http://localhost/namafolderproject/'; 

      contoh :
       ($config['base_url'] = 'http://localhost/belajarci/'; 

  File 


