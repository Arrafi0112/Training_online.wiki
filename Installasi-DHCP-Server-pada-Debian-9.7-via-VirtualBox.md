Halo kawan kawan pada kali ini saya akan menjelaskan cara installasi DHCP Server pada debian 9.7

# Apa sih DHCP itu?
Dynamic Host Configuration Protocol adalah protokol yang berbasis arsitektur client/server yang dipakai untuk memudahkan pengalokasian alamat IP dalam satu jaringan.

Tanpanya, konfigurasi harus dilakukan secara manual pada setiap komputer supaya mendapatkan alamat IP yang berbeda. Hal ini tentu akan merepotkan dan menghabiskan banyak waktu, bukan? Terlebih jika konfigurasi dilakukan pada jaringan besar.

# Fungsi DHCP Server
Berikut ini beberapa fungsi DHCP server yang perlu Anda ketahui:

## 1. Mengelola dan Mendistribusikan Alamat IP
Secara umum, fungsi dari perangkat ini adalah untuk mengelola dan memudahkan distribusi alamat IP ke komputer client. Proses distribusi ini dapat dilakukan ke banyak perangkat sekaligus secara otomatis. Artinya, Anda tak perlu melakukan konfigurasi pada setiap komputer.

## 2. Mencegah IP Conflict
IP conflict terjadi akibat adanya dua perangkat yang memiliki alamat IP yang sama. Jika hal ini terjadi, perangkat tersebut tentu tak dapat terhubung dengan jaringan.

Dengan menggunakan perangkat ini, kesalahan dalam pembagian alamat IP dapat diminimalisir. Selain itu, dapat juga mengelola pembagian alamat IP dengan baik sehingga kemungkinan terjadi kesalahan sangat minim.

## 3. Memperbarui Alamat IP secara Otomatis
Alamat IP yang diberikan oleh server biasanya mempunyai masa pemakaian atau masa kadaluarsa. Jika, alamat IP masih digunakan tetapi masa pemakaian telah berakhir, Anda perlu memperbarui atau meminta alamat IP yang baru.

Dengan Dynamic Host Configuration Protocol, alamat IP dapat diperbarui kembali secara otomatis tanpa perlu mengkonfigurasi kembali.

## 4. Mendukung Penggunaan Kembali Alamat IP
Alamat IP yang pernah digunakan dapat digunakan kembali oleh komputer client. Namun, untuk menggunakan kembali, perlu dipastikan alamat IP sedang tidak digunakan oleh komputer lain.

Dynamic Host Configuration Protocol server akan membantu Anda mengecek apakah alamat IP sedang off dan bebas pakai. Sehingga alamat IP dapat digunakan kembali.

# Langkah-langkah

1. Sebelum di"start" pastikan adapter 1 adalah "bridge adapter".

2. Kemudian "start" virtual machine debian yang telah dibuat.

3. Lakuka installasi net tools terlebih dahulu.

4. Kemudian diintruksikan untuk memasukan file iso debiannya. Klik menu devices kemudian optical drive lalu cari file iso debian yang digunakan untuk mengisntall sebelumnya.

5. Tekan "enter" lalu tunggu sampai proses penginstallan selesai.

6. Config "ifconfig" lalu cek ip pada enp0s3.

7. Jika masih mendapatkan ip bawaan dari dhcp lakukan config "ifconfig enp0s3 192.168.10.1/29"

8. Lalu lakukan config "ifconfig" lagi dan cek ip nya sudah diganti atau tidak.

9. Selanjutnya lakukan reboot pada virtual machinenya.

10. Apabila virtual machine kembali pada awal proses penginstallan, lakukan lah beberapa hal berikut:

* Klik menu "Devices" lalu klik "Optical Drives" kemudian pilih "Remove disk from virtual drive" dan klik "Force mount".

* Selanjutnya pilih menu "machine" lalu klik "reset".

11. Jika sudah kembali seperti normal maka lakukan login.

12. kemudian login lagi menggunakan aplikasi putty [ini bersifat opsional]

13. Lakukan config "nano /etc/apt/sources.list".

14. Sebelum mengisi di etc/apt/sources.list, cari dulu sourcesnya [link:https://www.linuxsec.org/2019/01/repo-lokal-debian-stretch.html]

15. Bisa dipilih secara bebas pada penggunaan sourcesnya, jika sudah memilih sources lalu copy.

16. Kembali lagi pada puttynya kemudian bisa langsung di paste dengan mengklik kanan pada mouse ( hanya bisa di putty, jika melalui debiannya harus ketik secara manual)

17. Selanjutnya lakukan update dengan "apt-get update"

18. Tunggu hingga proses update selesai.

19. Lalu config "apt-get install isc-dhcp-ldap" untuk install DHCP servernya dan ketik "y" untuk melanjutkan prosesnya.

20. Dan tunggu juga hingga proses selesai

21. Pindah direktori ke /etc/dhcp dengan perintah "cd /etc/dhcp" lalu config "cp dhcpd.conf dhcpd.conf.backup" untuk membuat filenya.

22. Kemudian buka file dhcpd.conf yang telah dibuat dengan perintah "nano dhcpd.conf"

23. Selanjutnya cari "# A slighty different configuration for an internal subnet." lalu hapus semua hastag pada bagian itu kecuali yang atas dan lakukan vlsm sesuai perintah dibawah. Setelah itu "ctrl-x" dan save.

24. buka file "etc/default/isc-dhcp-server" dengan perintah "nano' seperti pada sebelumnya.

25. Pada "INTERFACESv4", masukanlah enp0s yang digunakan lalu "ctrl-x" dan save.

26. Kemudian buka file "etc/network/interfaces' dengan perintah 'nano".

27. Selanjutnya cek apa kah sudah terkonfigurasi seperti gambar dibawah? jika belum lakukan konfigurasi tersebut secara manual seperti gambar pada dibawah.

28. Tutup puttynya dan lakukan login pada debian di virtual machinenya.

29. kemudian lakukan restart networking dengan perintah "/etc/init.d/networking restart"

30. Buka file "/etc/resolv.conf" dengan perintah "nano"

31. Kemudian masukan name server sesuai gateway yang digunakan tadi.

32. Selanjutnya lakukan restart pada sistem dhcp server dengan perintah "systemctl restart isc-dhcp-server"

33. Ubah "adapter 1" yang tadi "bridge adapter" menjadi "intnet" dan virtual machine yang menjadi clientnya juga menggunakan "intnet"

34. Mulai virtual machine pada clientnya lalu cek apakah sudah terkonfigurasi dhcp atau tidak, pada gambar dibawah menandakan bahwa client sudah mendapatkan ip dhcpnya.

Sekian dari saya, apa bila ada kesalahan mohon dimaafkan karena saya juga masih bejalar.

bye-bye~~~
