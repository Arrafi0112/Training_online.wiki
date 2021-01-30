# Apa itu SFTP?

SFTP (Secure File Transfer Protocol) adalah sistem protokol yang terpisah dari FTP, tapi bekerja menggunakan cara yang sama. Bedanya, transfer file menggunakan SFTP lebih aman karena dilakukan melalui command line SSH.

# Apa itu SSH pada SFTP?

SSH adalah sebuah protokol administrasi yang memungkinkan user untuk mengakses dan memodifikasi berbagai macam pengaturan maupun file yang ada di dalam server. SSH memudahkan Anda untuk mengelola server tanpa harus datang ke lokasi fisik server. Tidak hanya server saja, Anda dapat memanfaatkan SSH untuk mengatur dan mengelola komputer maupun perangkat desktop yang ada di jaringan yang sama tanpa harus menyentuh perangkat tersebut.

Langkah-Langkah

1. Buatlah grup untuk user SFTPnya.

> groupadd sftp_server(nama_group)

[[https://1.bp.blogspot.com/-lLnEwSOzhs0/YBVaTW9MHhI/AAAAAAAAM8g/vnSqHHnOQ8kcyn4wDhlftP1L8VS6940OgCLcBGAsYHQ/s320/Screenshot_1.png]]

2. Kemudian buat 2 user sekaligus masukan kedalam grup yang baru dibuat.

> useradd -m -G sftp_server(nama_grup) BuckOne(nama_user)

[[https://1.bp.blogspot.com/-aY1ifxdOYfw/YBVaVkSy5aI/AAAAAAAAM9I/wSlxPnwxDmwkUmIeSpviOu_zG6tVslXGwCLcBGAsYHQ/s320/Screenshot_2.png]]

> useradd -m -g sftp_server(nama_grup) ReDone(nama_user)

[[https://1.bp.blogspot.com/-CTvmcuQtYwM/YBVaWptXEtI/AAAAAAAAM9k/o8ULt_DeruAr64S8UL8oQaYVt1tFvtaJQCLcBGAsYHQ/s320/Screenshot_4.png]]

3. Set password pada user yang baru saja dibuat.

> passwd BuckOne(nama_user)

[[https://1.bp.blogspot.com/-K-gniaUd6AE/YBVaWsuvU6I/AAAAAAAAM9g/aAjT0VksWIwpPfkstMt4ltvibhWdtbWYACLcBGAsYHQ/s320/Screenshot_3.png]]

> passwd ReDone

[[https://1.bp.blogspot.com/-5FKzy9ACEOc/YBVaWqCyU-I/AAAAAAAAM9o/WxiJJYlNHwUoU-YAMcyyqOs3tMPyI7-0gCLcBGAsYHQ/s320/Screenshot_5.png]]

4. Cek user tadi apakah sudah masuk ke dalam grup sftp? 

> cat /etc/group

[[https://1.bp.blogspot.com/-_qPwN5lTaPw/YBVaXC0d4WI/AAAAAAAAM90/GxS5jPI-3sQoJ3KjvjDdaSVfxJcI2LcSwCLcBGAsYHQ/s320/Screenshot_6.png]]

[[https://1.bp.blogspot.com/-PFmyen5ifZM/YBVaW3iOIzI/AAAAAAAAM9s/IjStTNLWfswuD9u4qeYHdLVsKXASee7QgCLcBGAsYHQ/s320/Screenshot_7.png]]

Pada gambar diatas, user tadi sudah masuk ke dalam grup sftpnya.

5. Kemudian buat folder pada salah satu user untuk menjadi tempat sharing file sftp.

> mkdir -p /home/BuckOne/upload

[[https://1.bp.blogspot.com/-4e5ANEous2Y/YBVaW_vzXlI/AAAAAAAAM9w/Rvnyhr7go_8IYJJ_eu6dzs_o_YjnV_UFACLcBGAsYHQ/s320/Screenshot_8.png]]

6. Cek permission dan ownership pada folder untuk sftpnya.

> cd /home/BuckOne

> ls -lah

[[https://1.bp.blogspot.com/-0jfEDypfyz0/YBVaXd54RNI/AAAAAAAAM94/koQFOw-fME4gBUaYpKM13C6lfTHSE-qcgCLcBGAsYHQ/s320/Screenshot_9.png]]

Bisa dilihat pada gambar diatas bahwa kepemilikan owner dan group dari folder upload masih root.

7. Ganti kepemilikan owner dan group pada folder upload menggunakan perintah chown.

> chown BuckOne.sftp_server upload

[[https://1.bp.blogspot.com/-bvnTaRZz6qw/YBVaTcRJJWI/AAAAAAAAM8o/aHuXGQdAwnw8MkwunRfJVuMWbtCHr7guQCLcBGAsYHQ/s320/Screenshot_10.png]]

8. Tambahkan permission write pada user group menggunakan perintah chmod.

> chmod g+w upload

> ls -lah

[[https://1.bp.blogspot.com/-AOPho5Ub5AY/YBVaUPNeW5I/AAAAAAAAM8w/bB8fRcL0uZUqC7xDrfdULty0eg8sTE2XACLcBGAsYHQ/s320/Screenshot_13.png]]

Pada owner, group dan permission sudah berhasil diganti.

9. Kemudian buat backup-an dari sshd_config.

> cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup

[[https://1.bp.blogspot.com/-2SPOpL-JYlg/YBVaUCN6kaI/AAAAAAAAM80/etGyaIP3IAs9DczkwZ0_L97t6e2-Z7JIACLcBGAsYHQ/s320/Screenshot_14.png]]

10. Kemudian masuk ke sshd_config lalu konfigurasi seperti pada perintah dibawah ini.

> nano /etc/ssh/sshd_config

[[https://1.bp.blogspot.com/-Q79lS0TQidU/YBVaUERHetI/AAAAAAAAM84/n-TfQ1ZI8WIFOnAwPztk9Cd5mRqPKzwVwCLcBGAsYHQ/s320/Screenshot_15.png]]

> Match Group sftp_server
	  X11Forwarding no
	  AllowTcpForwarding no
	  ChrootDirectory /home
	  ForceCommand internal-sftp

[[https://1.bp.blogspot.com/-46n5lZ6E0Dk/YBVaUbILi7I/AAAAAAAAM9A/v1FyCWWIBE476xylxJyNNXmtVA9oNf5bwCLcBGAsYHQ/s320/Screenshot_16.png]]

11. Restart sshnya setelah di konfigurasi.

> systemctl ssh restart

[[https://1.bp.blogspot.com/-9WjcggL44io/YBVaUYIDm3I/AAAAAAAAM88/GH5V94OqHJELn45yM8HqPCjU_dUTGSVGwCLcBGAsYHQ/s0/Screenshot_17.png]]

12. Buka aplikasi winscp lalu login menggunakan user BuckOne (user owner), hostname bisa dilihat menggunakan if config.

[[https://1.bp.blogspot.com/-pc83QVDudpU/YBVaUvhnj3I/AAAAAAAAM9E/QCeZxp4YYukGokjcN4VuZoCVh_wjslnFgCLcBGAsYHQ/s320/Screenshot_18.png]]

13. Kemudian masuk ke folder /BuckOne/upload, lalu masukan file kedalamnya apakah berhasil.

[[https://1.bp.blogspot.com/-xm1bxWamPJg/YBVaViHYlCI/AAAAAAAAM9M/eFvd8KLj8pAnhxn-0dZbp-glAIPE3O9IwCLcBGAsYHQ/s320/Screenshot_19.png]]

Pada gambar diatas, proses transfer file berhasil karena user yang digunakan adalah user owner dari folder tersebut.

14. Login lagi menggunakan  user lain tetapi masih satu grup dengan user owner.

[[https://1.bp.blogspot.com/-jOIBBYB37MA/YBVaVjlGzRI/AAAAAAAAM9Q/r7SiT-SS04QRRQbhpH0OZPh6MXP4-gkZACLcBGAsYHQ/s320/Screenshot_20.png]]

15. Kemudian kirim file ke /BuckOne/upload.

[[https://1.bp.blogspot.com/-VRE3ymLNn_s/YBVaWEjTh2I/AAAAAAAAM9Y/JRRR2ktuxiACt9voO3mMd_LHeTiLkCoGACLcBGAsYHQ/s320/Screenshot_21.png]]

SFTP di user ini berhasil juga dikarenakan file tersebut masih satu grup dengan user ini dan user grup mendapatkan permission penuh atau rwx(read,write,execute)

16. Login lagi menggunakan user yang bukan owner dan grup.

[[https://1.bp.blogspot.com/-JvJw7JQHSI8/YBVaWLBRLRI/AAAAAAAAM9U/cdl-tuWX-bEVzdEtCHil5Kw1H8BDxvJKQCLcBGAsYHQ/s320/Screenshot_22.png]]

17. Kemudian coba untuk upload file pada /BuckOne/upload.

[[https://1.bp.blogspot.com/-q0KXVZpRkbI/YBVaWBaRFCI/AAAAAAAAM9c/0B3zQ4vqRrkWyd8IiGQcuh6aAzvgYyMigCLcBGAsYHQ/s320/Screenshot_23.png]]

Jika konfigurasi benar maka user tersebut tidak dapat mengirimkan file ke folder upload dikarenakan user other hanya mendapatkan permission read (melihat). 