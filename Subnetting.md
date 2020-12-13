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

Proses yang dilakukan ketika subnetting
1. Menentukan Host seluruh
2. Menentukan IP Network
3. Menentukan IP Broadcast
4. Menentukan Host aktif
5. Menentukan range IP
6. Menentukan subnetmask

Rumus rumus yang digunakan untuk menghitung subnetting
1. Menghitung jumlah host seluruh
2^(32-(CIDR/Prefix))=
* kenapa 32 - CIDR atau prefix? pada subnetmask terdiri dari Network ID dan Host ID dan maka dari itu jika ingin mencari jumlah seluruh host diharuskan mengetahui jumlah Host ID, karena itu 32 (subnetmask) dikurang oleh prefix yang adalah notasi dari Network ID.

2. Menghitung jumlah host aktif
2^(32-(CIDR/Prefix)-2 atau Jumlah host seluruh - 2
* Sama seperti rumus sebelumnya hanya saja dikurang 2. Kenapa dikurang 2? karena pada subnetting itu ada IP Network dan IP Broadcast yang tidak bisa digunakan untuk menjadi host aktif.

3. Menghitung jumlah subnetmask
256 - (Jumlah Host seluruh)
* Subnetmask ini yang akan diubah menjadi prefix yang sering kita temui dan prefix itu adalah notasi dari Network ID oleh karena itu dikurang dengan jumlah host seluruh.

4. Rumus jari
Selain menggunakan rumus yang diatas ada juga rumus lain yaitu rumus menggunakan ruas jari jari tangan.
[[https://github.com/Arrafi0112/Training_online/blob/main/Rumus%20jari.jpg]]

Pada gambar diatas, angka yang berada diatas garis melengkung atau angka yang berada pada ketiga ruas jari adalah prefix dan angka yang dibawah garis melengkung adalah jumlah host seluruh. Cara penghitungan subnetmasknya: setiap angka diruas ruas jari mewakili angka yang dibawah lengkungan jika disebelah kirinya masih ada angka yang diwakili juga maka harus dijumlah sampai ujung.

contoh:
/27
prefix /27 mewakili angka 32 dan disebelahnya masih ada angka 64 dan 128 maka subnetmasknya: 32+64+128=224 dan karena prefix /27 mewakili ankga 32 maka jumlah hostnya adalah 32.

# Soal&Jawaban

1. 192.168.3.5/25
* Host seluruh   = 2^(32-25)
                 = 2^7
                 = 128
* IP Network     = 192.168.3.0 
* IP Broadcast   = 192.168.3.127
* IP Host min    = 192.168.3.1
* IP Host max    = 192.168.3.126
* Host aktif     = 128-2
                 = 126
* Subnetmask     = 255.255.255.(256-128)
                 = 255.255.255.128

2. 192.168.5.2/26
* Host seluruh   = 2^(32-26) 
                 = 2^6
                 = 64
* IP Network     = 192.168.5.0
* IP Broadcast   = 192.168.5.63
* IP Host min    = 192.168.5.1
* IP Host max    = 192.168.5.62
* Host aktif     = 64-2
                 = 62
* Subnetmask     = 255.255.255.(256-64)
                 =255.255.255.192

3. 192.168.50.2/27
* Host seluruh    = 2^(32-27)
                  = 2^5
                  = 32
* IP Network      = 192.168.50.0 
* IP Broadcast    = 192.168.50.31
* IP Host min     = 192.168.50.1
* IP Host max     = 192.168.50.30
* Host aktif      = 32-2
                  = 30
* Subnetmask      = 255.255.255.(256-32)
                  = 255.255.255.224

4. 192.168.4.1/25
* Host seluruh   = 2^(32-25) 
                 = 2^7
                 = 128
* IP Network     = 192.168.4.0 
* IP Broadcast   = 192.168.4.127
* IP Host min    = 192.168.4.1
* IP Host max    = 192.168.4.126
* Host aktif     = 128-2
                 = 126
* Subnetmask     = 255.255.255.(256-128)
                 = 255.255.255.128

5. 192.168.6.2/30
* Host seluruh   = 2^(32-30)
                 = 2^2
                 = 4
* IP Network     = 192.168.6.0 
* IP Broadcast   = 192.168.6.3
* IP Host min    = 192.168.3.1
* IP Host max    = 192.168.3.2
* Host aktif     = 4-2
                 = 2
* Subnetmask     = 255.255.255.(256-4)
                 = 255.255.255.252

6. 192.168.10.1/26
* Host seluruh    = 2^(32-26) 
                  = 2^6
                  = 64
* IP Network      = 192.168.10.0
* IP Broadcast    = 192.168.10.63
* IP Host min     = 192.168.10.1
* IP Host max     = 192.168.10.62
* Host aktif      = 64-2
                  = 62
* Subnetmask      = 255.255.255.(256-64)
                  =255.255.255.192

7. 192.168.20.1/28
* Host seluruh    = 2^(32-28) 
                  = 2^4 
                  = 16
* IP Network      = 192.168.20.0
* IP Broadcast    = 192.168.20.15
* IP Host min     = 192.168.5.1
* IP Host max     = 192.168.5.14
* Host aktif      = 16-2
                  = 14
* Subnetmask      = 255.255.255.(256-16)
                  = 255.255.255.240

8. 192.168.10.1/29
* Host seluruh    = 2^(32-29) 
                  = 2^3
                  = 8
* IP Network      = 192.168.10.0
* IP Broadcast    = 192.168.10.7
* IP Host min     = 192.168.10.1
* IP Host max     = 192.168.10.6
* Host aktif      = 8-2
                  = 6
* Subnetmask      = 255.255.255.(256-8)
                  =255.255.255.248

9. 192.168.4.1/25
* Host seluruh   = 2^(32-25) 
                 = 2^7
                 = 128
* IP Network     = 192.168.4.0 
* IP Broadcast   = 192.168.4.127
* IP Host min    = 192.168.4.1
* IP Host max    = 192.168.4.126
* Host aktif     = 128-2
                 = 126
* Subnetmask     = 255.255.255.(256-128)
                 = 255.255.255.128

10. 192.168.15.1/29
* Host seluruh  = 2^(32-29) 
                = 2^3
                = 8
* IP Network    = 192.168.15.0
* IP Broadcast  = 192.168.15.7
* IP Host min   = 192.168.15.1
* IP Host max   = 192.168.15.6
* Host aktif    = 8-2
                = 6
* Subnetmask    = 255.255.255.(256-8)
                =255.255.255.248

Sekian materi dari saya, apabila ada kekurangan mohon dimaafkan karena saya juga masih belajar.
bye bye