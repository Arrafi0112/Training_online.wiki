# Apa itu FTP

FTP(file transfer protocol) adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer, sehingga user dapat mengirimkan file ke komputer (download) atau mengirimkan file ke server (upload).

# Kenapa menggunakan ProFTPD

Karena ProFTPD(Pro FTP Daemon) merupakan sebuah aplikasi yang berguna untuk melakukan transfer data atau biasa dikenal FTP, juga sebagai perangkat lunak bebas dan sumber terbuka, kompatibel dengan sistem mirip Unix dan Microsoft Windows (via Cygwin).

# Lalu hubungan dengan WinSCP itu apa?

WinSCP adalah alat transfer file gratis untuk windows yang mendukung FTP, SFTP dan SCP. Bisa dibilang untuk memcobanya FTPnya menggunakan aplikasi WinSCP.

# Langkah-langkah 

1. Start virtual machinenya lalu login menggunakan akun root atau super user.

[[https://1.bp.blogspot.com/--3ITXdw0T9Q/X_RiokyMkCI/AAAAAAAAMqo/SvenjH7Qwy0rMn9GQOFzL25KFQ0f9x8XACLcBGAsYHQ/s320/13.png]]

2. Sebelum menginstall ProFTPDnya, update dulu repository debiannya.

> apt-get update

[[https://1.bp.blogspot.com/-6s7IXldlwTM/YAPIUS-u0yI/AAAAAAAAMvk/GWgB9VwRM2wWajfD5LFba6ejVLpuwW4dgCLcBGAsYHQ/s320/Screenshot_1.png]]

3. setelah berhasil di update, lakukan penginstalan aplikasi ProFTPD

> apt install proftpd

[[https://1.bp.blogspot.com/-fR7W-hAmIVk/YAPIU34ie8I/AAAAAAAAMvs/G-PPySD6NSEgr8ky-GF7M6w5cJBMzKgzgCLcBGAsYHQ/s320/Screenshot_2.png]]

4. Cek versi dari aplikasi proftpd yang baru saja di install agar mudah mencari kunci masalah apabila terjadi kesalahan.

> proftpd -v

[[https://1.bp.blogspot.com/-ufDVR3QKbYg/YAPIU-7uB3I/AAAAAAAAMvw/4CdOzar-ZcMCm5rd8vDPxefimPzH4eS3wCLcBGAsYHQ/s320/Screenshot_3.png]]

5. Selanjutnya tambahkan user baru lalu buat juga password untuk user tersebut

> adduser pongo(nama user)

[[https://1.bp.blogspot.com/-giqSBJMmmS4/YAPIVClSZDI/AAAAAAAAMv0/o3x-U5dWWtgpM737TsSnw1UZMYSLxWk3ACLcBGAsYHQ/s320/Screenshot_4.png]]

6. Ketika membuat user baru akan ditanya mengenai informasi tentang user tersebut, hal ini bersifat optional bisa diisi atau dilewati.

[[https://1.bp.blogspot.com/-pZqeiU1Ia9Q/YAPIVEWe3SI/AAAAAAAAMv4/JRzs8VijX703I0onKr1mvnR6QHuF4lh2ACLcBGAsYHQ/s320/Screenshot_5.png]]

7. Kemudian buat group baru, tujuan group ini adalah hanya orang yang didalam group ini saja yang dapat mengakses ftp tersebut dan tambahkan user yang baru dibuat itu ke dalam group tadi.

> useradd training(nama group)

[[https://1.bp.blogspot.com/-j9EpJzA-5Ug/YAPsS6LnafI/AAAAAAAAMx8/OQVWLKyWU4QvyRtda1XO67MT2eg5UfpvQCLcBGAsYHQ/s320/1.png]]

> useradd pongo training

[[https://1.bp.blogspot.com/-51ECSDeonEk/YAPsTiHMUpI/AAAAAAAAMyE/ClLbD3hGj6Y1MxlSoy2_2QKSGdlLS-cCgCLcBGAsYHQ/s320/2.png]]

8. Selanjutnya buat folder untuk menjadi wadah file yang akan di bagikan.

> mkdir -p server(nama folder)

[[https://1.bp.blogspot.com/-zJXK3oo-mNk/YAPvzoFIkuI/AAAAAAAAMzA/gCDFcagN5jcU4LZiwZA17_RJcXSg5bM4wCLcBGAsYHQ/s320/Screenshot_13.png]]

9. Hapus dulu akun user ftp.

> userdel ftp

[[https://1.bp.blogspot.com/-Pme2U_GWFcI/YAPInYpnvTI/AAAAAAAAMw0/WXXGE0r1JrMrhytZvNkszoxr2SQgx5YxACLcBGAsYHQ/s320/Screenshot_1.png]]

10. kemudian tambahkan user yang baru dibuat tadi sebagai user ftp.

> useradd -d /share/ ftp

[[https://1.bp.blogspot.com/-LKZZyU6Rq9A/YAPvztq0dFI/AAAAAAAAMzE/ehS2BGra5FEyddkrLTtZOi_GijC_T0RBQCLcBGAsYHQ/s320/Screenshot_12.png]]

11. Masuk ke konfigurasi proftpd.conf

> nano /etc/proftpd/proftpd.conf

[[https://1.bp.blogspot.com/-XYcQJ-o6eWE/YAPsT-HN3II/AAAAAAAAMyQ/6oThzSSxgwI9ql23ARF6voqopLgxRtbWACLcBGAsYHQ/s320/5.png]]

12. Kemudian pada Document root tambahkan lokasi file yang nanti akan menjadi wadah ftp dan jangan lupa untuk menghilangkan tanda # pada document rootnya.

[[https://1.bp.blogspot.com/-5EyPrdvAEhQ/YAPIoLD2QgI/AAAAAAAAMxA/io2K-KC7CAws8nyZiul-laB_0ufVS9njgCLcBGAsYHQ/s320/Screenshot_5.png]]

13. Kemudian lakukan konfigurasi pada hak aksesnya.

> chmod 755 /home/pongo/server

[[https://1.bp.blogspot.com/-kHkGCcF8oVw/YAPInvd7cxI/AAAAAAAAMw4/o9Yp927ZRSwFrGy7VAWdaszuNTHTwTvfQCLcBGAsYHQ/s320/Screenshot_3.png]]

14. Restart layanan proftpd yang sedang berjalan.

> service proftpd restart

[[https://1.bp.blogspot.com/-QfM6DEDZASc/YAPsUIAgqMI/AAAAAAAAMyY/U_luNCNd4As36baA1FHiRHESYQ4VYB8mACLcBGAsYHQ/s320/7.png]]

15. Buka aplikasi WinSCP lalu masukan ip/hostname, nama user, password dan pastikan protocolnya adalah ftp.

[[https://1.bp.blogspot.com/-8fB5g2hikng/YAPIVo4R72I/AAAAAAAAMwA/1KboiV93bTQRLzS8zLKzW5ajp-5-0w9TwCLcBGAsYHQ/s320/Screenshot_7.png]]

16. login jika sudah , maka tampilan akan seperti pada gambar dibawah.

[[https://1.bp.blogspot.com/-pDBu2v_WbWs/YAPIop45heI/AAAAAAAAMxI/M7e3VRJfVqQtyymdB4ix4lzyBdmLICETQCLcBGAsYHQ/s320/Screenshot_7.png]]

17. Selanjutnya kita test melalui browser dan login dengan akun ftp tadi.

> ftp://192.168.43.147(ip yang digunakan)

[[https://1.bp.blogspot.com/-pgVpyT_L2Ic/YAPIpFLQwII/AAAAAAAAMxU/8tjAXkXs3ZEz-n4fZ0fZwYqia4axpOxIACLcBGAsYHQ/s320/Screenshot_9.png]]

18. Jika konfigurasi benar maka tampilan akan seperti pada gambar dibawah.

[[https://1.bp.blogspot.com/-uwXwrn0Nxmo/YAPIoFElX7I/AAAAAAAAMxE/dkY6KkNmYvo_ORtq6V4ZQbZSRlZZ90VnQCLcBGAsYHQ/s320/Screenshot_4.png]]
