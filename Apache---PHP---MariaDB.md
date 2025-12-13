# DB Server (MariaDB) Setup
sudo dnf install -y mariadb-server
<br>sudo systemctl enable mariadb
<br>sudo systemctl start mariadb
<br>sudo mysql_secure_installation
<br> Then create the DB and user and grant this user access
# App Hosts (Apache + PHP) Setup
sudo dnf install -y httpd php php-cli php-common php-fpm php-mysqlnd
<br> configs are here sudo vi /etc/httpd/conf/httpd.conf
<br> sudo systemctl enable httpd
<br> sudo systemctl start httpd