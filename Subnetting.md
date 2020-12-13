# Apa itu subnetting?

Subnetting adalah strategi yang digunakan untuk memisahkan satu jaringan fisik menjadi lebih dari strategi yang digunakan untuk memisahkan satu jaringan fisik menjadi lebih dari satu-sub jaringan logis yang lebih kecil yang disebut subnet. 

# Apa itu subnetmask?

Subnetmask adalah teknologi informasi yang fungsinya untuk membedakan Network ID dan Host ID atau sebagai penentu jumlah Network ID dan Host ID pada deretan kode biner, subnetmask memiliki fungsi lain yaitu menentukan alamat tujuan paket data. apakah pengiriman data berupa local atau remote.

## Network ID dan Host ID

Network ID adalah sebutan dari bagian IP Address yang berfungsi untuk menunjukan didalam jaringan mana komputer atau device tersebut berada. Dan Host ID berfungsi untuk menunjukan server, router, dan banyak lainnya yang berada di dalam suatu jaringan.

# Notasi Desimal bertitik
 
Dan biasanya pengekpresian sebuah subnet mask dilakukan di dalam dotted decimal notaion (notasi desimal bertitik). Sama halnya seperti IP Address, setelah semua bit di set sebagai bagian dari Netwok ID dan Host ID, maka hasil nilai dari hal tersebut dikonversikan menjadi notasi desimal bertitik.

Berikut ini adalah beberapa contoh hasil dari data subnet mask default dengan menggunakan cara notasi desimal bertitik:

Kelas alamat : Kelas A
Subnet Mask (biner) : 11111111.00000000.00000000.00000000
Subnet Mask (desimal) : 255.0.0.0

Kelas alamat : Kelas B
Subnet Mask (biner) : 11111111.11111111.00000000.00000000
Subnet Mask (desimal) : 255.255.0.0

Kelas alamat : Kelas C
Subnet Mask (biner) : 11111111.11111111.11111111.00000000
Subnet Mask (desimal) : 255.255.255.0

# Notasi Panjang Prefix

Prefix adalah petunjuk banyak bit dari sebuah IP Address yang merupakan jumlah porsi dari Network ID. Notasi network prefix juga dikenal dengan sebutan notasi Classless Inter-Domain Routing (CIDR). Sementara nilai-nilai bit yang terdapat di subnet mask didefinisikan oleh RFC 950 sebagai berikut:

* Semua bit yang ditujukan agar digunakan oleh network identifier diset ke nilai 1
* Semua bit yang ditujukan agar digunakan oleh host identifier diset ke nilai 0

Dan berikut ini adalah contoh format penggunaan network prefix

Kelas alamat : Kelas A
Subnet Mask (biner) : 11111111.00000000.00000000.00000000
Subnet Mask (desimal) : 255.0.0.0
Prefix length : /8

Kelas alamat : Kelas B
Subnet Mask (biner) : 11111111.11111111.00000000.00000000
Subnet Mask (desimal) : 255.255.0.0
Prefix length : /16

Kelas alamat : Kelas C
Subnet Mask (biner) : 11111111.11111111.11111111.00000000
Subnet Mask (desimal) : 255.255.255.0
Prefix length : /24

# Perhitungan pada subnetting

Yang dihitung pada subnetting
1.

