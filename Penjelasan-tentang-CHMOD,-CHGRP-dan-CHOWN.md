# CHMOD (Change Mode)

CHMOD merupakan sebuah perintah untuk menambah dan mengurangi permission untuk mengakses file atau direktori.

## Apa itu Permission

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

## tingkatan user

Tidak semua user mendapatkan semua permission karena ada yang user yang boleh mengaksesnya dan ada yang tidak boleh atau dibatasi untuk mencegah hal-hal yang tidak diinginkan.
Ada 3 jenis user pada pembagian permission

1. User owner (u)
User owner ini adalah user yang memiliki hak pemilik dari sebuah file atau direktori. Permission pada user owner ini ditulis pada bagian pertama (rwx------)

2. User Group
User Group ini adalah user yang masuk ke dalam group yang sama dengan user owner, hak permission user group tergantung dari direktori atau file yang diberi akses group oleh user ownernya. Permission user group ditulis dibagian tengah (---rwx---)

3. User Other
User Other merupakan user yang tidak memiliki hubungan group dengan user owner. Permission untuk user other ditulis dibagian terakhir (------rwx)

### CHMOD menggunakan numeric.

1. Buat lah direktori baru dan kemudian lihat permission defaultnya. 

> mkdir pklonline(nama folder)

> ls -lah

Pada gambar diatas permission yang dimiliki folder defaultnya adalah rwxr-xr-x jika diubah ke angka menjadi 755 yang artinya user dapat dapat melakukan execute, write, read sedangkan user group dan other hanya bisa read (melihat) dan meng-execute (menjalankan).

2. Kemudian lakukan konfigurasi chmod dengan numericnya 754 pada folder yang baru dibuat tadi.

> chmod 754 pklonline

> ls -lah

Akan terlihat perbedaannya pada bagian permission menjadi rwxr-xr-- yang artinya permission execute pada bagian other dihilangkan.

3. untuk membuktikannya gunakan user lain selain user yang membuat direktori ini kemudian masuk ke direktori pklonline

> su pongo(nama user)

> cd pklonline

Sesuai penjelasan sebelumnya, other sudah tidak memiliki permission execute dengan kata lain user lain selain owner atau yang terdaftar dalam group tidak dapa mengakses direktori tersebut.

4. Jika ingin dikembalikan harus gunakan user yang memiliki direktori tersebut kemudian gunakan chmod dengan numeric 755 atau konfigurasi default untuk direktori.

> su arrafi(user default)

> chmod 755 pklonline


### CHMOD menggunakan u/g/o+x/w/r

Langkah-langkah

1. Buat file baru dengan user pemilik dan setelah dibuka jangan lupa untuk melihat permission yang dimilikinya.

> touch cisco.txt

>  ls -lah

Permission yang dimiliki adalah rw-r--r-- jika diubah menjadi 644 yag artinya user dapat melihat(read) dan mengubah(write) file tersebut dan sedangkan group dan other hanya bisa melihat(read).

2. Kemudian gunakan user lain dan ubah isi file tersebut.

> su pongo

> nano cisco.txt

3. Rubah file tersebut kemudian save, bisa dilihat bahwa user lain(other) tidak diberikan permission write untuk menyimpan hasil tulisan.

4. Kembali lagi menggunakan user pemilik lalu gunakan perintah chmod yang hanya menambahkan permission write pada other.

> su arrafi

> chmod u+w cisco.txt

5. Cek permissionnya apakah sudah terganti? pada gambar dibawah permission pada file tersebut sudah berganti yaitu di bagian terakhir menjadi rw-.

6. Uji coba dengan akun lain kemudian edit file tersebut lalu save.

> su pongo

> nano cisco.txt

7. Save filenya lalu liat menggunakan perintah cat.

> cat cisco.txt

File tersebut berhasil di edit karena permission dibagian other adalah rw- yaitu bisa melihat(read) dan mengubah(write).

### CHMOD menggunakan recursive

Langkah-langkah

1. Buat direktori baru kemudian isi direktori tersebut dengan file.

2. Setelah itu cek permission pada direktori dan file.

> ls -lah

3. Kemudian chmod menggunakan recursive pada user, group dan other.

> chmod -R ugo+rwx trainingonline

4. Kemudian lihat permission lagi pada direktori dan filenya.

> ls -lah

Karena menggunakan -R(recursive) baik itu direktori atau isinya juga ikut terubah oleh chmod.

# CHGRP

CHGRP merupakan sebuah perintah yang digunakan untuk mengganti group pada sebuah file atau direktori. biasanya digunakan untuk memberikan hak khusus yang hanya bisa diakses oleh user group.
Ketika mengetikan perintah *ls -lah* maka group akan terlihat setelah owner, contoh seperti pada gambar dibawah.

Langkah-langkah

1. Sebelum melakukan chgrp, buatlah grupnya terlebih dahulu.

> addgroup training

2. Kemudian masukan usernya kedalam group, pada gambar dibawah user sudah berada dalam grup tersebut.

> adduser pongo(nama user) traininig(nama grup)

> adduser arrafi training

3. Kemudian lakukan konfigurasi chgrp.

> chgrp training codm

4. Lihat group dari direktori tersebut, pada gambar dibawah groupnya sudah terganti.

> ls -lah

# CHOWN

Perintah yang digunakan untuk mengganti kepemilikan dari sebuah direktori atau file, bukannya hanya owner tapi CHOWN juga bisa menggantim group dari sebuah direktori atau file sekaligus.
Ownership bisa dilihat dengan perintah *ls -lah*.

langkah-langkah

1. sama seperti chgrp, chown juga harus menggunakan super user atau root.

2. Lakukan chown dengan menggunakan user lain.

> chown pongo.pongo codm

3. Kemudian cek, pada gambar dibawah kepemilikannya sudah berganti dan untuk other tidak ada permission.

> ls -lah

4. Kemudian uji dengan user sebelumnya dengan memasuki direktori tersebut.

> cd codm

Ini disebabkan ke pemilikan dari direktori ini sudah berganti dan permission untuk other tidak ada atau 0.

