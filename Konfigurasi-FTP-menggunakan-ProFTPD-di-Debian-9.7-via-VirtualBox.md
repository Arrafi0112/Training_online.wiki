# Apa itu FTP

FTP(file transfer protocol) adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer, sehingga user dapat mengirimkan file ke komputer (download) atau mengirimkan file ke server (upload).

# Kenapa menggunakan ProFTPD

Karena ProFTPD(Pro FTP Daemon) merupakan sebuah aplikasi yang berguna untuk melakukan transfer data atau biasa dikenal FTP, juga sebagai perangkat lunak bebas dan sumber terbuka, kompatibel dengan sistem mirip Unix dan Microsoft Windows (via Cygwin).

# Lalu hubungan dengan WinSCP itu apa?

WinSCP adalah alat transfer file gratis untuk windows yang mendukung FTP, SFTP dan SCP. Bisa dibilang untuk memcobanya FTPnya menggunakan aplikasi WinSCP.

# Langkah-langkah 

1. Start virtual machinenya lalu login menggunakan akun root atau super user.

2. Sebelum menginstall ProFTPDnya, update dulu repository debiannya.

> apt-get update

3. setelah berhasil di update, lakukan penginstalan aplikasi ProFTPD

> apt install proftpd

4. Cek versi dari aplikasi proftpd yang baru saja di install agar mudah mencari kunci masalah apabila terjadi kesalahan.

> proftpd -v

5. Selanjutnya tambahkan user baru lalu buat juga password untuk user tersebut

> adduser pongo(nama user)

6. Ketika membuat user baru akan ditanya mengenai informasi tentang user tersebut, hal ini bersifat optional bisa diisi atau dilewati.

7. Kemudian buat group baru, tujuan group ini adalah hanya orang yang didalam group ini saja yang dapat mengakses ftp tersebut dan tambahkan user yang baru dibuat itu ke dalam group tadi.

> useradd training(nama group)

> useradd pongo training

8. Selanjutnya buat folder untuk menjadi wadah file yang akan di bagikan.

> mkdir -p server(nama folder)

9. Hapus dulu akun user ftp.

> userdel ftp

10. kemudian tambahkan user yang baru dibuat tadi sebagai user ftp.

> useradd -d /share/ ftp

11. Masuk ke konfigurasi proftpd.conf

> nano /etc/proftpd/proftpd.conf

12. Kemudian pada Document root tambahkan lokasi file yang nanti akan menjadi wadah ftp dan jangan lupa untuk menghilangkan tanda # pada document rootnya.

13. Kemudian lakukan konfigurasi pada hak aksesnya.

> chmod 755 /home/pongo/server

14. Restart layanan proftpd yang sedang berjalan.

> service proftpd restart

15. Buka aplikasi WinSCP lalu masukan ip/hostname, nama user, password dan pastikan protocolnya adalah ftp.

16. login jika sudah , maka tampilan akan seperti pada gambar dibawah.

17. Selanjutnya kita test melalui browser.

> ftp://192.168.43.147(ip yang digunakan)

18. Login dengan akun ftp tadi.

19. Jika konfigurasi benar maka tampilan akan seperti pada gambar dibawah.

Jika setiap menggunakan ftp past

<marquee>bye-bye</marquee>