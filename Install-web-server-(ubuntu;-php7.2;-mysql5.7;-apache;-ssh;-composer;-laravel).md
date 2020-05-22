apt-get:
<pre>
sudo apt-get update
sudo apt-get install php7.2
sudo apt-get install php7.2-mbstring
sudo apt-get install php-xml
sudo apt-get install php7.2-gd
sudo apt-get install php7.2-mysql
sudo apt-get install php7.2-bcmath
sudo apt-get install php7.2-soap
sudo apt-get install php7.2-curl
sudo apt-get install zip unzip php-zip
sudo apt-get install vim
</pre>
apache2:
<pre>
sudo apt-get install apache2
vhost   /etc/apache2/sites-available/
sudo a2ensite racunsoft
sudo a2enmod rewrite
sudo vim /etc/apache2/apache2.conf
sudo service apache2 restart
https://www.digitalocean.com/community/questions/forbidden-you-don-t-have-permissions-to-access-on-this-server
</pre>
mysql:
<pre>
sudo apt-get install mysql-server-5.7 
sudo vim /etc/mysql/mysql.conf.d/mysqld.cnf 
bind-address 127.0.0.1 to bind-address 0.0.0.0 //remote control
sudo systemctl restart mysql.service
innodb_buffer_pool_size=100M

sudo mysql -u root

sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
sudo swapon --show

sudo swapoff -v /swapfile
sudo rm /swapfile

https://www.tecmint.com/clear-ram-memory-cache-buffer-and-swap-space-on-linux/

CREATE USER 'user'@'%' IDENTIFIED BY 'pass';
GRANT ALL PRIVILEGES ON *.* TO 'user'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
</pre>
ssh:
<pre>
ssh-keygen -t rsa -b 4096 -C "mail@mail.com"
</pre>
composer:
<pre>
php composer-setup.php
sudo mv composer.phar /usr/local/bin/composer
</pre>
git:
<pre>
sudo apt-get install git-all
</pre>
laravel:
<pre>
composer install
sudo chgrp -R www-data storage bootstrap/cache
sudo chmod -R ug+rwx storage bootstrap/cache
.env
php artisan key:generate
php artisan migrate --seed
</pre>
linux:
<pre>
sudo su -
df -h
crontab -e
grep CRON /var/log/syslog
sudo systemctl restart cron

chmod +x mysql-backup.sh
php artisan schedule:run

//truncate file
echo -n > filename
</pre>