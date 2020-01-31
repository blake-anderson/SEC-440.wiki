### Installing LAMP Stack with an external maria-db cluster

### Install Apache

yum install httpd

### Install PHP 7.2

Install repositories-

yum install epel-release yum-utils

yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm

yum-config-manager --enable remi-php72

yum install php php-common php-opcache php-mcrypt php-cli php-gd php-curl php-mysqlnd

### Install Wordpress

cd /tmp && wget http://wordpress.org/latest.tar.gz

tar -xvzf latest.tar.gz -C /var/www/html

cd /var/www/html/wordpress

chown -R apache /var/www/html/wordpress


### Navigate to Webpage to Finalize Installation



