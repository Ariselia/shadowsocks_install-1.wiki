# Enable CC 

---

BBR 目的是要尽量跑满带宽, 并且尽量不要有排队的情况, 效果并不比速锐差

Linux kernel 4.9+ 已支持 tcp_bbr 下面简单讲述基于KVM架构VPS如何开启

附:
[OpenVZ 架构VPS开启BBR](https://www.91yun.org/archives/4996) （容易导致判定滥用ban机，慎用！)

[Debian/Ubuntu TCP BBR 魔改版](https://moeclub.org/2017/06/24/278/)

---

# Debian 8 / Ubuntu 14

* 下载最新内核,最新内核查看[这里](http://kernel.ubuntu.com/~kernel-ppa/mainline)

 `wget http://kernel.ubuntu.com/~kernel-ppa/mainline/v4.10.17/linux-image-4.10.17-041017-generic_4.10.17-041017.201705201051_amd64.deb`

* 安装内核

`dpkg -i linux-image-4.*.deb`

* 删除旧内核(可选)

```
dpkg -l | grep linux-image 
apt-get purge 旧内核
```

* 更新 grub 系统引导文件并重启

```
update-grub
reboot
```

# CentOS 6


* Install new Linux kernel

```
rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
rpm -Uvh http://www.elrepo.org/elrepo-release-6-8.el6.elrepo.noarch.rpm
yum --enablerepo=elrepo-kernel install kernel-ml -y
```

* Check if new linux kernel is installed

```
rpm -qa | grep kernel
```

* Remove old kernel (optional)

`rpm -ev linux-???`

* Update grub configure file

```
sed -i 's:default=.*:default=0:g' /etc/grub.conf
reboot
```

安装完成后不要忘记修改 /boot/grub/menu.lst 和 /etc/grub.conf，将这两个文件中旧内核的启动项删除即可避免无法重启的问题。

---

# Enable BBR

开机后 `uname -r` 看看是不是内核 >= 4.9

执行 `lsmod | grep bbr`，如果结果中没有 `tcp_bbr` 的话就先执行

```
modprobe tcp_bbr
echo "tcp_bbr" >> /etc/modules-load.d/modules.conf
```

Then

```
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
```

* Save confs

`sysctl -p`

# Check

执行

```
sysctl net.ipv4.tcp_available_congestion_control
sysctl net.ipv4.tcp_congestion_control
```

如果结果都有 bbr, 则证明你的内核已开启 bbr

执行 `lsmod | grep bbr`, 看到有 `tcp_bbr` 模块即说明 `bbr` 已启动
















