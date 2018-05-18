**Setting up project**

https://laravel.com/docs/5.6/installation

clone into /var/www/html/

install mysql 
run mysql -u root -p (qwerty)
mysql> set GLOBAL sql_mode="";

run script:`CREATE DATABASE `Bibliotheek` /*!40100 DEFAULT CHARACTER SET latin1 */
//restart mysql
sudo /etc/init.d/mysql restart
[ ok ] Restarting mysql (via systemctl): mysql.service.

go to cd bibliotheek

php artisan db:seed

php artisan serve

goto [Acato bibliotheek](http://127.0.0.1:8000/)

login in menu with 
  **chris@scotch.io**
 **awesome**


