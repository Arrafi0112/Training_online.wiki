[[https://1.bp.blogspot.com/-Jmagvf4a3r4/X09gAJtP1EI/AAAAAAAAHoA/E-8oM1fuIiEz_7EDMc9lqNRjnBV-w9gkACLcBGAsYHQ/s0/debian.jpg]]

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

[[https://1.bp.blogspot.com/-tDbMT3MHeMY/X99CBPZTMPI/AAAAAAAAMjI/TxZXH82nbJsR2xDRTzw7iJy3RiX50maYQCLcBGAsYHQ/s0/1.png]]

2. Kemudian buat virtual machine yang baru

[[https://1.bp.blogspot.com/-Mx9OKf2v_Cc/X99CDa3IGKI/AAAAAAAAMj0/wOMnlT3ENK8sCw70AQlXlyDYkrw635WdQCLcBGAsYHQ/s320/2.png]]

3. Berinama filenya selanjutnya pastikan tipenya adalah "linux" dan versinya adalah "debian" 32/64 bitnya itu tergantung spesifikasi device yang digunakan.

[[https://1.bp.blogspot.com/-raiUrOwur6s/X99CFkI5h2I/AAAAAAAAMkg/W7MPlqUW1Owlr_gDytcqMnj4OhAK-chJwCLcBGAsYHQ/s320/3.png]]

4. Atur penggunaan RAMnya menjadi 1 GB saja karena kita hanya menginstall tampilan CLI.

[[https://1.bp.blogspot.com/-G80QED5EZfo/X99CHva23TI/AAAAAAAAMlE/T40DMrIZ_SMeaxBBSGAXMODV3Cm3wEX-ACLcBGAsYHQ/s320/4.png]]

5. Selanjutnya pilih opsi "Create a virtual hard disk now"

[[https://1.bp.blogspot.com/-wFe_xtUe9tc/X99CJ5KQpQI/AAAAAAAAMlw/ScOYVFoMmHECdICySvv5DucegADSKRr3ACLcBGAsYHQ/s320/5.png]]

6. Pada pilihan "Hard disk file type" Lalu klik opsi "VDI (Virtual Disk Image)"

[[https://1.bp.blogspot.com/-6_V2UM8wpLM/X99CMImOFcI/AAAAAAAAMmc/PLiQBp7F6NM_vmJbd55WXTg1QEG8sBdrgCLcBGAsYHQ/s320/6.png]]

7. Kemudian pilih "dynamical allocated"

[[https://1.bp.blogspot.com/-lphcTFej03s/X99CO1xkw4I/AAAAAAAAMnI/gjAKD0tNgY8oq01wOq-Fj6BuBg0rPqWPQCLcBGAsYHQ/s320/7.png]]

8. Gunakan ukuran 20 GB untuk ukuran maksimal VDI-nya lalu klik create

[[https://1.bp.blogspot.com/-l2RKYhJw8HU/X99CRO0PpoI/AAAAAAAAMn0/DPNGrbytKAsx88Fpiq7_XAtUST1Qb1CIACLcBGAsYHQ/s320/8.png]]

9. Setelah itu masuk ke pengaturan pada virtual machine yang baru dibuat tadi.

[[https://1.bp.blogspot.com/-1aO__clnG0A/X99CTLxkHXI/AAAAAAAAMoY/LIdNH0jrNGo66sJpbrY9FUdBx-E676PMgCLcBGAsYHQ/s320/9.png]]

10. Masuk ke menu storage kemudian klik yang empty lalu klik gambar disk dan masukan iso debian yang akan digunakan.

[[https://1.bp.blogspot.com/-oDoWK0uN0Yo/X99CBG0diaI/AAAAAAAAMjM/MikOFY_0v2c-M_I0h1WekEQxz36pde2zgCLcBGAsYHQ/s320/10.png]]

11. Masuk ke menu network dan pada adapter 1 gunakan "bridge adapter".

[[https://1.bp.blogspot.com/-PEFFVWlVS0o/X99CBAiP-ZI/AAAAAAAAMjQ/Q0aTMg_tbmIWF3DmwWzeMnNvMvpe_EH3QCLcBGAsYHQ/s320/11.png]]

12. Kemudian pada adapter 2 gunakan "internal network".

[[https://1.bp.blogspot.com/-IdhvP6ykctc/X99CBoIiS9I/AAAAAAAAMjU/Gp5ADYGrhr87X3XmSpwv10hoKzNcwUroACLcBGAsYHQ/s320/12.png]]

13. Lalu start.

[[https://1.bp.blogspot.com/-aHMK-a0PvU0/X99CBxtVmWI/AAAAAAAAMjY/iy6H_U8X5-U3DU75THO8lMB-uN0vT4H9QCLcBGAsYHQ/s320/13.png]]

14. Pada pilihan pertama pilih "install" karena jika memilih grapichal install maka hasilnya akan menjadi tampilain GUI bukan CLI.

[[https://1.bp.blogspot.com/-gXoRc-E98Fk/X99CCDG4xfI/AAAAAAAAMjc/9L87jC-ZTl0tVmf2jvXVY4qf_B6ZRPVjgCLcBGAsYHQ/s320/14.png]]

15. Kemudian pada bahasa pilih bahasa inggris.

[[https://1.bp.blogspot.com/-HOWKBJLSH1c/X99CCSchGKI/AAAAAAAAMjg/luFPU_HTwIII8O24IE_SbFWct9jQoRpfACLcBGAsYHQ/s320/15.png]]

16. Pada pilihan lokasi klik other lalu klik asia dan cari nama negara indonesia.

[[https://1.bp.blogspot.com/-G4zyGe-8Xvk/X99CCqrO3II/AAAAAAAAMjk/jWQw24o-4wcSRRk6-XbALaULvlxm8hQPgCLcBGAsYHQ/s320/16.png]]

[[https://1.bp.blogspot.com/-j2hCXkjHH_Q/X99CCgAC2PI/AAAAAAAAMjo/mgHaFLKmf7MFXaLc2NfKTwcbIHItHM46QCLcBGAsYHQ/s320/17.png]]

[[https://1.bp.blogspot.com/-iw9tTq5aK2E/X99CC74fw2I/AAAAAAAAMjs/6PguZmCo-_g32HVhUNWWKsDIgoX_UFwCQCLcBGAsYHQ/s320/18.png]]

17. Pada konfigurasi lokal pilih saja negara "united states".

[[https://1.bp.blogspot.com/-uqWfo-OjGTY/X99CDPPLgCI/AAAAAAAAMjw/BJd7MDV45rslBi_CXJ_B-NmYNtB__KeRQCLcBGAsYHQ/s320/19.png]]

18. Dan pada konfigurasi keyboard gunakan "american english".

[[https://1.bp.blogspot.com/-dFs-WHoikcg/X99CDiparYI/AAAAAAAAMj4/2hw8KKUmcfknoD-VCALRg7MvBdcdzCv4ACLcBGAsYHQ/s320/20.png]]

19. Pada konfigurasi network gunakan saja "enp0s3".

[[https://1.bp.blogspot.com/-T4P4qAdRuu0/X99CDy6zVQI/AAAAAAAAMj8/zwzY8Zk7USUbAdLDI1NQtFJ90awtjPP9ACLcBGAsYHQ/s320/21.png]]

20. Kemudian masukan nama untuk hostnamenya.

[[https://1.bp.blogspot.com/-2xq_LuOhdeE/X99CDy8dHAI/AAAAAAAAMkA/Qu_ykLlWps8wUEEUfIjygkv2pvr3MRKQgCLcBGAsYHQ/s320/22.png]]

21. Pada domain name dilewati saja atau apabila sudah punya bisa dimasukan.

[[https://1.bp.blogspot.com/-LlsDEgn5VFM/X99CEXLZp1I/AAAAAAAAMkE/kIhx4jWAwgMxMcGWuYGlwR8OSxPqOfa1QCLcBGAsYHQ/s320/23.png]]

22. Masukan root password.

[[https://1.bp.blogspot.com/-MRnXt-w1b3g/X99CEcDoMoI/AAAAAAAAMkI/j8_aeinkGvEJF_iQCHvuKYhGG5WDgrPwACLcBGAsYHQ/s320/24.png]]

23. Lalu lakukan verifikasi root password dengan mengetiknya lagi

[[https://1.bp.blogspot.com/-Yk75kwPxWnw/X99CEh9qjPI/AAAAAAAAMkM/yGnXmUSiQ602zJN-OYp48804DXfGAJnggCLcBGAsYHQ/s320/25.png]]

24. Masukan nama untuk fullname user.

[[https://1.bp.blogspot.com/-ub1msd19iME/X99CE0sBbaI/AAAAAAAAMkQ/_AvIgpfnRYc5XzOEVNiPOmhDY_cYFq8PQCLcBGAsYHQ/s320/26.png]]

25. Selanjutnya masukan nama untuk usernamenya.

[[https://1.bp.blogspot.com/-lfCExaIwugs/X99CFAZWy3I/AAAAAAAAMkU/l-Vc5tBPNoEz47L-THbzPKBfiGV8DZ4_gCLcBGAsYHQ/s320/27.png]]

26. Masukan password untuk akun yang akan dibuat.

[[https://1.bp.blogspot.com/-28qqmx0H51I/X99CFGAIYII/AAAAAAAAMkY/2I04cddBGqwMlegygatyK18kMcvy6ptpQCLcBGAsYHQ/s320/28.png]]

27. Kemudian lakukan verifikasi password dengan mengetiknya kembali.

[[https://1.bp.blogspot.com/-TUH4nvkAmMc/X99CFnPg7KI/AAAAAAAAMkc/1Lb5SPLDzMUlgtfNJ_8qlaRKdDt_YViOwCLcBGAsYHQ/s320/29.png]]

28. Pilih zona waktu, harus sesuai dengan lokasi anda.

[[https://1.bp.blogspot.com/-Z53rU9wdk6Q/X99CF0B0mTI/AAAAAAAAMkk/Z-Gjp22WBRE6L3nhdDL2muN9FY3U458igCLcBGAsYHQ/s320/30.png]]

29. Pada partition disk, pilih "Guided - use entire disk"

[[https://1.bp.blogspot.com/-uCWvxe9Lnnc/X99CGaFSNnI/AAAAAAAAMko/1ew-1gbmH8kK4I32V3ic28un8lXbwGNIgCLcBGAsYHQ/s320/31.png]]

30. Langsung tekan *enter* saja jika pilihannya sesuai pada gambar dibawah.

[[https://1.bp.blogspot.com/-gdzv3Nvl7t0/X99CGUH7A8I/AAAAAAAAMks/q2iRqQubdRMjvErnSmHHfA3_ax7u2bB1ACLcBGAsYHQ/s320/32.png]]

31. Selanjutnya pilih "recommended for new user"

[[https://1.bp.blogspot.com/-2NRez0Q_xlk/X99CGRNp1oI/AAAAAAAAMkw/n-fFg_ok8iE2dNGujNmTJAMuASbF27evwCLcBGAsYHQ/s320/33.png]]

32. Lalu pilih "Finish partitioning and write changes to disk"

[[https://1.bp.blogspot.com/-8jncHwYU5hY/X99CG-LBPrI/AAAAAAAAMk0/AxiAMZJwOmUVIE59hACF2S9ZiGSCE03pwCLcBGAsYHQ/s320/34.png]]

33. Dan pilih yes untuk mengakhiri pengaturan partisi disk

[[https://1.bp.blogspot.com/--7MPkLRrBLc/X99CHEzADtI/AAAAAAAAMk8/BibtHi_VuM8wjrIegniV31i2fI28vERLACLcBGAsYHQ/s320/35.png]]

34. Kemudian jika keluar menu "scan another dvd/cd", "network mirror" dan "use package survey" pilih saja "no"

[[https://1.bp.blogspot.com/-moPdXK5ZPZ8/X99CHDn8PfI/AAAAAAAAMk4/xXN14msn-hoJKj9Y7iInZz4rdQCOtw-7wCLcBGAsYHQ/s320/38.png]]

35. Pada pemilihan penggunaan software pilih "SSH server" dan "standard system utilities"

[[https://1.bp.blogspot.com/-AV2VhD-vsNc/X99CIxaKcmI/AAAAAAAAMlY/Pn2tAeQnQvcgTVDrWBH61lHl9yiTv7mVACLcBGAsYHQ/s320/44.png]]

36. Pilih yes pada opsi grub boot loader.

[[https://1.bp.blogspot.com/-r2AB7D2EPYs/X99CIJWPj3I/AAAAAAAAMlM/2ojv8BlqUAMgJVhFbQftU0taoK2c_8qwgCLcBGAsYHQ/s320/41.png]]

37. pilih saja /dev/sda untuk grub boot loadernya.

[[https://1.bp.blogspot.com/-lYLN9Xn0y8Q/X99CIEu_eWI/AAAAAAAAMlQ/Mcn8VSOt8dwgtaPcmCrXAQZ0QpDVAduFgCLcBGAsYHQ/s320/42.png]]

38. terakhir pilih saja "continue" jika pengistallan selesai.

[[https://1.bp.blogspot.com/-vyfetl_oorE/X99CIZF-WRI/AAAAAAAAMlU/_Xpl8QEaLP4drprsZm7d7NFaCc4hOZuUwCLcBGAsYHQ/s320/43.png]]

Sekian materi dari saya, bila ada kesalahan mohon dimaafkan karena saya juga masih belajar.

### bye - bye