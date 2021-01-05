Tutorial membuat virtual host pada Debian 9.7 via VirtualBox

Apa itu Virtual Host

Apa itu Apache Web Server

langkah-langkah:

1. Buka virtual box dan start virtual machine debian 9.7 yang telah dibuat.



2. Kemudian lakukan login pada debiannya.



3. Install apache2 dengan perintah "apt-et install apache2"



4. Tunggu hingga proses penginstallan selesai.



5. Kemudian lakukan ifconfig dan cek ip yang digunakan.



6. Masukan ip yang digunakan pada debian 9.7 pada browser di pc yang ada gunakan, jika tampilan seperti gambar dibawah maka proses penginstallan berhasil.



7. Selanjutnya masuk ke directory "/etc/apache2" lalu masuk ke file "sites-available"



8. Kemudian lakukan penginstallan lynx pada file tersebut dengan perintah "apt-get install lynx" lalu ketik "y".



9. Tunggu hingga proses penginstallan selesai.



10. Kemudian lihat isi dari file 000-default.conf dengan perintah cat dan cek port berapa yang digunakan pada virtualhost, pada gambar dibawah port yang digunakan adalah 80.



11. Masuk ke file "ports.conf" dengan perintah nano.  



12. Kemudian tambahkan "Listen 8080" dibawah "Listen 80"



13. Selanjutnya masuk ke "sites-available" dan ketik "ls -lah".



14. Buat file baru dengan format namafiel.conf contonya: cp 000-default.conf arrafi.conf



15. Edit file yang baru dibuat dengan perintah "nano"



16. Kemudian masuk file tersebut lalu cek port virtualhostnya apakah sudah terganti menjadi 8080.



17. Pindah ke direktori /var/www dengan perintah cd dan perintah "ls -lah"



18. Kemudian buat direktori baru dengan contoh perintah:"mkdir -p DHCPAR(namafilenya)" dan jangan lupa "ls -lah" untuk melihat apakah file itu sudah dibuat.



19. Selanjutnya masuk ke direktori DHCPAR dan config "touch index.html".



20. Masuk dan edit file "index.html" yang berada di direktori "DHCPAR".



21. Kemudian isi file tersebut, bebas untuk mengisi didalamnya digunakan untuk mengetest apakah web servernya berhasil dibuat? contohnya: "<h1> Training_Online </h1>" dan di save.



22. Masuk ke direktori ".." dengan config "cd .." dan tambahkan config "chmod -R 644 DHCPAR".



23. Selanjutnya masuk ke "sites-available", karena masih berada direktori /var/www maka config yang digunakan "cd /etc/apache2/sites-available"



24. Masuk ke arrafi.conf/file yang dibuat dan pada dokumen root tertera sudah masuk pada DHCPAR/Direktori yang dibuat.



25. Kemudian aktifkan sitenya dengan config "a2ensite arrafi.conf" lalu config lagi "systemctl reload apache2"



26. Selanjutnya buka brower di perangkat yang terhubung jaringan local sama dengan debiannya dan buka ip dari debian ditambah dengan port yang digunanakan contoh: :"192.168.43.86:8080".

