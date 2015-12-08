![SeAT](http://i.imgur.com/aPPOxSK.png)
# Welcome to the seat wiki!

Please refer to the index on the side for installation instructions, documentation about SeAT internals and or development guidelines!

# Version 1 Release checklist
[[v1 Release Checklist|v1-Release-Checklist]]

## one line upgrader
```bash
curl -O https://raw.githubusercontent.com/eveseat/scripts/master/upgrade/upgrade-seat.sh && bash upgrade-seat.sh
```

## dangerous one line installers!
The word *dangerous* is there for a reason. These scripts assume the server is a fresh install of the base OS. Read the source first Luke!

* CentOS 6.x
```bash
curl -O https://raw.githubusercontent.com/eveseat/scripts/master/install/centos-6-x.sh && bash centos-6-x.sh
```

* CentOS 7.x
```bash
curl -O https://raw.githubusercontent.com/eveseat/scripts/master/install/centos-7-x.sh && bash centos-7-x.sh
```

* Ubuntu 14.04.x
```bash
curl -O https://raw.githubusercontent.com/eveseat/scripts/master/install/ubuntu-14-04-x.sh && bash ubuntu-14-04-x.sh
```