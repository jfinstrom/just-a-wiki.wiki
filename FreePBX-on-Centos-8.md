**In Progress**
# Base
* This was completed with CENTOS Stream 8.0.1905 Minimal install.
* Commands run as root user.

# Steps
Disable SELinux
```
sed -i 's/^SELINUX=.*/SELINUX=disabled/g' /etc/selinux/config
reboot
```