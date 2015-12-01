![SeAT](http://i.imgur.com/aPPOxSK.png)
This guide attempts to explain how to install SeAT onto a **Ubuntu Server 14.0 (LTS)**. A small amount of Linux experience is preferred when it comes to this guide, all though it is not entirely mandatory. This guide assumes you want all of the available SeAT components installed (which is the default).

### getting started
We are going to assume you have root access to a fresh Ubuntu Server 14.0 (LTS). Typically access is gained via SSH. All of the below commands are to be entered in the SSH terminal session for the installation & configuration of SeAT. If the server you want to install SeAT on is being used for other things too (such as hosting MySQL databases and or websites), then please keep that in mind while following this guide.

### table of contents
 1. [Database](#database)
 2. [Nginx](#nginx)
 3. [PHP5 FPM](#php5fpm)
 4. [Redis](#redis)
 5. [Composer and Git](#composer-and-git)
 6. [SeAT](#seat)
  i.[SeAT - Download](#seat-download)
  ii.[SeAT - Permissions](#seat-permissions)
  iii.[SeAT - Setup](#seat-setup)
 7. [Supervisor](#supervisor)
 8. [Crontab](#crontab)

### database
SeAT relies **heavily** on a database to function. Everything it learns is stored here, along with things such as user accounts for your users etc. It comes without saying that database security is a very important aspect too. So, ensure that you choose very strong passwords for your installation where required.

Lets install the database server first:
```
sudo apt-get install mysql-server -y
```

Work in progress

mysql+nginx+php-fpm+seat_install

ETA : this week