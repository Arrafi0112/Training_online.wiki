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

2. Kemudian download BIND9-Nya.

> apt-get install bind9

3. Setelah berhasil di install masuk ke folder bind lalu lihat isi foldernya.

> cd /etc/bind

> ls -lah

4. Masuk ke konfigurasi hostname dan tambahkan pada belakang hostname-nya menggunakan .com dan ini digunakan sebagai nama DNS-Nya.

> nano /etc/hostname

> arrafi.com

5. Masuk ke konfigurasi hosts dan tambahkan IP yang digunakan dan masukan DNS serta menggunakan tanda "www"

> nano /etc/hosts

> 192.168.43.147	arrafi.com www

6. Lakukan konfigurasi pada "named.conf.default-zones" lalu tambahkan IP dan DNS, perhatikan pada konfigurasi file db nya karena itu kan menjadi nama file dari konfigurasi ini. Contoh seperti pada gambar dibawah.

> nano named.conf.default-zones

> zone "43.168.192.in-addr.arpa" {
	type master;
	file "/etc/bind/db.192";
};

zone "arrafi.com" {
	type master;
	file "/etc/bind/db.arrafi.com";
};

7. Kemudian buat folder untuk konfigurasi yang sebelumnya.

> cp db.127 db.192

> cp db.local db.arrafi.com

8. Lakukan konfigurasi pada db.192 dengan mengganti "local.host" menjadi "arrafi.com" (nama DNS) kemudian pada line terakhir dibagian pojok kanan bawah masukan IP segment terakhir.

> nano db.192

9.  Lakukan hal sama pada db.arrafi.com. Diline terakhir masukan IP DNS.

> nano db.arrafi.com

10. Kemudian masuk ke konfigurasi resolv lalu tambahkan search dan nama server-nya.

> nano /etc/resolv.conf

> search arrafi.com
name server 192.168.43.147

11. Konfigurasi pada file "named/conf.options", dibagian fowarders hilangkan semua tanda pagar lalu tambahkan gateway dari IP DNS. konfigurasi ini bertujuan agar client mendapatkan akses internet.

> nano named.conf.options

12. Lakukan restart pada bind.

> /etc/init.d/bind9 restart

### Test DNS

13. Lakukan pengecekan port, apakah IP DNSnya ter-listen atau tidak. Pada gambar dibawah ada IP DNS serta port 53 / port DNS yang sudah ter-listen.

> netstat -tulpen

14. Kemudian test DNS nya dengan menggunakan arrafi.com, pada gambar dibawah DNSnya berhasil.

> nslookup arrafi.com

15. Setelah itu gunakan IP untu testingnya, jika hasil sesuai pada gambar dibawah maka DNS menggunakan IP berhasil.

> nslookup 192.168.43.147

16. Kemudian ping ke google, jika berhasil maka client DNS bisa mengakses koneksi internet dan DNS sudah berhasil terkonfigurasi.

> ping google.com
