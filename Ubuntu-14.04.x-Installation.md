![SeAT](http://i.imgur.com/aPPOxSK.png)
This guide attempts to explain how to install SeAT onto an **Ubuntu 14.0.4.x** Server. A small amount of Linux experience is preferred when it comes to this guide, all though it is not entirely mandatory. This guide assumes you want all of the available SeAT components installed (which is the default).

### getting started
We are going to assume you have root access to a fresh Ubuntu 14.04.x Server. Typically access is gained via SSH. All of the below commands are to be entered in the SSH terminal session for the installation & configuration of SeAT. If the server you want to install SeAT on is being used for other things too (such as hosting MySQL databases and or websites), then please keep that in mind while following this guide.

Packages are installed using the `aptitude` package manager as the `root` user.

### table of contents
 1. [Repositories](#repositories)  
   i. [Epel](#epel)  
   ii. [Remi](#remi)
 2. [Database](#database)
 3. [PHP & Apache](#php--apache)
 4. [Redis](#redis)
 5. [Composer and Git](#composer-and-git)
 6. [SeAT - Download](#seat-download)
 7. [SeAT - Permissions](#seat-permissions)
 8. [SELinux](#selinux)
 9. [SeAT - Setup](#seat-setup)
 10. [Supervisor](#supervisor)
 11. [Crontab](#crontab)
 12. [Webserver - Apache](#webserver---apache)  
   i. [Virtual Host Setup](#virtual-host-setup)
