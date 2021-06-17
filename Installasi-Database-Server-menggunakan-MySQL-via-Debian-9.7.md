[[https://1.bp.blogspot.com/-Jmagvf4a3r4/X09gAJtP1EI/AAAAAAAAHoA/E-8oM1fuIiEz_7EDMc9lqNRjnBV-w9gkACLcBGAsYHQ/s0/debian.jpg]]

Halo kawan kawan pada kali ini saya akan menjelaskan cara installasi Database Server pada debian 9.7

### Langkah - langkah

1. Lakukan update pada repo debiannya.

> apt-get update

[[https://1.bp.blogspot.com/-zxF7OJIYdlA/YMuJaRv6rpI/AAAAAAAANQ4/urbcYZJD6CQPHNVaznCeZPzVNsUO03uzQCLcBGAsYHQ/w640-h46/Screenshot_8.png]]

2. Lakukan penginstallan MySQL

> apt-get install mysql-server

[[https://1.bp.blogspot.com/-cxMyxI9xwyE/YMuGzi1w-BI/AAAAAAAANQQ/QwdkA8w0-1URb9Er-he6v5ACJXRLempRgCLcBGAsYHQ/w640-h324/Screenshot_1.png]]

3. Kemudian cek status MySQL setelah di install

> systemctl status mysql

[[https://1.bp.blogspot.com/--fUhN2o3JvY/YMuGzXDaH8I/AAAAAAAANQI/M-KsiSoRa8AMXmpJfNkyAE-TPU2TLIbPgCLcBGAsYHQ/w640-h158/Screenshot_2.png]]

4. Selanjutnya lakukan penginstallan keamanan untuk MySQL-nya lalu jika ingin mengubah password root tekan y.

> mysql_secure_installation

> y

[[https://1.bp.blogspot.com/-TTx2LP_hm1Q/YMuGzpxUKXI/AAAAAAAANQM/5dQFmyjfpSwmSnbP8TFDDRuutX7_uIBZACLcBGAsYHQ/w640-h336/Screenshot_3.png]]

5. Masukan password baru untuk root jika memilih untuk mengganti password.

[[https://1.bp.blogspot.com/-7rY2Tj0Lw-g/YMuG0X3VjxI/AAAAAAAANQU/aRBfkYp6wRUfxQ0KqEUnFD6I0X-v6e_kQCLcBGAsYHQ/w640-h189/Screenshot_4.png]]

6. Pilih Yes saja pada bagian ini.

[[https://1.bp.blogspot.com/-2fSg0reuZdY/YMuG0bMrdmI/AAAAAAAANQY/bZcyZNvEuf0Wrhb2s6uamS91To_BM8nUwCLcBGAsYHQ/w640-h494/Screenshot_5.png]]

7. Coba lakukan login pada database MySQL.

> mysql -u root -p

[[https://1.bp.blogspot.com/-bzqyQMSoELQ/YMuG1Daw3ZI/AAAAAAAANQg/Nq0mtx4T7sM6Pma8MA8kUzzy1wZzqFIygCLcBGAsYHQ/w640-h186/Screenshot_7.png]]