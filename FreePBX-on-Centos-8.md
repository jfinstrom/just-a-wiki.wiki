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
               unixODBC \
               unixOBDC-devel \
               openssl-devel \
               cmake \
               mariadb-connector-c-devel
               
```
## cant yum install lets compile...
### OBDC connector
```
wget https://download.fedoraproject.org/pub/fedora/linux/development/rawhide/Everything/source/tree/Packages/m/mariadb-connector-odbc-3.1.3-1.fc32.src.rpm
rpmbuild --rebuild mariadb-connector-odbc-3.1.3-1.fc32.src.rpm
rpm -ivh /root/rpmbuild/RPMS/x86_64/mariadb-connector-odbc-3.1.3-1.el8.x86_64.rpm
```

## TODO
* compile sox
* Compile asterisk
* Compile dahdi optionally
* Actually install FreePBX
