# Apa itu Permission

Permission adalah izin akses file baik itu melihat, mengubah dan mengeksekusi sebuah file, permission ini diberikan kepada user tertentu sesuai chmod yang digunakan.

Ada beberapa jenis permission diantaranya adalah:

1. r (read/membaca) 
Permission ini memberikan akses membaca sebuah file atau direktori kepada user.

2. w (write/mengubah)
Permission untuk user dapat mengubah dan menyimpan hasil konfigurasi.

3. x (execute/mengeksekusi/menjalankan)
Pada permission ini user diberikan akses untuk menjalankan file atau memasuki sebuah direktori.

Jika sebuah user memiliki seluruh permission maka ditulis rwx, jika user tidak memiliki permission sama sekali maka akan ditulis ---. ya tanda (-) artinya tidak diberi permission. 

[[https://1.bp.blogspot.com/-mKHmlZpkkc0/YBLhFCQ9eiI/AAAAAAAAM8A/GOihCwh21T4RAhV4gckoHtYkUwUzitODACLcBGAsYHQ/s320/download.jpg]]

Gambar diatas adalah gambaran kasar tentang permission pada debian.

# Tingkatan user

Tidak semua user mendapatkan semua permission karena ada yang user yang boleh mengaksesnya dan ada yang tidak boleh atau dibatasi untuk mencegah hal-hal yang tidak diinginkan.
Ada 3 jenis user pada pembagian permission

1. User owner (u)
User owner ini adalah user yang memiliki hak pemilik dari sebuah file atau direktori. Permission pada user owner ini ditulis pada bagian pertama (rwx------)

2. User Group
User Group ini adalah user yang masuk ke dalam group yang sama dengan user owner, hak permission user group tergantung dari direktori atau file yang diberi akses group oleh user ownernya. Permission user group ditulis dibagian tengah (---rwx---)

3. User Other
User Other merupakan user yang tidak memiliki hubungan group dengan user owner. Permission untuk user other ditulis dibagian terakhir (------rwx)

[[https://1.bp.blogspot.com/-M7tdmstDriU/YBU5SYOOT7I/AAAAAAAAM8M/DhIzrlQUrTwxj1ukeYZc3U03J-3c_L77QCLcBGAsYHQ/s320/chmod.jpg]]

Gambaran tentang tingkatan user.

# CHMOD (Change Mode)

CHMOD merupakan sebuah perintah untuk menambah dan mengurangi permission untuk mengakses file atau direktori.

## CHMOD menggunakan numeric.

1. Buat lah direktori baru dan kemudian lihat permission defaultnya. 

> mkdir pklonline(nama folder)

> ls -lah

[[https://1.bp.blogspot.com/-epN6SC45-3M/YBLV7z3SwFI/AAAAAAAAM44/-ubNN6VyQNsW03P1u-5R6tEOuDJ-XmLowCLcBGAsYHQ/s320/Screenshot_1.png]]

Pada gambar diatas permission yang dimiliki folder defaultnya adalah rwxr-xr-x jika diubah ke angka menjadi 755 yang artinya user dapat dapat melakukan execute, write, read sedangkan user group dan other hanya bisa read (melihat) dan meng-execute (menjalankan).

2. Kemudian lakukan konfigurasi chmod dengan numericnya 754 pada folder yang baru dibuat tadi.

> chmod 754 pklonline

> ls -lah

[[https://1.bp.blogspot.com/-Xf478-98w_Y/YBLWBxC9e5I/AAAAAAAAM7c/MsCIghOcWrMyMi7boHjuhTGOmgI4R1A3wCLcBGAsYHQ/s320/Screenshot_9.png]]

Akan terlihat perbedaannya pada bagian permission menjadi rwxr-xr-- yang artinya permission execute pada bagian other dihilangkan.

3. untuk membuktikannya gunakan user lain selain user yang membuat direktori ini kemudian masuk ke direktori pklonline

> su pongo(nama user)

> cd pklonline

[[https://1.bp.blogspot.com/-wvz7qJCOMAY/YBLWBFsdeRI/AAAAAAAAM7M/JQgpMivvDPIwLcbaEOePr4AOHF33Hxe9QCLcBGAsYHQ/s320/Screenshot_5.png]]

Sesuai penjelasan sebelumnya, other sudah tidak memiliki permission execute dengan kata lain user lain selain owner atau yang terdaftar dalam group tidak dapa mengakses direktori tersebut.

4. Jika ingin dikembalikan harus gunakan user yang memiliki direktori tersebut kemudian gunakan chmod dengan numeric 755 atau konfigurasi default untuk direktori.

> su arrafi(user default)

> chmod 755 pklonline

[[https://1.bp.blogspot.com/-6Ccfpu4b4bk/YBLWBfRQhtI/AAAAAAAAM7Q/5lgpqesFNI4x1pQ_PcFXIB_fnhsN1denACLcBGAsYHQ/s320/Screenshot_6.png]]

## CHMOD menggunakan u/g/o+x/w/r

Langkah-langkah

1. Buat file baru dengan user pemilik dan setelah dibuka jangan lupa untuk melihat permission yang dimilikinya.

> touch cisco.txt

>  ls -lah

[[https://1.bp.blogspot.com/-kgZwECWPzAU/YBLV75fj_4I/AAAAAAAAM5A/bzTEGLDm8ow74Ep4CpMfC_6ED3aSWOb7QCLcBGAsYHQ/s320/Screenshot_10.png]]

Permission yang dimiliki adalah rw-r--r-- jika diubah menjadi 644 yag artinya user dapat melihat(read) dan mengubah(write) file tersebut dan sedangkan group dan other hanya bisa melihat(read).

2. Kemudian gunakan user lain dan ubah isi file tersebut.

> su pongo

> nano cisco.txt

[[https://1.bp.blogspot.com/-k3OqF_ua0oU/YBLV8eadxII/AAAAAAAAM5E/PkVmncNbK686OwLfjtY51zcsWXfhcacAwCLcBGAsYHQ/s320/Screenshot_12.png]]

[[https://1.bp.blogspot.com/-A_IGJ0tGeMc/YBLV8nxGswI/AAAAAAAAM5I/0DgDusgwm7Q3lS85Lysw43hFA1FODxc-ACLcBGAsYHQ/s320/Screenshot_14.png]]

3. Rubah file tersebut kemudian save, bisa dilihat bahwa user lain(other) tidak diberikan permission write untuk menyimpan hasil tulisan.

4. Kembali lagi menggunakan user pemilik lalu gunakan perintah chmod yang hanya menambahkan permission write pada other.

> su arrafi

> chmod o+w cisco.txt

[[https://1.bp.blogspot.com/-4_cpVbJHTG0/YBLV9CoDIAI/AAAAAAAAM5U/g8pEAFsFaIMpaM7PhYijcFF5tKK3XRemgCLcBGAsYHQ/s320/Screenshot_16.png]]

5. Cek permissionnya apakah sudah terganti? pada gambar dibawah permission pada file tersebut sudah berganti yaitu di bagian terakhir menjadi rw-.

[[https://1.bp.blogspot.com/-WXh-SKIjx5Y/YBVgNncT0UI/AAAAAAAAM-Y/be4pUQrhakQOYbuyIOPglN7Ug02AA4A6QCLcBGAsYHQ/s320/llll.png]]

6. Uji coba dengan akun lain kemudian edit file tersebut lalu save.

> su pongo

> nano cisco.txt

[[https://1.bp.blogspot.com/-k3OqF_ua0oU/YBLV8eadxII/AAAAAAAAM5E/PkVmncNbK686OwLfjtY51zcsWXfhcacAwCLcBGAsYHQ/s320/Screenshot_12.png]]

7. Save filenya lalu liat menggunakan perintah cat.

> cat cisco.txt

[[https://1.bp.blogspot.com/-FsdgLPS_Bys/YBLV9RYreAI/AAAAAAAAM5g/OPUghcRKlGA7B6zt_z81JmPoE76OyyAggCLcBGAsYHQ/s320/Screenshot_19.png]]

File tersebut berhasil di edit karena permission dibagian other adalah rw- yaitu bisa melihat(read) dan mengubah(write).

## CHMOD menggunakan recursive

Langkah-langkah

1. Buat direktori baru kemudian isi direktori tersebut dengan file.

[[https://1.bp.blogspot.com/-ZI-2vLcSG8c/YBLV9r-ZwmI/AAAAAAAAM5o/dxBV_mtRTLwvTUvQ1BMjsfDFUP87GXIKwCLcBGAsYHQ/s320/Screenshot_20.png]]

[[https://1.bp.blogspot.com/-zvZVvqVRMo0/YBLV9_U8gqI/AAAAAAAAM5w/29KEgdK-H8A5J6t6FEd1mx4VUuN1z0I7gCLcBGAsYHQ/s320/Screenshot_21.png]]

2. Setelah itu cek permission pada direktori dan file.

> ls -lah

[[https://1.bp.blogspot.com/-GX-ZtVmywkY/YBLV9zZhWbI/AAAAAAAAM5s/McsWeVOZJTgsSD-HyxH387V_YAfhSfrqgCLcBGAsYHQ/s320/Screenshot_22.png]]

3. Kemudian chmod menggunakan recursive pada user, group dan other. Kemudian lihat permissionnya.

> chmod -R ugo+rwx trainingonline

> ls -lah

[[https://1.bp.blogspot.com/-5KAxYfn3_Pk/YBLV-ANyPtI/AAAAAAAAM50/_pvKmSO_hQc0sBVM2vurBS2i0EtBoO5tQCLcBGAsYHQ/s320/Screenshot_23.png]]

Karena menggunakan -R(recursive) baik itu direktori atau isinya juga ikut terubah oleh chmod.

# CHGRP

CHGRP merupakan sebuah perintah yang digunakan untuk mengganti group pada sebuah file atau direktori. biasanya digunakan untuk memberikan hak khusus yang hanya bisa diakses oleh user group.
Ketika mengetikan perintah *ls -lah* maka group akan terlihat setelah owner, contoh seperti pada gambar dibawah.

Langkah-langkah

1. Login menggunakan super user atau root jika ingin melakukan chgrp.

[[https://1.bp.blogspot.com/-o4ZNJA5JvAE/X99CIyrbSKI/AAAAAAAAMlc/OEiHIlT3LzAN-JukS_T373u9AHohA7CEACLcBGAsYHQ/s320/45.png]]

2. Sebelum melakukan chgrp, buatlah grupnya terlebih dahulu.

> addgroup training

[[https://1.bp.blogspot.com/-j9EpJzA-5Ug/YAPsS6LnafI/AAAAAAAAMx8/OQVWLKyWU4QvyRtda1XO67MT2eg5UfpvQCLcBGAsYHQ/s320/1.png]]

3. Kemudian masukan usernya kedalam group, pada gambar dibawah user sudah berada dalam grup tersebut.

> adduser pongo(nama user) traininig(nama grup)

[[https://1.bp.blogspot.com/-51ECSDeonEk/YAPsTiHMUpI/AAAAAAAAMyE/ClLbD3hGj6Y1MxlSoy2_2QKSGdlLS-cCgCLcBGAsYHQ/s320/2.png]]

> adduser arrafi training

[[https://1.bp.blogspot.com/-pfyBt_RiiOk/YAPIojMpIdI/AAAAAAAAMxM/2FzqXxHUeCkS6uDQaI1yIi9nb-WMC7THwCLcBGAsYHQ/s320/Screenshot_6.png]]

4. Kemudian lakukan konfigurasi chgrp, setelah itu lihat apakah groupnya sudah terganti atau belom.

> chgrp training codm

[[https://1.bp.blogspot.com/-BkCU20QdoHk/YBLV_i85p8I/AAAAAAAAM6c/PLFfXcTtz0c7OsSrG16I4Sg7Qz3cNn2mgCLcBGAsYHQ/s320/Screenshot_32.png]]

# CHOWN

Perintah yang digunakan untuk mengganti kepemilikan dari sebuah direktori atau file, bukannya hanya owner tapi CHOWN juga bisa menggantim group dari sebuah direktori atau file sekaligus.
Ownership bisa dilihat dengan perintah *ls -lah*.

langkah-langkah

1. sama seperti chgrp, chown juga harus menggunakan super user atau root.

[[https://1.bp.blogspot.com/-o4ZNJA5JvAE/X99CIyrbSKI/AAAAAAAAMlc/OEiHIlT3LzAN-JukS_T373u9AHohA7CEACLcBGAsYHQ/s320/45.png]]

2. Lakukan chown dengan menggunakan user lain.

> chown pongo.pongo codm

[[https://1.bp.blogspot.com/-BRS4-_28onc/YBLWAyERT9I/AAAAAAAAM7A/o_qunO58kPsh2A8aKvkUOiqj5JETka9NQCLcBGAsYHQ/s320/Screenshot_40.png]]

3. Kemudian cek, pada gambar dibawah kepemilikannya sudah berganti dan untuk other tidak ada permission.

> ls -lah

[[https://1.bp.blogspot.com/-BRS4-_28onc/YBLWAyERT9I/AAAAAAAAM7A/o_qunO58kPsh2A8aKvkUOiqj5JETka9NQCLcBGAsYHQ/s320/Screenshot_40.png]]

4. Kemudian uji dengan user sebelumnya dengan memasuki direktori tersebut.

> cd codm

[[https://1.bp.blogspot.com/-FSKKstZFzuw/YBLWA8aukwI/AAAAAAAAM7E/-Ysxdw24pVIg1eKZTWvsHDgN71ybkWL_QCLcBGAsYHQ/s320/Screenshot_41.png]]

Ini disebabkan ke pemilikan dari direktori ini sudah berganti dan permission untuk other tidak ada atau 0.

