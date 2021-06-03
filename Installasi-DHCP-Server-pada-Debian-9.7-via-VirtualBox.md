[[https://1.bp.blogspot.com/-Jmagvf4a3r4/X09gAJtP1EI/AAAAAAAAHoA/E-8oM1fuIiEz_7EDMc9lqNRjnBV-w9gkACLcBGAsYHQ/s0/debian.jpg]]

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

[[https://1.bp.blogspot.com/-PEFFVWlVS0o/X99CBAiP-ZI/AAAAAAAAMjQ/Q0aTMg_tbmIWF3DmwWzeMnNvMvpe_EH3QCLcBGAsYHQ/w640-h522/11.png]]

2. Kemudian "start" virtual machine debian yang telah dibuat.

[[https://1.bp.blogspot.com/-aHMK-a0PvU0/X99CBxtVmWI/AAAAAAAAMjY/iy6H_U8X5-U3DU75THO8lMB-uN0vT4H9QCLcBGAsYHQ/w640-h358/13.png]]

3. Login dan gunakan super user.

[[https://1.bp.blogspot.com/-o4ZNJA5JvAE/X99CIyrbSKI/AAAAAAAAMlc/OEiHIlT3LzAN-JukS_T373u9AHohA7CEACLcBGAsYHQ/w640-h482/45.png]]

4. Lakukan installasi net tools terlebih dahulu.

[[https://1.bp.blogspot.com/-Iz0Vm7nMChA/X99CJeimWrI/AAAAAAAAMlk/7so-Tygj6nsYgmA2aeGhWyvrxcIfSHYtwCLcBGAsYHQ/w640-h34/47.png]]

5. Kemudian diintruksikan untuk memasukan file iso debiannya. Klik menu devices kemudian optical drive lalu cari file iso debian yang digunakan untuk mengisntall sebelumnya.

[[https://1.bp.blogspot.com/-Zr5YtkEhxeA/X99CJdbVJUI/AAAAAAAAMlo/tnBTMWWoiokKcFcKPRbCwX51bOQacjx5ACLcBGAsYHQ/s320/48.png]]

[[https://1.bp.blogspot.com/-l4x_W0fgNUo/X99CJvLO3aI/AAAAAAAAMls/o-_IjWWaTd8t3wo0Zqu0DetbEAsl9gejwCLcBGAsYHQ/s320/49.png]]

6. Tekan "enter" lalu tunggu sampai proses penginstallan selesai.

[[https://1.bp.blogspot.com/-3v8l-aq2SKA/X99CKKWr-nI/AAAAAAAAMl0/Lca_sonboQ4IqZGbIBVa8niFaVN7KoingCLcBGAsYHQ/s320/50.png]]

7. Config "ifconfig" lalu cek ip pada enp0s3.

[[https://1.bp.blogspot.com/-EdrYIhKxmYI/X99CKA1y3oI/AAAAAAAAMl4/KKTMG2VpjTUXIsMAXThSDXB9zYy6YQ3lwCLcBGAsYHQ/s320/51.png]]

8. Jika masih mendapatkan ip bawaan dari dhcp lakukan config "ifconfig enp0s3 192.168.10.1/29"

[[https://1.bp.blogspot.com/-4oR2zC_ylOM/X99CKgp_dWI/AAAAAAAAMl8/4uH4ylgE0GcJ_McSse3rQO0KZx53SSfvwCLcBGAsYHQ/s320/52.png]]

9. Lalu lakukan config "ifconfig" lagi dan cek ip nya sudah diganti atau tidak.

[[https://1.bp.blogspot.com/-8GZtVh6jiZM/X99CKthirpI/AAAAAAAAMmA/bC2L5Cpxv8oAv81fezzVSvX_kYdF9gtbACLcBGAsYHQ/s320/53.png]]

10. Selanjutnya lakukan reboot pada virtual machinenya.

[[https://1.bp.blogspot.com/-f4q31O9nCdk/X99CK2aG2gI/AAAAAAAAMmE/KKlQPdGx0X0KQaQKaLmxBg1yv0sJI289ACLcBGAsYHQ/s0/54.png]]

11. Apabila virtual machine kembali pada awal proses penginstallan, lakukan lah beberapa hal berikut:

[[https://1.bp.blogspot.com/-QhltviIs7yg/X99CLe_tOJI/AAAAAAAAMmI/tBrNWwYq654kVPfqD0FAt6vKRSobWNyRQCLcBGAsYHQ/s320/55.png]]

* Klik menu "Devices" lalu klik "Optical Drives" kemudian pilih "Remove disk from virtual drive" dan klik "Force mount".

[[https://1.bp.blogspot.com/-gb96mblEqTI/X99CLQBDBnI/AAAAAAAAMmM/Z4SHTPn-E4scSb415LEl2i-CAB-fLxJkwCLcBGAsYHQ/s320/56.png]]

[[https://1.bp.blogspot.com/-zYGlC3zJZ0g/X99CLXrZ-4I/AAAAAAAAMmQ/m6YidAc8E-Ysu1pm8fmwgx9lwE_6z2jRACLcBGAsYHQ/s320/57.png]]

* Selanjutnya pilih menu "machine" lalu klik "reset".

[[https://1.bp.blogspot.com/-xwuvRFGcFYw/X99CL4FFuTI/AAAAAAAAMmU/smmjOU2Q0qUw2jj4x4FF2nvlAJl9vAayACLcBGAsYHQ/s320/58.png]]

12. Jika sudah kembali seperti normal maka lakukan login.

[[https://1.bp.blogspot.com/-QOhzQTrSvmI/X99CLwfJr8I/AAAAAAAAMmY/mbIUNjgLxFg9KHTBIdd-c9AnSoNh3qDBgCLcBGAsYHQ/s320/59.png]]

13. kemudian login lagi menggunakan aplikasi putty [ini bersifat opsional]

[[https://1.bp.blogspot.com/-p674FgRmhI4/X99CMudYxWI/AAAAAAAAMmg/5XfrKBha6XU_sRnj7PYPx2e46bzwdOC0ACLcBGAsYHQ/s320/60.png]]

14. Lakukan config "nano /etc/apt/sources.list".

[[https://1.bp.blogspot.com/-FS1h18WKBQA/X99CMkwt-pI/AAAAAAAAMmk/e4K-FcFuUqQoxNQZnGgJpsZ9pm8PaMVFwCLcBGAsYHQ/s320/61.png]]

15. Sebelum mengisi di etc/apt/sources.list, cari dulu sourcesnya [link:https://www.linuxsec.org/2019/01/repo-lokal-debian-stretch.html]

[[https://1.bp.blogspot.com/-IhmvOn94FvE/X99CMkcGKrI/AAAAAAAAMmo/u0dytUnnIw0i8f8g-rWeBTRhA2tewXpsgCLcBGAsYHQ/s320/62.png]]

16. Bisa dipilih secara bebas pada penggunaan sourcesnya, jika sudah memilih sources lalu copy.

[[https://1.bp.blogspot.com/-8lnAHfDV6kI/X_BdDcAsp1I/AAAAAAAAMpk/27cRehB4GmYgnmweHlNCmGMWYhl0xAQPQCLcBGAsYHQ/s320/sources.list.png]]

17. Kembali lagi pada puttynya kemudian bisa langsung di paste dengan mengklik kanan pada mouse ( hanya bisa di putty, jika melalui debiannya harus ketik secara manual)

[[https://1.bp.blogspot.com/-IhmvOn94FvE/X99CMkcGKrI/AAAAAAAAMmo/u0dytUnnIw0i8f8g-rWeBTRhA2tewXpsgCLcBGAsYHQ/s320/62.png]]

18. Selanjutnya lakukan update dengan "apt-get update"

[[https://1.bp.blogspot.com/-FfFj8EOKjQQ/X99CNR01A-I/AAAAAAAAMms/RsGfqS6AR2sJn3BAugyuOx92ea_bOZdmACLcBGAsYHQ/s0/63.png]]

19. Tunggu hingga proses update selesai.

[[https://1.bp.blogspot.com/-Tji53Ny9jmo/X99CNu80x6I/AAAAAAAAMmw/0F3mS6i3R9IbJo0ZSFtxf5DXpSEQl_6PwCLcBGAsYHQ/s320/64.png]]

20. Lalu config "apt-get install isc-dhcp-ldap" untuk install DHCP servernya dan ketik "y" untuk melanjutkan prosesnya.

[[https://1.bp.blogspot.com/-BXPF0CyzFEQ/X99CNrBJ4mI/AAAAAAAAMm0/Gd-Sd5aIWOcWi2VlZJhT77iEUqzqL9BMwCLcBGAsYHQ/s320/65.png]]

21. Dan tunggu juga hingga proses selesai

[[https://1.bp.blogspot.com/-1N0JHkRbhGk/X99CNyl8mXI/AAAAAAAAMm4/hYjGq_AFMewbTwIxW3eIFF5CT5NWkS9kgCLcBGAsYHQ/s320/66.png]]

22. Pindah direktori ke /etc/dhcp dengan perintah "cd /etc/dhcp" lalu config "cp dhcpd.conf dhcpd.conf.backup" untuk membuat filenya.

[[https://1.bp.blogspot.com/-vAH19av2kE8/X99CODca9tI/AAAAAAAAMnA/rgoSRTNowZ48fDkD7ShP3sZKTvnvVPjxwCLcBGAsYHQ/s320/67.png]]

23. Kemudian buka file dhcpd.conf yang telah dibuat dengan perintah "nano dhcpd.conf"

[[https://1.bp.blogspot.com/-Xgbwcyq7_CU/X99COFOQX0I/AAAAAAAAMm8/0psntuZ01zgo7vzVyOEDuDBTUK_iMRfAACLcBGAsYHQ/s0/68.png]]

24. Selanjutnya cari "# A slighty different configuration for an internal subnet." lalu hapus semua hastag pada bagian itu kecuali yang atas dan lakukan vlsm sesuai perintah dibawah. Setelah itu "ctrl-x" dan save.

[[https://1.bp.blogspot.com/-9dfred_lcdE/X99COouJ1SI/AAAAAAAAMnE/QWp9hIpMRoUQzLmZFuHnZJYdlF2ow3fDwCLcBGAsYHQ/s320/69.png]]

25. buka file "etc/default/isc-dhcp-server" dengan perintah "nano' seperti pada sebelumnya.

[[https://1.bp.blogspot.com/-GwAgGmD350g/X99CO7dbg0I/AAAAAAAAMnM/424j3uOGsbkhkyhga7DU3z8ICOuNAm0bgCLcBGAsYHQ/s320/70.png]]

26. Pada "INTERFACESv4", masukanlah enp0s yang digunakan lalu "ctrl-x" dan save.

[[https://1.bp.blogspot.com/-meY3h8pT2gQ/X99CPOWQL3I/AAAAAAAAMnQ/s-Oz-Lt2sjAjhJcJDnKtbRHoToj-ZQThwCLcBGAsYHQ/s320/71.png]]

27. Kemudian buka file "etc/network/interfaces' dengan perintah 'nano".

[[https://1.bp.blogspot.com/-19qeGyEDg8o/X99CPTTO49I/AAAAAAAAMnU/76kuQetYVaM4nh-xXIeDUb2uuiD4yCrVwCLcBGAsYHQ/s320/72.png]]

28. Selanjutnya cek apa kah sudah terkonfigurasi seperti gambar dibawah? jika belum lakukan konfigurasi tersebut secara manual seperti gambar pada dibawah.

[[https://1.bp.blogspot.com/-nVfNijPFUOE/X99CPkUdI0I/AAAAAAAAMnY/XEdNk5tWtz8QbD4pTl9GvGWxTtCZLPP8QCLcBGAsYHQ/s320/73.png]]

29. Tutup puttynya dan lakukan login pada debian di virtual machinenya.

[[https://1.bp.blogspot.com/-ZRUKqbE4yhA/X99CP0Me0qI/AAAAAAAAMnc/uKpc5cPMOB85gHBURJlzq4zChxYRfWyGwCLcBGAsYHQ/s320/74.png]]

30. kemudian lakukan restart networking dengan perintah "/etc/init.d/networking restart"

[[https://1.bp.blogspot.com/-AiI1o6jI1kw/X99CQPXKpzI/AAAAAAAAMng/OZl6AACmCucVypQmYPYidh4nnrAjpLEMwCLcBGAsYHQ/s320/75.png]]

31. Buka file "/etc/resolv.conf" dengan perintah "nano"

[[https://1.bp.blogspot.com/-rgKR7ifGils/X99CQCTa6vI/AAAAAAAAMnk/gprlEa0-qo8fACO8xim9Hu81y4ZlEgpHwCLcBGAsYHQ/s320/76.png]]

32. Kemudian masukan name server sesuai gateway yang digunakan tadi.

[[https://1.bp.blogspot.com/-n3VV325pGmc/X99CQQzCSRI/AAAAAAAAMno/M0J4p4e5GzEgrumatKa-PQACp6iBdir0ACLcBGAsYHQ/s0/77.png]]

33. Selanjutnya lakukan restart pada sistem dhcp server dengan perintah "systemctl restart isc-dhcp-server"

[[https://1.bp.blogspot.com/-utZVwTltI8c/X99CQsbI2-I/AAAAAAAAMnw/fB-WTdcuJ0kjTcBXlnzv2a9f5XXtLwpKACLcBGAsYHQ/s320/79.png]]

34. Ubah "adapter 1" yang tadi "bridge adapter" menjadi "intnet" dan virtual machine yang menjadi clientnya juga menggunakan "intnet"

[[https://1.bp.blogspot.com/-3AbPv-rSWDY/X99CRe_LpJI/AAAAAAAAMn8/9UZtfkvSSG0TQ_tpBvZ1sqMM_Uwf0d48gCLcBGAsYHQ/s320/81.png]]

35. Mulai virtual machine pada clientnya lalu cek apakah sudah terkonfigurasi dhcp atau tidak, pada gambar dibawah menandakan bahwa client sudah mendapatkan ip dhcpnya.

[[https://1.bp.blogspot.com/-sMbUbfnhl1k/X99CSHVs7TI/AAAAAAAAMoE/obVAk_rZJiMBpibtUNvUwWSaw67Ff_PVQCLcBGAsYHQ/s320/84.png]]

Sekian dari saya, apa bila ada kesalahan mohon dimaafkan karena saya juga masih bejalar.

bye-bye~~~
