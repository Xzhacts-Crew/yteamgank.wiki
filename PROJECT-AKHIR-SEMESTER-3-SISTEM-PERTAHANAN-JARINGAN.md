# **_Welcome to the FINAL PROJECT SISTEM PERTAHANAN JARINGAN SERVER KULIAH_**
## LIST ANGGOTA
* Rivaldo Oroh - 22.83.0762 
* Riski Mardianto - 22.83.0771 
* Muhammad Iqbal - 22.83.0775
* Munif Aryaputra - 22.83.0787
* Krisna Yogi Saputra - 22.83.0795
* Arizka Wahyu Satria Anggara - 22.83.0802
## Layanan yang disediakan
* IP: 192.168.56.112
* URL : web.bayernmunichfanclub.site
* Terinstal Web Server (CMS WordPress).
* Layanan dilindungi oleh UFW dan WAF untuk meningkatkan keamanan.
* Monitoring Web Traffic menggunakan Cloudflare .
* Penggunaan SSL Certificate pada layanan HTTP/Apache2 untuk mengamankan setiap halaman web. 
* Penggunaan Domain pada layanan web untuk memastikan bahwa tidak ada dua situs web yang memiliki alamat domain yang sama.
* Melakukukan pengecekan saat mengakses web
## Secure Apache dengan Let's Encrypt
Kita menggunakan Cerbot untuk mengotomatisasi pemasangan, pembaruan, dan manajemen sertifikat SSL/TLS dari Let's Encrypt.
* > Installing Certbot
* > sudo apt install certbot python3-certbot-apache
* > Check Konfigurasi Apache Virtual Host
* > sudo nano /etc/apache2/sites-available/your_domain.conf
* > sudo apache2ctl configtest
* > sudo systemctl reload apache2
* > sudo ufw status
* > sudo ufw allow 'Apache Full'
* > sudo ufw delete allow 'Apache'
* > sudo ufw status
* > sudo certbot --apache
* > sudo systemctl status certbot.timer
https://github.com/Xzhacts-Crew/yteamgank/blame/9e4037e34b51340d13fa962b2ec0abfa17fb0ac1/PROJECT%20AKHIR%20SEMESTER%203%20SISTEM%20PERTAHANAN%20JARINGAN