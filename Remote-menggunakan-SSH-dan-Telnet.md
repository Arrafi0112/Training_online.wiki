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
