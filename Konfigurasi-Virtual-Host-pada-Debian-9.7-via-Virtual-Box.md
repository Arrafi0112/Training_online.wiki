# Apa itu Virtual Host?

metode hosting beberapa nama domain pada satu server. Ini memungkinkan satu server untuk berbagi sumber dayanya, seperti siklus memori dan prosesor, tanpa memerlukan semua layanan yang disediakan untuk menggunakan nama host yang sama.

# Kenapa menggunakan Apache? 

server web yang dapat dijalankan di banyak sistem operasi yang berguna untuk melayani dan memfungsikan situs web. Protokol yang digunakan untuk melayani fasilitas web/www ini menggunakan HTTP.

# Apa yang dimaksud web server?



langkah-langkah:

1. Buka virtual box dan start virtual machine debian 9.7 yang telah dibuat.

[[https://1.bp.blogspot.com/-aHMK-a0PvU0/X99CBxtVmWI/AAAAAAAAMjY/iy6H_U8X5-U3DU75THO8lMB-uN0vT4H9QCLcBGAsYHQ/s320/13.png]]

2. Kemudian lakukan login pada debiannya.

[[https://1.bp.blogspot.com/-o4ZNJA5JvAE/X99CIyrbSKI/AAAAAAAAMlc/OEiHIlT3LzAN-JukS_T373u9AHohA7CEACLcBGAsYHQ/s320/45.png]]

3. Install apache2 dengan perintah "apt-et install apache2"

[[https://1.bp.blogspot.com/-0OvCl7jtoFM/X_Rin5Q-iXI/AAAAAAAAMqg/OX5S2We3lKk0vyyuS1-pdqJ7MmhY2q18QCLcBGAsYHQ/s320/1.png]]

4. Tunggu hingga proses penginstallan selesai.

[[https://1.bp.blogspot.com/-O6C05HzjFjQ/X_RipVm0VII/AAAAAAAAMrE/Dol0tFp8ZNoWfPi_8SeyFS5ZSywBytwvwCLcBGAsYHQ/s320/2.png]]

5. Kemudian lakukan ifconfig dan cek ip yang digunakan.

[[https://1.bp.blogspot.com/-xVAMt8iKsA0/X_RirZdDNQI/AAAAAAAAMrw/55Ps5qxGrIY96PGZB-clLSexYDlnJ_-qACLcBGAsYHQ/s320/3.png]]

6. Masukan ip yang digunakan pada debian 9.7 pada browser di pc yang ada gunakan, jika tampilan seperti gambar dibawah maka proses penginstallan berhasil.

[[https://1.bp.blogspot.com/-xXBtAjtt658/X_RitFpW1dI/AAAAAAAAMsg/phFOGwL42iQKSokCqFUw8lYSZlIy_tn3QCLcBGAsYHQ/s320/4.png]]

7. Selanjutnya masuk ke directory "/etc/apache2" lalu masuk ke file "sites-available"

[[https://1.bp.blogspot.com/-kkxfONT8jKw/X_Rit2uNkdI/AAAAAAAAMs8/FgNSduObL1YUQtxt8gk8YAhJ4aB7kv2XQCLcBGAsYHQ/s320/5.png]]

[[https://1.bp.blogspot.com/-9NFlMqrnxso/X_Rit_rQ1lI/AAAAAAAAMs4/NzfTn9EwFfgu8IXUWL8Pj5g2BFDNtN78ACLcBGAsYHQ/s320/6.png]]

8. Kemudian lakukan penginstallan lynx pada file tersebut dengan perintah "apt-get install lynx" lalu ketik "y".

[[https://1.bp.blogspot.com/-ymPM_5pCFxU/X_RipFHtznI/AAAAAAAAMq8/F2NiWEGATR83mtjcnAzkgev-Gixl5sTUACLcBGAsYHQ/s320/16.png]]

9. Tunggu hingga proses penginstallan selesai.

[[https://1.bp.blogspot.com/-SVB8aQfubgg/X_RipLALMRI/AAAAAAAAMq0/eB4pxlB3G2EqCg4t8bncbhgJ3JZk9d3_QCLcBGAsYHQ/s320/17.png]]

10. Kemudian lihat isi dari file 000-default.conf dengan perintah cat dan cek port berapa yang digunakan pada virtualhost, pada gambar dibawah port yang digunakan adalah 80.

[[https://1.bp.blogspot.com/-erD7EbGXcXA/X_RipQVjEFI/AAAAAAAAMrA/UanuNnBPHecmoQ_mml3vsip_VPm2lkt9ACLcBGAsYHQ/s320/20.png]]

11. Masuk ke file "ports.conf" dengan perintah nano.  

[[https://1.bp.blogspot.com/-Jau1uHjeRJY/X_Riqr_VYJI/AAAAAAAAMrk/CXraNgj6Si0mWD1RrR6UgEnJYTnsGwTlQCLcBGAsYHQ/s320/27.png]]

12. Kemudian tambahkan "Listen 8080" dibawah "Listen 80"

[[https://1.bp.blogspot.com/--IztdB5ne2M/X_RiqmNleuI/AAAAAAAAMro/Q1hZC18QoA0hKRvnsucAEgn_YZXUkxFigCLcBGAsYHQ/s320/28.png]]

13. Selanjutnya masuk ke "sites-available" dan ketik "ls -lah".

[[https://1.bp.blogspot.com/-GsKF9pv-iPc/X_RiqxhK51I/AAAAAAAAMrs/baJ7pUp8R9si1u1t44j7OSRcPpIU1QI0wCLcBGAsYHQ/s320/29.png]]

14. Buat file baru dengan format namafiel.conf contonya: cp 000-default.conf arrafi.conf

[[https://1.bp.blogspot.com/-5ZmFfESFOv0/X_RirbHLssI/AAAAAAAAMr0/7P8aEk3zBx0Whl_irdzoEUqrWf7s_KzNwCLcBGAsYHQ/s320/30.png]]

15. Edit file yang baru dibuat dengan perintah "nano"

[[https://1.bp.blogspot.com/-ODvl11atLn8/X_RirVjBGwI/AAAAAAAAMr4/bc9pz2DW0f8PnhRSGur3Pboz7KxQGsErACLcBGAsYHQ/s320/31.png]]

16. Kemudian masuk file tersebut lalu cek port virtualhostnya apakah sudah terganti menjadi 8080.

[[https://1.bp.blogspot.com/-qxkH5RWhdqo/X_RirrJWCgI/AAAAAAAAMr8/6frBHLpJ17QpIwE4i9svMoL3oIrm36VRwCLcBGAsYHQ/s320/32.png]]

17. Pindah ke direktori /var/www dengan perintah cd dan perintah "ls -lah"

[[https://1.bp.blogspot.com/-VpvqTDUZXjw/X_RirnZWedI/AAAAAAAAMsA/L0qXlL5uXukCmJfFjSbGyIPYvc8cZZFpACLcBGAsYHQ/s320/33.png]]

18. Kemudian buat direktori baru dengan contoh perintah:"mkdir -p DHCPAR(namafilenya)" dan jangan lupa "ls -lah" untuk melihat apakah file itu sudah dibuat.

[[https://1.bp.blogspot.com/--CGJjw1i-5A/X_Rir3T0FgI/AAAAAAAAMsE/98s8IzkCu8Qwi9Zm57d48aoTwGXuy0HQgCLcBGAsYHQ/s320/34.png]]

19. Selanjutnya masuk ke direktori DHCPAR dan config "touch index.html".

[[https://1.bp.blogspot.com/-kJ0vWDpIhTk/X_RisKbOLmI/AAAAAAAAMsI/9R0v6CUrGRwTnS6FqHo2DWUTr_RQysbZwCLcBGAsYHQ/s320/35.png]]

20. Masuk dan edit file "index.html" yang berada di direktori "DHCPAR".

[[https://1.bp.blogspot.com/-hZTZ9Fko9vA/X_RisM4mrwI/AAAAAAAAMsM/Rpms4mvQrBcYPigY661RXh4uGQUIDqjnwCLcBGAsYHQ/s320/36.png]]

21. Kemudian isi file tersebut, bebas untuk mengisi didalamnya digunakan untuk mengetest apakah web servernya berhasil dibuat? contohnya: "Training_Online" dan di save.

[[https://1.bp.blogspot.com/-AdWwNVLNlSM/X_RisIOUT5I/AAAAAAAAMsQ/m6wU4MrgkQYoFHoOiVUPOudUiRXtFLddACLcBGAsYHQ/s320/37.png]]

22. Masuk ke direktori ".." dengan config "cd .." dan tambahkan config "chmod -R 755 DHCPAR".

[[https://1.bp.blogspot.com/-kwUWrwMfu1s/X_RisjhndqI/AAAAAAAAMsU/4K8juvx9VBUrbha2RcANmsaZ7ms3TEyUACLcBGAsYHQ/s320/38%2B%25282%2529.png]]

23. Selanjutnya masuk ke "sites-available", karena masih berada direktori /var/www maka config yang digunakan "cd /etc/apache2/sites-available"

[[https://1.bp.blogspot.com/-RIcro3nKN2g/X_Ris0XeVmI/AAAAAAAAMsY/7VSjMeI0Lp0m0nbyFLEvatbzcLMs7rwegCLcBGAsYHQ/s320/39.png]]

24. Masuk ke arrafi.conf/file yang dibuat dan pada dokumen root tertera sudah masuk pada DHCPAR/Direktori yang dibuat.

[[https://1.bp.blogspot.com/-u5WuzNzRluw/X_RitD-H36I/AAAAAAAAMsk/slFtHN0G0d0FjZl9FSkusFj1LtIymnzdwCLcBGAsYHQ/s320/40.png]]

[[https://1.bp.blogspot.com/-aybRc4Fb3xo/X_RitUFU7ZI/AAAAAAAAMso/reRnfQ-B-rkHueHZxNgXTnv4O3rMh21JwCLcBGAsYHQ/s320/41.png]]

25. Kemudian aktifkan sitenya dengan config "a2ensite arrafi.conf" lalu config lagi "systemctl reload apache2"

[[https://1.bp.blogspot.com/-656VEHpl8OY/X_RitVkgn-I/AAAAAAAAMss/NuaBpXDE9lsAbCk1fT4DcQGbwCeY_z6TgCLcBGAsYHQ/s320/42.png]]

26. Selanjutnya buka brower di perangkat yang terhubung jaringan local sama dengan debiannya dan buka ip dari debian ditambah dengan port yang digunanakan contoh: :"192.168.43.86:8080".

[[https://1.bp.blogspot.com/-dwnbKCUWs7Y/X_RitrYRn6I/AAAAAAAAMsw/vNyus6EM5DoNBZN9IHi2cotYSB8R6hA3gCLcBGAsYHQ/s320/43.png]]
