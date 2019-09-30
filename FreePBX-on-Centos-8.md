**In Progress**
# Base
* This was completed with CENTOS Stream 8.0.1905 Minimal install.
* Commands run as root user.
* This will use FreePBX 15 mainly due to community contributions to make it PHP 7 compatible.

# Steps
## Lets get up to date.
```
yum -y update
```
## Disable SELinux
```
sed -i 's/^SELINUX=.*/SELINUX=disabled/g' /etc/selinux/config
reboot
```
## Lets yum install a bunch of stuff
```
yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm
dnf config-manager --set-enabled PowerTools
yum -y groupinstall core base "Development Tools"
```
```
yum -y install mariadb-server \
               mariadb \
               php \
               php-mysqlnd \
               php-mbstring \
               tftp-server \
               httpd \
               ncurses-devel \
               sendmail \
               sendmail-cf \
               newt-devel \
               libxml2-devel \
               libtiff-devel \
               gtk2-devel \
               subversion \
               kernel-devel \
               git \
               php-process \
               crontabs \
               cronie \
               cronie-anacron \
               wget \
               vim \
               php-xml \
               sqlite-devel \
               net-tools \
               gnutls-devel \
               php-pear \
               mariadb-connector-odbc \
               libedit-devel \
               jansson-devel \
               php-json
     
```
## Add our user, don't run asterisk or apache as root
```
adduser asterisk --shell=/bin/false
```
## Install SOX
 See: [HERE](https://github.com/jfinstrom/just-a-wiki/wiki/Compiling-Sox-on-Centos-8)
## Compiling Asterisk
```
cd /usr/src
wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-16-current.tar.gz
tar -xzvf asterisk-16-current.tar.gz
```
Run ls -al you should see a folder like asterisk-16.x.x. In my case it is asterisk-16.5.1 **Update the next command appropriately**
```
cd asterisk-16.5.1
./contrib/scripts/install_prereq install
./configure --with-pjproject-bundled
make menuselect
```
In menu select under apps select app_macro, save and exit

```
make
make install
make basic-pbx
chkconfig --del asterisk
wget https://gist.githubusercontent.com/jfinstrom/8e81ad0eb2a9f9b286165d80e23b8adb/raw/a56fbe3fe543e62116190f7d8f26fce6d8f9fcb7/asterisk.conf -O /etc/asterisk/asterisk.conf
```
### Permission All the things
```
chown asterisk. /var/run/asterisk
chown -R asterisk. /etc/asterisk
chown -R asterisk. /var/{lib,log,spool}/asterisk
chown -R asterisk. /var/www/
```

## FreePBX Time
### Install node
```
yum -y install nodejs
```
### Enable and start MariaDB
```
systemctl enable mariadb.service
systemctl start mariadb
```
### Set some sane defaults for mariaDB
note press enter for root password and do not set one. choose defaults for everything else
```
mysql_secure_installation
```
### Conf updates
echo "upload_max_filesize = 120M" > /etc/php.d/99-freepbx.ini
sed -i 's/^\(User\|Group\).*/\1 asterisk/' /etc/httpd/conf/httpd.conf
sed -i 's/AllowOverride None/AllowOverride All/' /etc/httpd/conf/httpd.conf
### Enable and Start Apache
```
systemctl enable httpd.service
systemctl start httpd.service
```
### Actually now FreePBX
```
cd /usr/src
wget http://mirror.freepbx.org/modules/packages/freepbx/freepbx-15.0-latest.tgz
tar -xzvf freepbx-15.0-latest.tgz
cd freepbx
rm -rf ./upgrades/1.*
rm -rf ./upgrades/2.*
./start_asterisk start
./install -n
```

## TODO
* Compile dahdi optionally

