sedikit tentang  nodejs
Node.js adalah salah satu teknologi web terpopuler saat ini. Node.js digunakan developer untuk meningkatkan fungsionalitas dari aplikasi web. Beberapa perusahan besar bahkan menggunakan teknologi satu ini. Anda bisa bayangkan betapa bagusnya potensi Node.js ini.

Dalam kalimat yang lebih sederhana, Node.js merupakan perangkat lunak yang bekerja pada sisi server yang memungkinkan JavaScript untuk beroperasi tanpa aplikasinya. Node.js bersifat open source dan merupakan teknologi lintas platform sehingga dapat digunakan di berbagai aplikasi web – mulai dari situs edukasi sampai bisnis.

ekosistem tentang node js

![](https://www.dumetschool.com/assets/img/asset/transparent930x350.png)


Node.js merupakan kekuatan utama pembangunan back-end (server-side) aplikasi dalam JavaScript. Keuntungan mengembangkan aplikasi dengan Node.js adalah dapat melakukan pekerjaan secara real-time. Node.js menghandle semua permintaan seperti mengunduh tools, menjalankan server dapat melalui Command Line Interface, sehingga sangat menghemat sumber daya untuk skalabilitas besar.

Framework yang paling terkenal untuk back-end development, yakni:
1. express
2. socket.io
3. forever

cara penginstalan dengan sistem operasi linux ubuntu

1.Unduh NVM dengan menggunakan wget. Jika tidak ada wget, jalankan command berikut ini:
 
 _**sudo apt install wget**_

  Lalu, jalankan command berikut:

   wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash

2.Langkah selanjutnya adalah memberi akses NVM agar dapat digunakan melalui bash profile user. Jalankan command 
  berikut:

  source ~/.profile

3.Sekarang  sudah bisa menggunakan NVM untuk menampilkan semua versi Node.js yang dapat diinstal.

  nvm ls-remote

  maka akan keluar gambar :
![](https://www.hostinger.co.id/tutorial/wp-content/uploads/sites/11/2019/08/menunjukkan-versi-nodejs-yang-tersedia.jpg)


  

4.Pilih versi Node.js yang inginkan.Untuk stabilitas dan layanan support, kami merekomendasikan versi 10.15.1. 
  Untuk menggunakan versi tersebut, jalankan command:

  nvm install 10.15.1

5.disini bisa melihat apakah prosesnya berhasil dengan melihat versi Node.js. Untuk melihatnya, jalankan command:

  node -v

  maka akan keluar gambar:

![](https://www.hostinger.co.id/tutorial/wp-content/uploads/sites/11/2019/08/melihat-versi-nodejs.jpg)


6.Jika ingin uninstall Node.js lalu menginstalnya kembali dengan metode ini, deaktivasikan Node.js terlebih dulu.

   nvm deactivate

   Lalu, unistall Node.js.


nvm uninstall v10.15.1  

maka akan seperti ini:
![](https://www.hostinger.co.id/tutorial/wp-content/uploads/sites/11/2019/08/uninstall-node-js.jpg)

