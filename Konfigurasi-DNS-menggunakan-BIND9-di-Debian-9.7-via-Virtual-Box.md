[[https://1.bp.blogspot.com/-Jmagvf4a3r4/X09gAJtP1EI/AAAAAAAAHoA/E-8oM1fuIiEz_7EDMc9lqNRjnBV-w9gkACLcBGAsYHQ/s0/debian.jpg]]

# Apa itu DNS

DNS (Domain Name Server) adalah sebuah sistem yang menghubungkan Uniform Resource Locator (URL) dengan Internet Protocol Address (IP Address). sistem yang meringkas pekerjaan ini untuk Anda. Kini, Anda tinggal mengingat nama domain dan memasukkannya dalam address bar.

# Fungsi DNS 

Dari penjelasan apa itu DNS, Anda pasti sudah bisa mengira-ngira bagaimana sebetulnya DNS berfungsi. Namun, supaya lebih jelas, berikut kami jabarkan tiga fungsi DNS:

1. Meminta informasi IP Address sebuah website berdasarkan nama domain;
2. Meminta informasi URL sebuah website berdasarkan IP Address yang dimasukkan;
3. Mencari server yang tepat untuk mengirimkan email.

# Apa hubungannya dengan BIND/BIND9

server DNS yang paling umum digunakan di Internet, khususnya pada sistem operasi bertipe Unix yang secara de facto merupakan standar.

# Langkah-langkah

1. Lakukan Update pada repository di Linux Debian yang digunakan

> apt-get update

[[https://1.bp.blogspot.com/-lmr7BxzvsvA/YA2S6Vf20aI/AAAAAAAAM2U/D91GPLs3wVcUW8ZSvY0xQcKrzaTVqipkQCLcBGAsYHQ/s320/1.png]]

2. Kemudian download BIND9-Nya.

> apt-get install bind9

[[https://1.bp.blogspot.com/-P6lVpWaNd38/YA2S8UcSHkI/AAAAAAAAM24/kgTQaYompxY0nnZiGpk7Flzh7j_11h2SwCLcBGAsYHQ/s320/2.png]]

3. Setelah berhasil di install masuk ke folder bind lalu lihat isi foldernya.

> cd /etc/bind

> ls -lah

[[https://1.bp.blogspot.com/-02Ei-jeeg_s/YA2S9q9aaRI/AAAAAAAAM3Y/EqWXAt9cndMZg-4DarQpgSA4uUN9c4xJQCLcBGAsYHQ/s320/3.png]]

4. Masuk ke konfigurasi hostname dan tambahkan pada belakang hostname-nya menggunakan .com dan ini digunakan sebagai nama DNS-Nya.

> nano /etc/hostname

[[https://1.bp.blogspot.com/-T8rMbc249V4/YA2S91qPHDI/AAAAAAAAM3c/Jsk9CmoIUEUmMNXmvq-mHJHKggc4hRi9gCLcBGAsYHQ/s320/4.png]]

> arrafi.com (nama DNS)

[[https://1.bp.blogspot.com/-UjMJ8l5Ys4o/YA2S94RCYWI/AAAAAAAAM3g/csT40UUigLIPbPDJn5hK-Sp8MAGkzSGkwCLcBGAsYHQ/s320/5.png]]

5. Masuk ke konfigurasi hosts dan tambahkan IP yang digunakan dan masukan DNS serta menggunakan tanda "www"

> nano /etc/hosts

[[https://1.bp.blogspot.com/-GQ6afgGmP5w/YA2S-MNQZaI/AAAAAAAAM3k/2vZ_3NGmzU0jP8MqpjD5nZvllCcuddZIACLcBGAsYHQ/s320/6.png]]

> 192.168.43.147	arrafi.com www

[[https://1.bp.blogspot.com/-n6wjh85w_PE/YA2S-aTQLMI/AAAAAAAAM3s/0F7dagctvVQby8GBz9xnpwbNUQo5hGezQCLcBGAsYHQ/s320/7.png]]

6. Lakukan konfigurasi pada "named.conf.default-zones" lalu tambahkan IP dan DNS, perhatikan pada konfigurasi file db nya karena itu kan menjadi nama file dari konfigurasi ini. Contoh seperti pada gambar dibawah.

> nano named.conf.default-zones

[[https://1.bp.blogspot.com/-UxuT_22wfQM/YA2S-eYx9iI/AAAAAAAAM3o/bQLE8TMkEVgjG0IRQi3wy1SdsMJm0AOSACLcBGAsYHQ/s320/8.png]]

> zone "43.168.192.in-addr.arpa" {
	type master;
	file "/etc/bind/db.192";
};

zone "arrafi.com" {
	type master;
	file "/etc/bind/db.arrafi.com";
};

[[https://1.bp.blogspot.com/-mZ4H2fKvlrs/YA2S-un8JOI/AAAAAAAAM3w/1pWdWmtZFTEdK3MqoUINU43CYL_0bEHlQCLcBGAsYHQ/s320/9.png]]

7. Kemudian buat folder untuk konfigurasi yang sebelumnya.

> cp db.127 db.192

> cp db.local db.arrafi.com

[[https://1.bp.blogspot.com/-O8kEdoaBjAQ/YA2S6dlN7qI/AAAAAAAAM2Q/KtCZdn21Qo8GkzuV-XpOQVufLsrQO6VAwCLcBGAsYHQ/s320/10.png]]

8. Lakukan konfigurasi pada db.192 dengan mengganti "local.host" menjadi "arrafi.com" (nama DNS) kemudian pada line terakhir dibagian pojok kanan bawah masukan IP segment terakhir.

> nano db.192

[[https://1.bp.blogspot.com/-mxmQSwBR7gI/YA2S6a3uuTI/AAAAAAAAM2Y/6aGf_DGqfy89OKFjf6QXqJinrDEYqrcqQCLcBGAsYHQ/s320/11.png]]

[[https://1.bp.blogspot.com/-gS6-8QaYnRE/YA2S9QPlKnI/AAAAAAAAM3U/c82c-xHxGtYo_r4ui7NYoGqG8M-_-GoSgCLcBGAsYHQ/s320/24.png]]

9.  Lakukan hal sama pada db.arrafi.com. Diline terakhir masukan IP DNS.

> nano db.arrafi.com

[[https://1.bp.blogspot.com/-fu8cB1GS0hg/YA2S7IggwZI/AAAAAAAAM2k/ymrBsPWBP9o2IHyHgFNQ4ILV4amNECm5gCLcBGAsYHQ/s320/14.png]]

[[https://1.bp.blogspot.com/-552HoJuvARo/YA2S7S14wrI/AAAAAAAAM2o/8YuL5r4yrrAE7Yax_JXNRrMmcTq7onPDgCLcBGAsYHQ/s320/15.png]]

10. Kemudian masuk ke konfigurasi resolv lalu tambahkan search dan nama server-nya.

> nano /etc/resolv.conf

[[https://1.bp.blogspot.com/-mA4h_qJS6Ks/YA2S7oAwqWI/AAAAAAAAM2w/t62MVWOufOA1vOqRfdkXwxIf1CG6-FtxACLcBGAsYHQ/s320/16.png]]

> search arrafi.com
name server 192.168.43.147

[[https://1.bp.blogspot.com/-AVoQT899bD4/YA2S7o2UOWI/AAAAAAAAM2s/hBg_S1I_ibcQukwJ86d5Quh0UHEQxuPQgCLcBGAsYHQ/s320/17.png]]

11. Konfigurasi pada file "named/conf.options", dibagian fowarders hilangkan semua tanda pagar lalu tambahkan gateway dari IP DNS. konfigurasi ini bertujuan agar client mendapatkan akses internet.

> nano named.conf.options

[[https://1.bp.blogspot.com/-6a_Re1dF8Ik/YA2S8zBhnxI/AAAAAAAAM3E/mutzgYscdqAhdXVFVZkmKWinGRgow1QgACLcBGAsYHQ/s320/21.2.png]]

[[https://1.bp.blogspot.com/-Rky7t0nUaeE/YA2S9NHWqwI/AAAAAAAAM3M/u00pf5Qo1AkruRNJxFIyTU7-oqErTdPGQCLcBGAsYHQ/s320/22.png]]

12. Lakukan restart pada bind.

> /etc/init.d/bind9 restart

[[https://1.bp.blogspot.com/-0L_Fd37CI9s/YA2S8CgEPQI/AAAAAAAAM20/saaaQNzpdnU9eIPpLuU-NHguFcLsT-4SgCLcBGAsYHQ/s320/18.png]]

### Test DNS

13. Lakukan pengecekan port, apakah IP DNSnya ter-listen atau tidak. Pada gambar dibawah ada IP DNS serta port 53 / port DNS yang sudah ter-listen.

> netstat -tulpen

[[https://1.bp.blogspot.com/-DCwyClIxlgE/YA2S8XMNqSI/AAAAAAAAM28/-kzQvm7lUkEIGUiPVY5wvzbau3sRpagEACLcBGAsYHQ/s320/19.png]]

14. Kemudian test DNS nya dengan menggunakan arrafi.com, pada gambar dibawah DNSnya berhasil.

> nslookup arrafi.com

[[https://1.bp.blogspot.com/-8z_AMZutxRk/YA2S8gq3-fI/AAAAAAAAM3A/rz4BZIRcAYUAccuIK3oJgBIwmo3ZJ_jYQCLcBGAsYHQ/s320/20.png]]

15. Setelah itu gunakan IP untu testingnya, jika hasil sesuai pada gambar dibawah maka DNS menggunakan IP berhasil.

> nslookup 192.168.43.147

[[https://1.bp.blogspot.com/-8TfWApFjwYQ/YA2S8_KdB_I/AAAAAAAAM3I/QndzPTWMqBc0yv9bGcd7MuEGwxQ_rBb5wCLcBGAsYHQ/s320/21.png]]

16. Kemudian ping ke google, jika berhasil maka client DNS bisa mengakses koneksi internet dan DNS sudah berhasil terkonfigurasi.

> ping google.com

[[https://1.bp.blogspot.com/-5QNIfq1YCRU/YA2S9LHOpMI/AAAAAAAAM3Q/-jQhLDF9VH4u48iIjt1J-PsttTn_dJZlgCLcBGAsYHQ/s320/23.png]]