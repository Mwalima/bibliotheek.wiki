**Setting up project**

https://laravel.com/docs/5.6/installation

clone into /var/www/html/

go to cd bibliotheek

php artisan serve



run docker form insitd folder
`docker-compose build

(drink coffee!!)
`docker-compose up


goto [Acato bibliotheek](http://127.0.0.1:8000/)

login in menu with 
  **chris@scotch.io**
 **awesome**


**if you can not insert user**
`mysql -u root -p
Enter password: (qwerty)
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 6
Server version: 5.7.22 MySQL Community Server (GPL)

Copyright (c) 2000, 2018, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> set GLOBAL sql_mode="";
Query OK, 0 rows affected (0,00 sec)

mysql> exit
Bye
mpthuispc@mpthuispc-X555LD:~$ sudo /etc/init.d/mysql restart
[ ok ] Restarting mysql (via systemctl): mysql.service.
