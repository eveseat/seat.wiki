![SeAT](http://i.imgur.com/aPPOxSK.png)
This guide attempts to explain how to install SeAT onto a **CentOS 6.x** Server. A small amount of Linux experience is preferred when it comes to this guide, all though it is not entirely mandatory.

### getting started
We are going to assume you have root access to a fresh CentOS 6.x Server. Typically access is gained via SSH. All of the below commands are to be entered in the SSH terminal session for the installation & configuration of SeAT. If the server you want to install SeAT on is being used for other things too (such as hosting MySQL databases and or websites), then please keep that in mind while following this guide.

### table of contents
 * [Repositories](#repositories)
 * [Dependencies](#dependencies)

### repositories
Due to the nature of CentOS 6.x packaging and the limitations in getting 'bleeding edge' software with it, we need to add some extra software repositories in order to get SeAT running. These repositories are known as the [Fedora EPEL](https://fedoraproject.org/wiki/EPEL) and [Remi](http://rpms.famillecollet.com/) repositories. Adding these repositories will allow us to get access to PHP 5.5+ which is a requirement for SeAT.

To install / configure the required repositories, run the following commands:

#### epel
```
EPEL=epel-release-latest-6.noarch.rpm && curl -O https://dl.fedoraproject.org/pub/epel/$EPEL && yum localinstall -y $EPEL && rm -f $EPEL
```

#### remi
```
REMI=remi-release-6.rpm && curl -O http://rpms.remirepo.net/enterprise/$REMI && yum localinstall -y $REMI && rm -f $REMI
```

### dependencies
The very first thing we need to sort is the OS level dependencies for SeAT. Packages are installed using the `yum` package manager. So, as the `root` user, issue the following command: