## Prep Work
If you haven't already add the epel repo
``` 
yum -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm
dnf config-manager --set-enabled PowerTools
```

## Yum install some needed libs

yum install gcc-c++ \
            libmad \
            libmad-devel \
            libid3tag \
            libid3tag-devel \
            lame-libs \
            lame-devel \
            flac-devel \
            libvorbis-devel
```
## Get to your source directory and get the source
```
cd /usr/src
git clone git://git.code.sf.net/p/sox/code sox
cd sox
autoreconf -i
./configure
make -s
make install
```
Now celebrate silently :)