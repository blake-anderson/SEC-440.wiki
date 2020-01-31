### Installing LAMP Stack with an external maria-db cluster

### Install Apache

yum install httpd

### Install PHP 7.2

Install repositories-

yum install epel-release yum-utils

yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm

yum-config-manager --enable remi-php72

yum install php php-common php-opcache php-mcrypt php-cli php-gd php-curl php-mysqlnd

### Create Database on MariaDB
Note- This guide is the second step to guide- https://github.com/blake-anderson/SEC-440/wiki/Creating-a-HA-MySQL-Cluster-with-MariaDB-Galera

This means the database is external, and is a cluster of actively synced DB instances.

On the master node-

mysql -u root -p

CREATE DATABASE wordpress CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;

GRANT ALL ON wordpress.* TO 'wordpressuser'@'localhost' IDENTIFIED BY 'password';

FLUSH PRIVILEGES;

EXIT;

Note: This database should now show up across all three nodes if the command SHOW DATABASES; is used in MySQL.

### Install Wordpress

cd /tmp && wget http://wordpress.org/latest.tar.gz

tar -xvzf latest.tar.gz -C /var/www/html

cd /var/www/html/wordpress

chown -R apache /var/www/html/wordpress

### Navigate to Webpage to Finalize Installation



