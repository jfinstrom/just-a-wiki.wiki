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
               jansson-devel
     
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
```

## TODO
* Compile dahdi optionally
* Actually install FreePBX
