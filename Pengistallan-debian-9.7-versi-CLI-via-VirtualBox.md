Halo kawan kawan pada kali ini saya akan menjelaskan cara penginstallan sistem operasi debian menggunakan aplikasi virtualbox, sebelum memulainya saya akan menjelaskan tentang beberapa hal yang terkait dengan materi kali ini.

#  Apa itu debian?
Debian adalah sistem operasi komputer yang tersusun dari paket-paket perangkat lunak yang dirilis sebagai perangkat lunak bebas dan terbuka dengan lisensi mayoritas GNU General Public License dan lisensi perangkat lunak bebas lainnya.

Versi pertamanya diluncurkan pada 1996. Sistem operasi yang satu ini memiliki keunikan pada nama kodenya yang diambil dari karakter di film Toy Story seperti Buzz, Rex, Bo, dan lain-lain.

#  CLI itu apa sih?
CLI adalah program yang memungkinkan pengguna mengetik perintah teks yang memerintahkan komputer untuk melakukan tugas tertentu, CLI itu akronim dari Command line interface.

# VirtualBox
VirtualBox adalah perangkat lunak virtualisasi, yang dapat digunakan untuk mengeksekusi sistem operasi "tambahan" di dalam sistem operasi "utama". Sebagai contoh, jika seseorang mempunyai sistem operasi MS Windows yang terpasang di komputernya, maka seseorang tersebut dapat pula menjalankan sistem operasi lain yang diinginkan di dalam sistem operasi MS Windows.

# Alat-alat yang digunakan pada penginstallan debian 9.7
* VirtualBox
* Iso debian 9.7

# Langkah-langkah penginstallan
1. Buka aplikasi VirtualBoxnya 

[[https://www.blogger.com/blog/post/edit/4556548630892810080/4846770320353074432#]]

2. Kemudian buat virtual machine yang baru

3. Berinama filenya selanjutnya pastikan tipenya adalah "linux" dan versinya adalah "debian" 32/64 bitnya itu tergantung spesifikasi device yang digunakan.

4. Atur penggunaan RAMnya menjadi 1 GB saja karena kita hanya menginstall tampilan CLI.

5. Selanjutnya pilih opsi "Create a virtual hard disk now"

6. Pada pilihan "Hard disk file type" Lalu klik opsi "VDI (Virtual Disk Image)"

7. Kemudian pilih "dynamical allocated"

8. Gunakan ukuran 20 GB untuk ukuran maksimal VDI-nya lalu klik create

9. Setelah itu masuk ke pengaturan pada virtual machine yang baru dibuat tadi.

10. Masuk ke menu storage kemudian klik yang empty lalu klik gambar disk dan masukan iso debian yang akan digunakan.

11. Masuk ke menu network dan pada adapter 1 gunakan "bridge adapter".

12. Kemudian pada adapter 2 gunakan "internal network".

13. Lalu start.

14. Pada pilihan pertama pilih "install"

15. Kemudian pada bahasa pilih bahasa inggris.

16. Pada pilihan lokasi klik other lalu klik asia dan cari nama negara indonesia.

17. Pada konfigurasi lokal pilih saja negara "united states".

18. Dan pada konfigurasi keyboard gunakan "american english".

19. Pada konfigurasi network gunakan saja "enp0s3".

20. Kemudian masukan nama untuk hostnamenya.

21. Pada domain name dilewati saja atau apabila sudah punya bisa dimasukan.

22. Masukan root password.

23. Lalu lakukan verifikasi root password dengan mengetiknya lagi

24. Masukan nama untuk fullname user.

25. Selanjutnya masukan nama untuk usernamenya.

26. Masukan password untuk akun yang akan dibuat.

27. Kemudian lakukan verifikasi password dengan mengetiknya kembali.

28. Pilih zona waktu, harus sesuai dengan lokasi anda.

29. Pada partition disk, pilih "Guided - use entire disk"

30. Langsung tekan *enter* saja jika pilihannya sesuai pada gambar dibawah.

31. Selanjutnya pilih "recommended for new user"

32. Lalu pilih "Finish partitioning and write changes to disk"

33. Dan pilih yes untuk mengakhiri pengaturan partisi disk

34. Kemudian jika keluar menu "scan another dvd/cd", "network mirror" dan "use package survey" pilih saja "no"

35. Pada pemilihan penggunaan software pilih "SSH server" dan "standard system utilities"

36. Pilih yes pada opsi grub boot loader.

37. pilih saja /dev/sda untuk grub boot loadernya.

38. terakhir pilih saja "continue" jika pengistallan selesai.

Sekian materi dari saya, bila ada kesalahan mohon dimaafkan karena saya juga masih belajar.

### bye - bye