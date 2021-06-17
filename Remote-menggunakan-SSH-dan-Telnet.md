[[https://1.bp.blogspot.com/-Jmagvf4a3r4/X09gAJtP1EI/AAAAAAAAHoA/E-8oM1fuIiEz_7EDMc9lqNRjnBV-w9gkACLcBGAsYHQ/s0/debian.jpg]]

### Telnet

protokol aplikasi yang digunakan di Internet atau jaringan area lokal untuk menyediakan fasilitas komunikasi berorientasi teks interaktif dua arah menggunakan koneksi terminal virtual.

### SSH

Secure Shell adalah kepanjangan dari SSH yang merupakan sebuah protokol jaringan kriptografi untuk komunikasi data yang aman, login antarmuka baris perintah, perintah eksekusi jarak jauh, dan layanan jaringan lainnya antara dua jaringan komputer.

# Hal yang perlu dilakukan sebelum konfigurasi remote SSH dan telnet

1. Sebelum di"start" pastikan adapter 1 adalah "bridge adapter".

[[https://1.bp.blogspot.com/-PEFFVWlVS0o/X99CBAiP-ZI/AAAAAAAAMjQ/Q0aTMg_tbmIWF3DmwWzeMnNvMvpe_EH3QCLcBGAsYHQ/w640-h522/11.png]]

2. Kemudian "start" virtual machine debian yang telah dibuat.

[[https://1.bp.blogspot.com/-aHMK-a0PvU0/X99CBxtVmWI/AAAAAAAAMjY/iy6H_U8X5-U3DU75THO8lMB-uN0vT4H9QCLcBGAsYHQ/w640-h358/13.png]]

3. Login dan gunakan super user.

[[https://1.bp.blogspot.com/-o4ZNJA5JvAE/X99CIyrbSKI/AAAAAAAAMlc/OEiHIlT3LzAN-JukS_T373u9AHohA7CEACLcBGAsYHQ/w640-h482/45.png]]

4. Lakukan installasi net tools terlebih dahulu.

[[https://1.bp.blogspot.com/-Iz0Vm7nMChA/X99CJeimWrI/AAAAAAAAMlk/7so-Tygj6nsYgmA2aeGhWyvrxcIfSHYtwCLcBGAsYHQ/w640-h34/47.png]]

5. Kemudian diintruksikan untuk memasukan file iso debiannya. Klik menu devices kemudian optical drive lalu cari file iso debian yang digunakan untuk mengisntall sebelumnya.

[[https://1.bp.blogspot.com/-Zr5YtkEhxeA/X99CJdbVJUI/AAAAAAAAMlo/tnBTMWWoiokKcFcKPRbCwX51bOQacjx5ACLcBGAsYHQ/w640-h178/48.png]]

[[https://1.bp.blogspot.com/-l4x_W0fgNUo/X99CJvLO3aI/AAAAAAAAMls/o-_IjWWaTd8t3wo0Zqu0DetbEAsl9gejwCLcBGAsYHQ/w640-h224/49.png]]

6. Tekan "enter" lalu tunggu sampai proses penginstallan selesai.

[[https://1.bp.blogspot.com/-3v8l-aq2SKA/X99CKKWr-nI/AAAAAAAAMl0/Lca_sonboQ4IqZGbIBVa8niFaVN7KoingCLcBGAsYHQ/w640-h122/50.png]]

7. Config "ifconfig" lalu cek ip pada enp0s3.

[[https://1.bp.blogspot.com/-EdrYIhKxmYI/X99CKA1y3oI/AAAAAAAAMl4/KKTMG2VpjTUXIsMAXThSDXB9zYy6YQ3lwCLcBGAsYHQ/w640-h260/51.png]]

8. Jika masih mendapatkan ip bawaan dari dhcp lakukan config "ifconfig enp0s3 192.168.10.1/29"

[[https://1.bp.blogspot.com/-4oR2zC_ylOM/X99CKgp_dWI/AAAAAAAAMl8/4uH4ylgE0GcJ_McSse3rQO0KZx53SSfvwCLcBGAsYHQ/w640-h28/52.png]]

9. Lalu lakukan config "ifconfig" lagi dan cek ip nya sudah diganti atau tidak.

[[https://1.bp.blogspot.com/-8GZtVh6jiZM/X99CKthirpI/AAAAAAAAMmA/bC2L5Cpxv8oAv81fezzVSvX_kYdF9gtbACLcBGAsYHQ/w640-h338/53.png]]

10. Selanjutnya lakukan reboot pada virtual machinenya.

[[https://1.bp.blogspot.com/-f4q31O9nCdk/X99CK2aG2gI/AAAAAAAAMmE/KKlQPdGx0X0KQaQKaLmxBg1yv0sJI289ACLcBGAsYHQ/w640-h54/54.png]]

11. Apabila virtual machine kembali pada awal proses penginstallan, lakukan lah beberapa hal berikut:

[[https://1.bp.blogspot.com/-QhltviIs7yg/X99CLe_tOJI/AAAAAAAAMmI/tBrNWwYq654kVPfqD0FAt6vKRSobWNyRQCLcBGAsYHQ/w640-h480/55.png]]

* Klik menu "Devices" lalu klik "Optical Drives" kemudian pilih "Remove disk from virtual drive" dan klik "Force mount".

[[https://1.bp.blogspot.com/-gb96mblEqTI/X99CLQBDBnI/AAAAAAAAMmM/Z4SHTPn-E4scSb415LEl2i-CAB-fLxJkwCLcBGAsYHQ/w640-h282/56.png]]

[[https://1.bp.blogspot.com/-zYGlC3zJZ0g/X99CLXrZ-4I/AAAAAAAAMmQ/m6YidAc8E-Ysu1pm8fmwgx9lwE_6z2jRACLcBGAsYHQ/w640-h482/57.png]]

* Selanjutnya pilih menu "machine" lalu klik "reset".

[[https://1.bp.blogspot.com/-xwuvRFGcFYw/X99CL4FFuTI/AAAAAAAAMmU/smmjOU2Q0qUw2jj4x4FF2nvlAJl9vAayACLcBGAsYHQ/w640-h374/58.png]]

12. Jika sudah kembali seperti normal maka lakukan login.

[[https://1.bp.blogspot.com/-QOhzQTrSvmI/X99CLwfJr8I/AAAAAAAAMmY/mbIUNjgLxFg9KHTBIdd-c9AnSoNh3qDBgCLcBGAsYHQ/w640-h296/59.png]]

### SSH

1. Lakukan penginstallan SSH

> apt-get install ssh

[[https://1.bp.blogspot.com/-xAyI1o0hXc0/YMtkYMGeEQI/AAAAAAAANO8/xOEZdBZAJ2In6ukzXA4lbb0c8_15NwBuwCLcBGAsYHQ/w640-h194/Screenshot_11.png]]

2. Kemudian masuk ke konfigurasi ssh dan lihat port yang digunakan.

> nano /etc/ssh/sshd_config

[[https://1.bp.blogspot.com/-ioqS5KCZbPg/YMtiHRLiZJI/AAAAAAAANNM/V-4wWTv4U7A1iuorkBNiFuZBQ3kDxtivQCLcBGAsYHQ/w640-h41/Screenshot_1.png]]

[[https://1.bp.blogspot.com/-Q9o7zssEiZ0/YMtiIEndEFI/AAAAAAAANNY/l-2koaNEyooBsssaXoB-9dkNvcPyMDcgACLcBGAsYHQ/w640-h302/Screenshot_3.png]]

3. Masih di dalam konfigurasi ssh, tambahkan PermitRootLogin Yes di bagian authentication.

[[https://1.bp.blogspot.com/-hupoLivHE_8/YMtiIanhZsI/AAAAAAAANNc/jmJJK58uIcsEVQ6NB3Mq1eVOLGNVd8FCgCLcBGAsYHQ/w640-h278/Screenshot_4.png]]

4. Kemudian restart layanan ssh.

> /etc/init.d/ssh restart

[[https://1.bp.blogspot.com/-D5kNuiPXL5U/YMtiIhpitSI/AAAAAAAANNg/sZNbFKfKMW4njeyTUqsVere9_5uY3rgzgCLcBGAsYHQ/w640-h86/Screenshot_5.png]]

5. Sebelum melakukan pengujian pastikan client sudah mendapatkan IP yang masih satu segment dengan SSH Server.

> ifconfig

[[https://1.bp.blogspot.com/-VnLiR_pYeE4/YMtiH6w1vcI/AAAAAAAANNU/8ufB7AjpMosTIPn0kre3Odn9-Ysi5ycvwCLcBGAsYHQ/w640-h314/Screenshot_10.png]]

6. Lakukan pengujian terhadap dengan memasukan IP Address yang dimiliki SSH Servernya.

> ssh -l arrafi 192.168.43.14

[[https://1.bp.blogspot.com/-mf4pLzPQXYY/YMtiJlEqnXI/AAAAAAAANNs/cu-LQLKlX14fhCswmY-3HpknZDbh_Ru6QCLcBGAsYHQ/w640-h236/Screenshot_8.png]]

Bisa dilihat pada gambar diatas kalau client sudah bisa login menggunakan SSH.

### Telnet

1. Lakukan penginstallan telnet

> apt-get install telnetd

[[https://1.bp.blogspot.com/-dARApd3bWeU/YMt6fZlcSbI/AAAAAAAANQA/vlqmHu-pTLc_ZG-RyN0W_PlnBj6QiDY5wCLcBGAsYHQ/w640-h30/Screenshot_12.png]]

2. Kemudian cek paket telnet untuk memastikan apakah paket telnetnya sudah terinstall atau belum. Pada ambar dibawah telnetnya sudah terinstall.

[[https://1.bp.blogspot.com/-jvwfFVDVZ6g/YMtifOryjdI/AAAAAAAANOM/E2I4w0LhebkhutFXYK1aWf-PEYY1oceZwCLcBGAsYHQ/w640-h94/Screenshot_1.png]]

3. Aktikan terlebih dahulu fitur telnet untuk melakukan remote telnet melalui windows masuk ke Apps & features > Turn Windows Features on or off > Telnet Client

[[https://1.bp.blogspot.com/-TELplleIx_A/YMtifSFZtCI/AAAAAAAANOQ/p4BDOPOvN6E6qzLa3cCUrQ-0DA6GyGvFgCLcBGAsYHQ/w640-h558/Screenshot_3.png]]

[[https://1.bp.blogspot.com/-VKfd7z3l1zU/YMtigtXQgZI/AAAAAAAANOc/ZPnoXdxXD_UE4Y2LCUD5WY2jag4A8krqACLcBGAsYHQ/w640-h478/Screenshot_4.png]]

[[https://1.bp.blogspot.com/-K6daMTihEvI/YMtigS1R4rI/AAAAAAAANOY/TYOChxcpHKYKTLf7UEetNKJfWSvbHVRVgCLcBGAsYHQ/w640-h572/Screenshot_5.png]]

4. Kemudian lakukan koneksikan dengan menggunakan nama host atau IP.

Hostname 

[[https://1.bp.blogspot.com/-fhfGMYq9UGc/YMtig9SeBfI/AAAAAAAANOg/zWMCZLU9cK4t45MEqsL3TJ2uKZHvYclLQCLcBGAsYHQ/w640-h288/Screenshot_6.png]]

IP

[[https://1.bp.blogspot.com/-VyLi1cCYN-c/YMtihdT3z-I/AAAAAAAANOk/09SAknnsS9UVVATwW04w9MFesLfSX_fLwCLcBGAsYHQ/w640-h282/Screenshot_7.png]]

* IP pada gambar diatas berbeda dengan sebelumnya berubah karen terjadi kesalahan dan pada akhirnya mengganti IP dengan konfigurasi ifconfig.


