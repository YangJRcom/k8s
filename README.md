# 二进制安装Kubernetes(k8s) v1.34.0 ARM64版

## kubernetes (k8s) 二进制高可用安装部署，支持IPV4/ 三主机两节点安装部署教程。

# 1.环境


| 主机名称         | IP地址          | 说明  | 软件  |
|--------------|---------------| --- | --- |
| k8s-master01 | 192.168.1.101 | master节点 | kube-apiserver、kube-controller-manager、kube-scheduler、etcd、<br />kubelet、kube-proxy、nfs-client、haproxy、keepalived |
| k8s-master02 | 192.168.1.102 | master节点 | kube-apiserver、kube-controller-manager、kube-scheduler、etcd、<br />kubelet、kube-proxy、nfs-client、haproxy、keepalived |
| k8s-master03 | 192.168.1.103 | master节点 | kube-apiserver、kube-controller-manager、kube-scheduler、etcd、<br />kubelet、kube-proxy、nfs-client、haproxy、keepalived |
| k8s-node01   | 192.168.1.104 | node节点 | kubelet、kube-proxy、nfs-client |
| k8s-mode02   | 192.168.1.105 | node节点 | kubelet、kube-proxy、nfs-client |
| k8s-lb       | 192.168.1.106 | VIP |     |

详细版本


| 软件 | 软件                                             |
|--|------------------------------------------------|
| cni_plugins_version | cni-plugins-linux-arm64-v1.7.1.tgz             |
| cri_containerd_cni_version | containerd-1.6.32-linux-arm64.tar.g(CentOS8 containerd 版本太高，不兼容 glibc 2.28 ) |
| crictl_version | crictl-v1.34.0-linux-arm64.tar.gz              |
| cri_dockerd_version |                                                |
| etcd_version | etcd-v3.5.26-linux-arm64.tar.gz                |
| cfssl_version | cfssl_1.6.4_linux_arm64                        |
| cfssljson | cfssljson_1.6.4_linux_arm64                    |
| kubernetes_server_version | kubernetes-server-linux-arm64.tar.gz(1.34)     |
| docker_version |                                                |
| runc_version |                                                |
| kernel_version |                                                |
| helm_version |                                                |
| nginx_version |                                                |

```
网段  <br>

IPv4   <br>
物理主机：192.168.1.0/24  <br>
service：10.96.0.0/12  <br>
pod：172.16.0.0/12 <br>

## 1.1基础环境配置
模版机包括软件如下：
[root@localhost software]# `ls -al`
-rw-r--r--  1 root  root   11730944 Feb  1 18:25 cfssl_1.6.4_linux_arm64
-rw-r--r--  1 root  root    7471104 Feb  1 18:24 cfssljson_1.6.4_linux_arm64
-rw-r--r--  1 root  root   52206023 Feb  1 18:24 cni-plugins-linux-arm64-v1.7.1.tgz
-rw-r--r--  1 root  root   32135592 Feb  1 18:23 containerd-1.6.32-linux-arm64.tar.g
-rw-r--r--  1 root  root   18231469 Feb  1 18:23 crictl-v1.34.0-linux-arm64.tar.gz
-rw-r--r--  1 root  root   20404159 Feb  1 18:26 etcd-v3.5.26-linux-arm64.tar.gz
-rw-r--r--  1 root  root  304758310 Feb  1 18:26 kubernetes-server-linux-arm64.tar.gz
[root@localhost software]# 

#### -------------模版机--------------配置hosts文件
[root@localhost software]# `cat /etc/hosts`
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

192.168.1.100 ks8-master00
192.168.1.101 k8s-master01
192.168.1.102 k8s-master02
192.168.1.103 k8s-master03
192.168.1.104 k8s-node01
192.168.1.105 k8s-node02
192.168.1.106 k8s-lb

#### 设置 yum 源


sudo tee /etc/yum.repos.d/CentOS-Base.repo > /dev/null <<'EOF'
[baseos]
name=CentOS-8 BaseOS
baseurl=https://mirror.nju.edu.cn/centos-vault/8.5.2111/BaseOS/aarch64/os/
gpgcheck=1
enabled=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-centosofficial

[appstream]
name=CentOS-8 AppStream
baseurl=https://mirror.nju.edu.cn/centos-vault/8.5.2111/AppStream/aarch64/os/
gpgcheck=1
enabled=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-centosofficial

[extras]
name=CentOS-8 Extras
baseurl=https://mirror.nju.edu.cn/centos-vault/8.5.2111/extras/aarch64/os/
gpgcheck=1
enabled=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-centosofficial
EOF

sudo dnf clean all
sudo dnf makecache

 安装必要的软件包
repotrack --arch aarch64 --skip-broken wget psmisc vim net-tools nfs-utils telnet \
device-mapper-persistent-data lvm2 git network-scripts tar curl gcc \
keepalived haproxy chrony sshpass ipvsadm ipset sysstat \
conntrack libseccomp
```
#### 其他必要操作
```
关闭防火墙
systemctl disable --now firewalld
关闭SELinux
setenforce 0
sed -i 's#SELINUX=enforcing#SELINUX=disabled#g' /etc/selinux/config

[root@localhost yum.repos.d]# systemctl disable --now firewalld
[root@localhost yum.repos.d]# setenforce 0
setenforce: SELinux is disabled
[root@localhost yum.repos.d]# sed -i 's#SELINUX=enforcing#SELINUX=disabled#g' /etc/selinux/config
[root@localhost yum.repos.d]# 

关闭交换分区
sed -ri 's/.*swap.*/#&/' /etc/fstab
swapoff -a && sysctl -w vm.swappiness=0

cat /etc/fstab

[root@localhost yum.repos.d]# sed -ri 's/.*swap.*/#&/' /etc/fstab
[root@localhost yum.repos.d]# swapoff -a && sysctl -w vm.swappiness=0
vm.swappiness = 0
[root@localhost yum.repos.d]# cat /etc/fstab

#
# /etc/fstab
# Created by anaconda on Tue Jan 27 12:31:06 2026
#
# Accessible filesystems, by reference, are maintained under '/dev/disk/'.
# See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info.
#
# After editing this file, run 'systemctl daemon-reload' to update systemd
# units generated from this file.
#
/dev/mapper/cl_fedora-root /                       xfs     defaults        0 0
UUID=e3485b4f-2ef3-464c-83f7-ff672430eb00 /boot                   ext4    defaults        1 2
UUID=0064-A0CB          /boot/efi               vfat    umask=0077,shortname=winnt 0 2
##/dev/mapper/cl_fedora-swap none                    swap    defaults        0 0

网络配置
systemctl disable --now NetworkManager
systemctl start network && systemctl enable network

[root@localhost yum.repos.d]# systemctl disable --now NetworkManager
Removed /etc/systemd/system/multi-user.target.wants/NetworkManager.service.
Removed /etc/systemd/system/dbus-org.freedesktop.nm-dispatcher.service.
Removed /etc/systemd/system/network-online.target.wants/NetworkManager-wait-online.service.
[root@localhost yum.repos.d]# systemctl start network && systemctl enable network
network.service is not a native service, redirecting to systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable network

```

#### 进行虚拟机克隆 

```
k8s-master01
[root@k8s-master01 ~]# ifconfig
ens160: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.101  netmask 255.255.255.0  broadcast 192.168.1.255
        inet6 240e:359:a1a:ec00:20c:29ff:fe35:9f7c  prefixlen 64  scopeid 0x0<global>
        inet6 fe80::20c:29ff:fe35:9f7c  prefixlen 64  scopeid 0x20<link>
        ether 00:0c:29:35:9f:7c  txqueuelen 1000  (Ethernet)
        RX packets 678  bytes 134967 (131.8 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 220  bytes 24631 (24.0 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 51  memory 0x3fe00000-3fe20000  

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 22  bytes 1980 (1.9 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 22  bytes 1980 (1.9 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

[root@k8s-master01 ~]# cat /etc/hostname
k8s-master01
[root@k8s-master01 ~]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

192.168.1.100 ks8-master00
192.168.1.101 k8s-master01
192.168.1.102 k8s-master02
192.168.1.103 k8s-master03
192.168.1.104 k8s-node01
192.168.1.105 k8s-node02
192.168.1.106 k8s-lb

k8s-master02
[root@k8s-master02 ~]# ifconfig
ens160: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.102  netmask 255.255.255.0  broadcast 192.168.1.255
        inet6 240e:359:a1a:ec00:20c:29ff:fe9a:9df7  prefixlen 64  scopeid 0x0<global>
        inet6 fe80::20c:29ff:fe9a:9df7  prefixlen 64  scopeid 0x20<link>
        ether 00:0c:29:9a:9d:f7  txqueuelen 1000  (Ethernet)
        RX packets 539  bytes 120367 (117.5 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 138  bytes 15659 (15.2 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 51  memory 0x3fe00000-3fe20000  

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

[root@k8s-master02 ~]# cat /etc/hostname
k8s-master02
[root@k8s-master02 ~]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

192.168.1.100 ks8-master00
192.168.1.101 k8s-master01
192.168.1.102 k8s-master02
192.168.1.103 k8s-master03
192.168.1.104 k8s-node01
192.168.1.105 k8s-node02
192.168.1.106 k8s-lb

k8s-master03
colin@ColindeMacBook-Pro ~ % ssh -p 22 root@192.168.1.103
root@192.168.1.103's password: 
Activate the web console with: systemctl enable --now cockpit.socket

Last login: Sun Feb  1 19:55:20 2026
[root@k8s-master03 ~]# ifconfig
ens160: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.103  netmask 255.255.255.0  broadcast 192.168.1.255
        inet6 240e:359:a1a:ec00:20c:29ff:fed1:6e09  prefixlen 64  scopeid 0x0<global>
        inet6 fe80::20c:29ff:fed1:6e09  prefixlen 64  scopeid 0x20<link>
        ether 00:0c:29:d1:6e:09  txqueuelen 1000  (Ethernet)
        RX packets 501  bytes 119330 (116.5 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 122  bytes 14279 (13.9 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 51  memory 0x3fe00000-3fe20000  

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

[root@k8s-master03 ~]# cat /etc/hostname
k8s-master03
[root@k8s-master03 ~]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

192.168.1.100 ks8-master00
192.168.1.101 k8s-master01
192.168.1.102 k8s-master02
192.168.1.103 k8s-master03
192.168.1.104 k8s-node01
192.168.1.105 k8s-node02
192.168.1.106 k8s-lb

k8s-node01
colin@ColindeMacBook-Pro ~ % ssh -p 22 root@192.168.1.104
root@192.168.1.104's password: 
Activate the web console with: systemctl enable --now cockpit.socket

Last login: Sun Feb  1 19:56:03 2026
[root@k8s-node01 ~]# ifconfig
ens160: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.104  netmask 255.255.255.0  broadcast 192.168.1.255
        inet6 fe80::20c:29ff:fe88:5db7  prefixlen 64  scopeid 0x20<link>
        inet6 240e:359:a1a:ec00:20c:29ff:fe88:5db7  prefixlen 64  scopeid 0x0<global>
        ether 00:0c:29:88:5d:b7  txqueuelen 1000  (Ethernet)
        RX packets 446  bytes 105929 (103.4 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 118  bytes 14007 (13.6 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 51  memory 0x3fe00000-3fe20000  

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

[root@k8s-node01 ~]# cat /etc/hostname
k8s-node01
[root@k8s-node01 ~]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

192.168.1.100 ks8-master00
192.168.1.101 k8s-master01
192.168.1.102 k8s-master02
192.168.1.103 k8s-master03
192.168.1.104 k8s-node01
192.168.1.105 k8s-node02
192.168.1.106 k8s-lb

k8s-node02
colin@ColindeMacBook-Pro ~ % ssh -p 22 root@192.168.1.105
root@192.168.1.105's password: 
Activate the web console with: systemctl enable --now cockpit.socket

Last login: Sun Feb  1 19:56:40 2026
[root@k8s-node02 ~]# ifconfig
ens160: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.105  netmask 255.255.255.0  broadcast 192.168.1.255
        inet6 240e:359:a1a:ec00:20c:29ff:fe79:3c92  prefixlen 64  scopeid 0x0<global>
        inet6 fe80::20c:29ff:fe79:3c92  prefixlen 64  scopeid 0x20<link>
        ether 00:0c:29:79:3c:92  txqueuelen 1000  (Ethernet)
        RX packets 421  bytes 103070 (100.6 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 110  bytes 13297 (12.9 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 51  memory 0x3fe00000-3fe20000  

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

[root@k8s-node02 ~]# cat /etc/hostname
k8s-node02
[root@k8s-node02 ~]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

192.168.1.100 ks8-master00
192.168.1.101 k8s-master01
192.168.1.102 k8s-master02
192.168.1.103 k8s-master03
192.168.1.104 k8s-node01
192.168.1.105 k8s-node02
192.168.1.106 k8s-lb
```

#### 同步时间
```

k8s-master01/k8s-master02/k8s-master03/ 执行
# 安装 chrony
yum install chrony -y

# 配置 chrony（示例以 192.168.1.31 为主节点 IP）
cat > /etc/chrony.conf << EOF
pool ntp.aliyun.com iburst
driftfile /var/lib/chrony/drift
makestep 1.0 3
rtcsync
allow 192.168.1.0/24
keyfile /etc/chrony.keys
leapsectz right/UTC
logdir /var/log/chrony

# 如果多 master，可以互相同步
server 192.168.1.102 iburst
server 192.168.1.103 iburst
server 192.168.1.101 iburst
EOF

# 启动 chrony 并开机自启
systemctl restart chronyd
systemctl enable chronyd

所有node节点执行 

# 安装 chrony
yum install chrony -y

# 配置 chrony 指向 master 节点
cat > /etc/chrony.conf << EOF
server 192.168.1.101 iburst
server 192.168.1.102 iburst
server 192.168.1.103 iburst
driftfile /var/lib/chrony/drift
makestep 1.0 3
rtcsync
keyfile /etc/chrony.keys
leapsectz right/UTC
logdir /var/log/chrony
EOF

# 启动 chrony 并开机自启
systemctl restart chronyd
systemctl enable chronyd


配置 ulimit （所有主机master/node）
ulimit -SHn 65535
cat >> /etc/security/limits.conf << 'EOF'
* soft nofile 655360
* hard nofile 131072
* soft nproc 655350
* hard nproc 655350
* soft memlock unlimited
* hard memlock unlimited
EOF

systemctl daemon-reexec

# 配置免密登陆（master0->其他）
ssh-keygen -t rsa  #  一路回车
for i in k8s-master01 k8s-master02 k8s-master03 k8s-node01 k8s-node02; do ssh-copy-id -i .ssh/id_rsa.pub $i; done


ARM + CentOS 8 + K8s 不建议升级内核

*************************************************************************************************************************************************************
非arm架构可以参考以下命令升级内核
yum install https://www.elrepo.org/elrepo-release-8.el8.elrepo.noarch.rpm -y 
sed -i "s@mirrorlist@#mirrorlist@g" /etc/yum.repos.d/elrepo.repo 
sed -i "s@elrepo.org/linux@mirrors.tuna.tsinghua.edu.cn/elrepo@g" /etc/yum.repos.d/elrepo.repo 

# 查看可用安装包
yum  --disablerepo="*"  --enablerepo="elrepo-kernel"  list  available
# 安装最新的内核
# 我这里选择的是稳定版kernel-ml   如需更新长期维护版本kernel-lt  
yum -y --enablerepo=elrepo-kernel  install  kernel-ml

# 查看已安装那些内核
rpm -qa | grep kernel

# 查看默认内核
grubby --default-kernel

# 若不是最新的使用命令设置
grubby --set-default $(ls /boot/vmlinuz-* | grep elrepo)

# 重启生效
reboot

# v8 整合命令为：
yum install https://www.elrepo.org/elrepo-release-8.el8.elrepo.noarch.rpm -y ; sed -i "s@mirrorlist@#mirrorlist@g" /etc/yum.repos.d/elrepo.repo ; sed -i "s@elrepo.org/linux@mirrors.tuna.tsinghua.edu.cn/elrepo@g" /etc/yum.repos.d/elrepo.repo ; yum  --disablerepo="*"  --enablerepo="elrepo-kernel"  list  available -y ; yum  --enablerepo=elrepo-kernel  install kernel-lt -y ; grubby --default-kernel ; reboot 
**************************************************************************************************************************************************************

所有master、node 都执行 

cat >> /etc/modules-load.d/ipvs.conf <<EOF
ip_vs
ip_vs_rr
ip_vs_wrr
ip_vs_sh
nf_conntrack
ip_tables
ip_set
xt_set
ipt_set
ipt_rpfilter
ipt_REJECT
ipip
EOF

[root@k8s-master01 ~]# cat >> /etc/modules-load.d/ipvs.conf <<EOF
> ip_vs
> ip_vs_rr
> ip_vs_wrr
> ip_vs_sh
> nf_conntrack
> ip_tables
> ip_set
> xt_set
> ipt_set
> ipt_rpfilter
> ipt_REJECT
> ipip
> EOF
[root@k8s-master01 ~]# systemctl restart systemd-modules-load.service
[root@k8s-master01 ~]# lsmod | grep -e ip_vs -e nf_conntrack
ip_vs_ftp              20480  0
nf_nat                 49152  1 ip_vs_ftp
ip_vs_sed              16384  0
ip_vs_nq               16384  0
ip_vs_fo               16384  0
ip_vs_sh               20480  0
ip_vs_dh               20480  0
ip_vs_lblcr            24576  0
ip_vs_lblc             20480  0
ip_vs_wrr              20480  0
ip_vs_rr               20480  0
ip_vs_wlc              16384  0
ip_vs_lc               16384  0
ip_vs                 180224  24 ip_vs_wlc,ip_vs_rr,ip_vs_dh,ip_vs_lblcr,ip_vs_sh,ip_vs_fo,ip_vs_nq,ip_vs_lblc,ip_vs_wrr,ip_vs_lc,ip_vs_sed,ip_vs_ftp
nf_conntrack          172032  2 nf_nat,ip_vs
nf_defrag_ipv6         24576  2 nf_conntrack,ip_vs
nf_defrag_ipv4         16384  1 nf_conntrack


到此主机方面的的就配置结束
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
```
#### k8s 组件安装
```
我安装的是Containerd作为容器运行时,以前版本是Docker
CNI 安装 是POD 的 网络基础插件（所有集群主机都执行）
mkdir -p /etc/cni/net.d /opt/cni/bin
tar xf cni-plugins-linux-arm64-v*.tgz -C /opt/cni/bin/
tar -xzf containerd-*-linux-arm64.tar.gz -C /usr/local/

cat > /etc/systemd/system/containerd.service <<EOF
[Unit]
Description=containerd container runtime
Documentation=https://containerd.io
After=network.target local-fs.target

[Service]
ExecStartPre=-/sbin/modprobe overlay
ExecStart=/usr/local/bin/containerd
Type=notify
Delegate=yes
KillMode=process
Restart=always
RestartSec=5
LimitNPROC=infinity
LimitCORE=infinity
LimitNOFILE=infinity
TasksMax=infinity
OOMScoreAdjust=-999

[Install]
WantedBy=multi-user.target
EOF

[root@k8s-node02 software]# tar xf cni-plugins-linux-arm64-v*.tgz -C /opt/cni/bin/
[root@k8s-node02 software]# tar -xzf containerd-*-linux-arm64.tar.gz -C /usr/local/
[root@k8s-node02 software]# chmod +x /usr/local/bin/ctr /usr/local/bin/containerd /usr/local/bin/containerd-shim* /usr/local/bin/containerd-stress
[root@k8s-node02 software]# cat > /etc/systemd/system/containerd.service <<EOF
> [Unit]
> Description=containerd container runtime
> Documentation=https://containerd.io
> After=network.target local-fs.target
> 
> [Service]
> ExecStartPre=-/sbin/modprobe overlay
> ExecStart=/usr/local/bin/containerd
> Type=notify
> Delegate=yes
> KillMode=process
> Restart=always
> RestartSec=5
> LimitNPROC=infinity
> LimitCORE=infinity
> LimitNOFILE=infinity
> TasksMax=infinity
> OOMScoreAdjust=-999
> 
> [Install]
> WantedBy=multi-user.target
> EOF
 

配置 containerd 所需模版
cat <<EOF | sudo tee /etc/modules-load.d/containerd.conf
overlay
br_netfilter
EOF
[root@k8s-master01 software]# cat <<EOF | sudo tee /etc/modules-load.d/containerd.conf
> overlay
> br_netfilter
> EOF
加载模块
systemctl restart systemd-modules-load.service

配置containerd 所需内核
cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF

[root@k8s-master03 software]# cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
> net.bridge.bridge-nf-call-iptables  = 1
> net.ipv4.ip_forward                 = 1
> net.bridge.bridge-nf-call-ip6tables = 1
> EOF
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-ip6tables = 1

加载内核
sysctl --system
[root@k8s-master01 software]# sysctl --system
* Applying /usr/lib/sysctl.d/10-default-yama-scope.conf ...
kernel.yama.ptrace_scope = 0
* Applying /usr/lib/sysctl.d/50-coredump.conf ...
kernel.core_pattern = |/usr/lib/systemd/systemd-coredump %P %u %g %s %t %c %h %e
kernel.core_pipe_limit = 16
* Applying /usr/lib/sysctl.d/50-default.conf ...
kernel.sysrq = 16
kernel.core_uses_pid = 1
kernel.kptr_restrict = 1
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.all.promote_secondaries = 1
net.core.default_qdisc = fq_codel
fs.protected_hardlinks = 1
fs.protected_symlinks = 1
* Applying /usr/lib/sysctl.d/50-libkcapi-optmem_max.conf ...
net.core.optmem_max = 81920
* Applying /usr/lib/sysctl.d/50-pid-max.conf ...
kernel.pid_max = 4194304
* Applying /etc/sysctl.d/99-kubernetes-cri.conf ...
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-ip6tables = 1
* Applying /etc/sysctl.d/99-sysctl.conf ...
* Applying /etc/sysctl.conf ...

创建containerd 默认配置文件
mkdir -p /etc/containerd
containerd config default | tee /etc/containerd/config.toml

# 修改Containerd的配置文件

sed -i "s#SystemdCgroup\ \=\ false#SystemdCgroup\ \=\ true#g" /etc/containerd/config.toml
cat /etc/containerd/config.toml | grep SystemdCgroup

# 沙箱pause镜像
sed -i "s#registry.k8s.io#registry.aliyuncs.com/google_containers#g" /etc/containerd/config.toml
cat /etc/containerd/config.toml | grep sandbox
sed -i 's#pause:3.6#pause:3.9#g' /etc/containerd/config.toml
grep sandbox_image /etc/containerd/config.toml

[root@k8s-node02 software]# cat /etc/containerd/config.toml | grep SystemdCgroup
            SystemdCgroup = true
[root@k8s-node02 software]# cat /etc/containerd/config.toml | grep sandbox
    sandbox_image = "registry.aliyuncs.com/google_containers/pause:3.9"
找到对应的位置添加以下内容
vim /etc/containerd/config.toml 
[plugins."io.containerd.grpc.v1.cri".registry.mirrors]
[plugins."io.containerd.grpc.v1.cri".registry.mirrors."docker.io"]
  endpoint = ["https://registry.aliyuncs.com"]
[plugins."io.containerd.grpc.v1.cri".registry.mirrors."k8s.gcr.io"]
  endpoint = ["https://registry.aliyuncs.com/google_containers"]

启动并设置为开机启动
systemctl daemon-reload
# 用于重新加载systemd管理的单位文件。当你新增或修改了某个单位文件（如.service文件、.socket文件等），需要运行该命令来刷新systemd对该文件的配置。

systemctl enable --now containerd.service
# 启用并立即启动docker.service单元。docker.service是Docker守护进程的systemd服务单元。

systemctl stop containerd.service
# 停止运行中的docker.service单元，即停止Docker守护进程。

systemctl start containerd.service
# 启动docker.service单元，即启动Docker守护进程。

systemctl restart containerd.service
# 重启docker.service单元，即重新启动Docker守护进程。

systemctl status containerd.service
# 显示docker.service单元的当前状态，包括运行状态、是否启用等信息。

配置crictl客户端连接的运行时位置
tar xf crictl-v*-linux-arm64.tar.gz -C /usr/bin/
#生成配置文件
cat > /etc/crictl.yaml <<EOF
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
EOF

#测试
systemctl restart  containerd
crictl info


k8s与etcd下载及安装（仅在master01操作）
tar -xf kubernetes-server-linux-arm64.tar.gz  --strip-components=3 -C /usr/local/bin kubernetes/server/bin/kube{let,ctl,-apiserver,-controller-manager,-scheduler,-proxy}
tar -xf etcd*.tar.gz && mv etcd-*/etcd /usr/local/bin/ && mv etcd-*/etcdctl /usr/local/bin/
[root@k8s-master01 software]# ll /usr/local/bin/
total 488240
-rwxr-xr-x 1 root  root  39795848 May 23  2024 containerd
-rwxr-xr-x 1 root  root   7864320 May 23  2024 containerd-shim
-rwxr-xr-x 1 root  root   9830400 May 23  2024 containerd-shim-runc-v1
-rwxr-xr-x 1 root  root   9830400 May 23  2024 containerd-shim-runc-v2
-rwxr-xr-x 1 root  root  17760256 May 23  2024 containerd-stress
-rwxr-xr-x 1 root  root  20316160 May 23  2024 ctr
-rwxr-xr-x 1 colin colin 24379576 Dec 18 03:29 etcd
-rwxr-xr-x 1 colin colin 18940088 Dec 18 03:29 etcdctl
-rwxr-xr-x 1 root  root  79757496 Sep 10 03:57 kube-apiserver
-rwxr-xr-x 1 root  root  67633336 Sep 10 03:57 kube-controller-manager
-rwxr-xr-x 1 root  root  42664120 Sep 10 03:57 kube-proxy
-rwxr-xr-x 1 root  root  46596280 Sep 10 03:57 kube-scheduler
-rwxr-xr-x 1 root  root  58130616 Sep 10 03:57 kubectl
-rwxr-xr-x 1 root  root  56426788 Sep 10 03:57 kubelet
[root@k8s-master01 software]# kubelet --version
Kubernetes v1.34.1
[root@k8s-master01 software]# etcdctl version
etcdctl version: 3.5.26
API version: 3.5


将组件发送至其他k8s节点
Master='k8s-master02 k8s-master03'
Work='k8s-node01 k8s-node02'

# 拷贝master组件
for NODE in $Master; do echo $NODE; scp /usr/local/bin/kube{let,ctl,-apiserver,-controller-manager,-scheduler,-proxy} $NODE:/usr/local/bin/; scp /usr/local/bin/etcd* $NODE:/usr/local/bin/; done

# 该命令是一个for循环，对于在$Master变量中的每个节点，执行以下操作：
# 
# 1. 打印出节点的名称。
# 2. 使用scp命令将/usr/local/bin/kubelet、kubectl、kube-apiserver、kube-controller-manager、kube-scheduler和kube-proxy文件复制到节点的/usr/local/bin/目录下。
# 3. 使用scp命令将/usr/local/bin/etcd*文件复制到节点的/usr/local/bin/目录下。


# 拷贝work组件
for NODE in $Work; do echo $NODE; scp /usr/local/bin/kube{let,-proxy} $NODE:/usr/local/bin/ ; done
# 该命令是一个for循环，对于在$Master变量中的每个节点，执行以下操作：
# 
# 1. 打印出节点的名称。
# 2. 使用scp命令将/usr/local/bin/kubelet和kube-proxy文件复制到节点的/usr/local/bin/目录下。



相关证书生成
cp cfssl_*_linux_arm64 /usr/local/bin/cfssl
cp cfssljson_*_linux_arm64 /usr/local/bin/cfssljson
[root@k8s-master01 software]# cp cfssl_*_linux_arm64 /usr/local/bin/cfssl
[root@k8s-master01 software]# cp cfssljson_*_linux_arm64 /usr/local/bin/cfssljson
[root@k8s-master01 software]# chmod +x /usr/local/bin/cfssl /usr/local/bin/cfssljson


所有master节点创建证书存放目录
mkdir /etc/etcd/ssl -p

# 写入生成证书所需的配置文件
cat > ca-config.json << EOF 
{
  "signing": {
    "default": {
      "expiry": "876000h"
    },
    "profiles": {
      "kubernetes": {
        "usages": [
            "signing",
            "key encipherment",
            "server auth",
            "client auth"
        ],
        "expiry": "876000h"
      }
    }
  }
}
EOF
# 这段配置文件是用于配置加密和认证签名的一些参数。
# 
# 在这里，有两个部分：`signing`和`profiles`。
# 
# `signing`包含了默认签名配置和配置文件。
# 默认签名配置`default`指定了证书的过期时间为`876000h`。`876000h`表示证书有效期为100年。
# 
# `profiles`部分定义了不同的证书配置文件。
# 在这里，只有一个配置文件`kubernetes`。它包含了以下`usages`和过期时间`expiry`：
# 
# 1. `signing`：用于对其他证书进行签名
# 2. `key encipherment`：用于加密和解密传输数据
# 3. `server auth`：用于服务器身份验证
# 4. `client auth`：用于客户端身份验证
# 
# 对于`kubernetes`配置文件，证书的过期时间也是`876000h`，即100年。

cat > etcd-ca-csr.json  << EOF 
{
  "CN": "etcd",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "etcd",
      "OU": "Etcd Security"
    }
  ],
  "ca": {
    "expiry": "876000h"
  }
}
EOF
# 这是一个用于生成证书签名请求（Certificate Signing Request，CSR）的JSON配置文件。JSON配置文件指定了生成证书签名请求所需的数据。
# 
# - "CN": "etcd" 指定了希望生成的证书的CN字段（Common Name），即证书的主题，通常是该证书标识的实体的名称。
# - "key": {} 指定了生成证书所使用的密钥的配置信息。"algo": "rsa" 指定了密钥的算法为RSA，"size": 2048 指定了密钥的长度为2048位。
# - "names": [] 包含了生成证书时所需的实体信息。在这个例子中，只包含了一个实体，其相关信息如下：
#   - "C": "CN" 指定了实体的国家/地区代码，这里是中国。
#   - "ST": "Beijing" 指定了实体所在的省/州。
#   - "L": "Beijing" 指定了实体所在的城市。
#   - "O": "etcd" 指定了实体的组织名称。
#   - "OU": "Etcd Security" 指定了实体所属的组织单位。
# - "ca": {} 指定了生成证书时所需的CA（Certificate Authority）配置信息。
#   - "expiry": "876000h" 指定了证书的有效期，这里是876000小时。
# 
# 生成证书签名请求时，可以使用这个JSON配置文件作为输入，根据配置文件中的信息生成相应的CSR文件。然后，可以将CSR文件发送给CA进行签名，以获得有效的证书。

# 生成etcd证书和etcd证书的key（如果你觉得以后可能会扩容，可以在ip那多写几个预留出来）
# 若没有IPv6 可删除可保留 

cfssl gencert -initca etcd-ca-csr.json | cfssljson -bare /etc/etcd/ssl/etcd-ca
# 具体的解释如下：
# 
# cfssl是一个用于生成TLS/SSL证书的工具，它支持PKI、JSON格式配置文件以及与许多其他集成工具的配合使用。
# 
# gencert参数表示生成证书的操作。-initca参数表示初始化一个CA（证书颁发机构）。CA是用于签发其他证书的根证书。etcd-ca-csr.json是一个JSON格式的配置文件，其中包含了CA的详细信息，如私钥、公钥、有效期等。这个文件提供了生成CA证书所需的信息。
# 
# | 符号表示将上一个命令的输出作为下一个命令的输入。
# 
# cfssljson是cfssl工具的一个子命令，用于格式化cfssl生成的JSON数据。 -bare参数表示直接输出裸证书，即只生成证书文件，不包含其他格式的文件。/etc/etcd/ssl/etcd-ca是指定生成的证书文件的路径和名称。
# 
# 所以，这条命令的含义是使用cfssl工具根据配置文件ca-csr.json生成一个CA证书，并将证书文件保存在/etc/etcd/ssl/etcd-ca路径下。

cat > etcd-csr.json << EOF 
{
  "CN": "etcd",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "etcd",
      "OU": "Etcd Security"
    }
  ]
}
EOF
# 这段代码是一个JSON格式的配置文件，用于生成一个证书签名请求（Certificate Signing Request，CSR）。
# 
# 首先，"CN"字段指定了该证书的通用名称（Common Name），这里设为"etcd"。
# 
# 接下来，"key"字段指定了密钥的算法（"algo"字段）和长度（"size"字段），此处使用的是RSA算法，密钥长度为2048位。
# 
# 最后，"names"字段是一个数组，其中包含了一个名字对象，用于指定证书中的一些其他信息。这个名字对象包含了以下字段：
# - "C"字段指定了国家代码（Country），这里设置为"CN"。
# - "ST"字段指定了省份（State）或地区，这里设置为"Beijing"。
# - "L"字段指定了城市（Locality），这里设置为"Beijing"。
# - "O"字段指定了组织（Organization），这里设置为"etcd"。
# - "OU"字段指定了组织单元（Organizational Unit），这里设置为"Etcd Security"。
# 
# 这些字段将作为证书的一部分，用于标识和验证证书的使用范围和颁发者等信息。

cfssl gencert \
   -ca=/etc/etcd/ssl/etcd-ca.pem \
   -ca-key=/etc/etcd/ssl/etcd-ca-key.pem \
   -config=ca-config.json \
   -hostname=127.0.0.1,k8s-master01,k8s-master02,k8s-master03,192.168.1.101,192.168.1.102,192.168.1.103 \
   -profile=kubernetes \
   etcd-csr.json | cfssljson -bare /etc/etcd/ssl/etcd
# 这是一条使用cfssl生成etcd证书的命令，下面是各个参数的解释：
# 
# -ca=/etc/etcd/ssl/etcd-ca.pem：指定用于签名etcd证书的CA文件的路径。
# -ca-key=/etc/etcd/ssl/etcd-ca-key.pem：指定用于签名etcd证书的CA私钥文件的路径。
# -config=ca-config.json：指定CA配置文件的路径，该文件定义了证书的有效期、加密算法等设置。
# -hostname=xxxx：指定要为etcd生成证书的主机名和IP地址列表。
# -profile=kubernetes：指定使用的证书配置文件，该文件定义了证书的用途和扩展属性。
# etcd-csr.json：指定etcd证书请求的JSON文件的路径，该文件包含了证书请求的详细信息。
# | cfssljson -bare /etc/etcd/ssl/etcd：通过管道将cfssl命令的输出传递给cfssljson命令，并使用-bare参数指定输出文件的前缀路径，这里将生成etcd证书的.pem和-key.pem文件。
# 
# 这条命令的作用是使用指定的CA证书和私钥，根据证书请求的JSON文件和配置文件生成etcd的证书文件。

[root@k8s-master01 software]# mkdir /etc/etcd/ssl -p
[root@k8s-master01 software]# cd /etc/etcd/ssl
[root@k8s-master01 ssl]# ls
[root@k8s-master01 ssl]# cat > ca-config.json << EOF 
> {
>   "signing": {
>     "default": {
>       "expiry": "876000h"
>     },
>     "profiles": {
>       "kubernetes": {
>         "usages": [
>             "signing",
>             "key encipherment",
>             "server auth",
>             "client auth"
>         ],
>         "expiry": "876000h"
>       }
>     }
>   }
> }
> EOF
[root@k8s-master01 ssl]# cat > etcd-ca-csr.json  << EOF 
> {
>   "CN": "etcd",
>   "key": {
>     "algo": "rsa",
>     "size": 2048
>   },
>   "names": [
>     {
>       "C": "CN",
>       "ST": "Beijing",
>       "L": "Beijing",
>       "O": "etcd",
>       "OU": "Etcd Security"
>     }
>   ],
>   "ca": {
>     "expiry": "876000h"
>   }
> }
> EOF
[root@k8s-master01 ssl]# cfssl gencert -initca etcd-ca-csr.json | cfssljson -bare /etc/etcd/ssl/etcd-ca
2026/02/01 16:09:20 [INFO] generating a new CA key and certificate from CSR
2026/02/01 16:09:20 [INFO] generate received request
2026/02/01 16:09:20 [INFO] received CSR
2026/02/01 16:09:20 [INFO] generating key: rsa-2048
2026/02/01 16:09:20 [INFO] encoded CSR
2026/02/01 16:09:20 [INFO] signed certificate with serial number 723897047995543030321259222284544478366802031442
[root@k8s-master01 ssl]# cat > etcd-csr.json << EOF 
> {
>   "CN": "etcd",
>   "key": {
>     "algo": "rsa",
>     "size": 2048
>   },
>   "names": [
>     {
>       "C": "CN",
>       "ST": "Beijing",
>       "L": "Beijing",
>       "O": "etcd",
>       "OU": "Etcd Security"
>     }
>   ]
> }
> EOF
[root@k8s-master01 ssl]# cfssl gencert \
>    -ca=/etc/etcd/ssl/etcd-ca.pem \
>    -ca-key=/etc/etcd/ssl/etcd-ca-key.pem \
>    -config=ca-config.json \
>    -hostname=127.0.0.1,k8s-master01,k8s-master02,k8s-master03,192.168.1.101,192.168.1.102,192.168.1.103 \
>    -profile=kubernetes \
>    etcd-csr.json | cfssljson -bare /etc/etcd/ssl/etcd
2026/02/01 16:12:39 [INFO] generate received request
2026/02/01 16:12:39 [INFO] received CSR
2026/02/01 16:12:39 [INFO] generating key: rsa-2048
2026/02/01 16:12:39 [INFO] encoded CSR
2026/02/01 16:12:39 [INFO] signed certificate with serial number 665584271027368349560608554627934371582901730178

复制证书到其他节点
Master='k8s-master02 k8s-master03'
for NODE in $Master; do ssh $NODE "mkdir -p /etc/etcd/ssl"; for FILE in etcd-ca-key.pem  etcd-ca.pem  etcd-key.pem  etcd.pem; do scp /etc/etcd/ssl/${FILE} $NODE:/etc/etcd/ssl/${FILE}; done; done

[root@k8s-master01 ssl]# Master='k8s-master02 k8s-master03'
[root@k8s-master01 ssl]# for NODE in $Master; do ssh $NODE "mkdir -p /etc/etcd/ssl"; for FILE in etcd-ca-key.pem  etcd-ca.pem  etcd-key.pem  etcd.pem; do scp /etc/etcd/ssl/${FILE} $NODE:/etc/etcd/ssl/${FILE}; done; done
etcd-ca-key.pem                                                                                                                                                                                                                                                                                                                         100% 1679   514.9KB/s   00:00    
etcd-ca.pem                                                                                                                                                                                                                                                                                                                             100% 1318     3.2MB/s   00:00    
etcd-key.pem                                                                                                                                                                                                                                                                                                                            100% 1675     3.7MB/s   00:00    
etcd.pem                                                                                                                                                                                                                                                                                                                                100% 1464   479.0KB/s   00:00    
etcd-ca-key.pem                                                                                                                                                                                                                                                                                                                         100% 1679     2.3MB/s   00:00    
etcd-ca.pem                                                                                                                                                                                                                                                                                                                             100% 1318     3.4MB/s   00:00    
etcd-key.pem                                                                                                                                                                                                                                                                                                                            100% 1675     4.3MB/s   00:00    
etcd.pem                                                                                                                                                                                                                                                                                                                                100% 1464   484.3KB/s   00:00    



所有k8s节点创建证书存放目录
mkdir -p /etc/kubernetes/pki

# 写入生成证书所需的配置文件
cat > ca-csr.json   << EOF 
{
  "CN": "kubernetes",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "Kubernetes",
      "OU": "Kubernetes-manual"
    }
  ],
  "ca": {
    "expiry": "876000h"
  }
}
EOF
# 这是一个用于生成 Kubernetes 相关证书的配置文件。该配置文件中包含以下信息：
# 
# - CN：CommonName，即用于标识证书的通用名称。在此配置中，CN 设置为 "kubernetes"，表示该证书是用于 Kubernetes。
# - key：用于生成证书的算法和大小。在此配置中，使用的算法是 RSA，大小是 2048 位。
# - names：用于证书中的名称字段的详细信息。在此配置中，有以下字段信息：
#   - C：Country，即国家。在此配置中，设置为 "CN"。
#   - ST：State，即省/州。在此配置中，设置为 "Beijing"。
#   - L：Locality，即城市。在此配置中，设置为 "Beijing"。
#   - O：Organization，即组织。在此配置中，设置为 "Kubernetes"。
#   - OU：Organization Unit，即组织单位。在此配置中，设置为 "Kubernetes-manual"。
# - ca：用于证书签名的证书颁发机构（CA）的配置信息。在此配置中，设置了证书的有效期为 876000 小时。
# 
# 这个配置文件可以用于生成 Kubernetes 相关的证书，以确保集群中的通信安全性。

cfssl gencert -initca ca-csr.json | cfssljson -bare /etc/kubernetes/pki/ca

# 具体的解释如下：
# 
# cfssl是一个用于生成TLS/SSL证书的工具，它支持PKI、JSON格式配置文件以及与许多其他集成工具的配合使用。
# 
# gencert参数表示生成证书的操作。-initca参数表示初始化一个CA（证书颁发机构）。CA是用于签发其他证书的根证书。ca-csr.json是一个JSON格式的配置文件，其中包含了CA的详细信息，如私钥、公钥、有效期等。这个文件提供了生成CA证书所需的信息。
# 
# | 符号表示将上一个命令的输出作为下一个命令的输入。
# 
# cfssljson是cfssl工具的一个子命令，用于格式化cfssl生成的JSON数据。 -bare参数表示直接输出裸证书，即只生成证书文件，不包含其他格式的文件。/etc/kubernetes/pki/ca是指定生成的证书文件的路径和名称。
# 
# 所以，这条命令的含义是使用cfssl工具根据配置文件ca-csr.json生成一个CA证书，并将证书文件保存在/etc/kubernetes/pki/ca路径下。

[root@k8s-master01 pki]# cat > ca-csr.json   << EOF 
> {
>   "CN": "kubernetes",
>   "key": {
>     "algo": "rsa",
>     "size": 2048
>   },
>   "names": [
>     {
>       "C": "CN",
>       "ST": "Beijing",
>       "L": "Beijing",
>       "O": "Kubernetes",
>       "OU": "Kubernetes-manual"
>     }
>   ],
>   "ca": {
>     "expiry": "876000h"
>   }
> }
> EOF
[root@k8s-master01 pki]# cfssl gencert -initca ca-csr.json | cfssljson -bare /etc/kubernetes/pki/ca
2026/02/01 16:17:35 [INFO] generating a new CA key and certificate from CSR
2026/02/01 16:17:35 [INFO] generate received request
2026/02/01 16:17:35 [INFO] received CSR
2026/02/01 16:17:35 [INFO] generating key: rsa-2048
2026/02/01 16:17:35 [INFO] encoded CSR
2026/02/01 16:17:35 [INFO] signed certificate with serial number 425231876733841255017328275710540363256108189133


cat > apiserver-csr.json << EOF 
{
  "CN": "kube-apiserver",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "Kubernetes",
      "OU": "Kubernetes-manual"
    }
  ]
}
EOF


# 这是一个用于生成 Kubernetes 相关证书的配置文件。该配置文件中包含以下信息：
# 
# - `CN` 字段指定了证书的通用名称 (Common Name)，这里设置为 "kube-apiserver"，表示该证书用于 Kubernetes API Server。
# - `key` 字段指定了生成证书时所选用的加密算法和密钥长度。这里选用了 RSA 算法，密钥长度为 2048 位。
# - `names` 字段包含了一组有关证书持有者信息的项。这里使用了以下信息：
#   - `C` 表示国家代码 (Country)，这里设置为 "CN" 表示中国。
#   - `ST` 表示州或省份 (State)，这里设置为 "Beijing" 表示北京市。
#   - `L` 表示城市或地区 (Location)，这里设置为 "Beijing" 表示北京市。
#   - `O` 表示组织名称 (Organization)，这里设置为 "Kubernetes" 表示 Kubernetes。
#   - `OU` 表示组织单位 (Organizational Unit)，这里设置为 "Kubernetes-manual" 表示手动管理的 Kubernetes 集群。
# 
# 这个配置文件可以用于生成 Kubernetes 相关的证书，以确保集群中的通信安全性。


# 生成一个根证书 ，多写了一些IP作为预留IP，为将来添加node做准备
# 10.96.0.1是service网段的第一个地址，需要计算，192.168.1.36为高可用vip地址
补充：
cat > ca-config.json << EOF 
{
  "signing": {
    "default": {
      "expiry": "876000h"
    },
    "profiles": {
      "kubernetes": {
        "usages": [
            "signing",
            "key encipherment",
            "server auth",
            "client auth"
        ],
        "expiry": "876000h"
      }
    }
  }
}
EOF

cfssl gencert   \
-ca=/etc/kubernetes/pki/ca.pem   \
-ca-key=/etc/kubernetes/pki/ca-key.pem   \
-config=ca-config.json   \
-hostname=10.96.0.1,192.168.1.106,127.0.0.1,kubernetes,kubernetes.default,kubernetes.default.svc,kubernetes.default.svc.cluster,kubernetes.default.svc.cluster.local,x.oiox.cn,z.oiox.cn,192.168.1.101,192.168.1.102,192.168.1.103,192.168.1.104,192.168.1.105,192.168.1.106 \
-profile=kubernetes   apiserver-csr.json | cfssljson -bare /etc/kubernetes/pki/apiserver

# 这个命令是使用cfssl工具生成Kubernetes API Server的证书。
# 
# 命令的参数解释如下：
# - `-ca=/etc/kubernetes/pki/ca.pem`：指定证书的颁发机构（CA）文件路径。
# - `-ca-key=/etc/kubernetes/pki/ca-key.pem`：指定证书的颁发机构（CA）私钥文件路径。
# - `-config=ca-config.json`：指定证书生成的配置文件路径，配置文件中包含了证书的有效期、加密算法等信息。
# - `-hostname=10.96.0.1,192.168.1.36,127.0.0.1,fc00:43f4:1eea:1::10`：指定证书的主机名或IP地址列表。
# - `-profile=kubernetes`：指定证书生成的配置文件中的配置文件名。
# - `apiserver-csr.json`：API Server的证书签名请求配置文件路径。
# - `| cfssljson -bare /etc/kubernetes/pki/apiserver`：通过管道将生成的证书输出到cfssljson工具，将其转换为PEM编码格式，并保存到 `/etc/kubernetes/pki/apiserver.pem` 和 `/etc/kubernetes/pki/apiserver-key.pem` 文件中。
# 
# 最终，这个命令将会生成API Server的证书和私钥，并保存到指定的文件中。

[root@k8s-master01 pki]# cat > ca-config.json << EOF 
> {
>   "signing": {
>     "default": {
>       "expiry": "876000h"
>     },
>     "profiles": {
>       "kubernetes": {
>         "usages": [
>             "signing",
>             "key encipherment",
>             "server auth",
>             "client auth"
>         ],
>         "expiry": "876000h"
>       }
>     }
>   }
> }
> EOF
[root@k8s-master01 pki]# cfssl gencert   \
> -ca=/etc/kubernetes/pki/ca.pem   \
> -ca-key=/etc/kubernetes/pki/ca-key.pem   \
> -config=ca-config.json   \
> -hostname=10.96.0.1,192.168.1.106,127.0.0.1,kubernetes,kubernetes.default,kubernetes.default.svc,kubernetes.default.svc.cluster,kubernetes.default.svc.cluster.local,x.oiox.cn,z.oiox.cn,192.168.1.101,192.168.1.102,192.168.1.103,192.168.1.104,192.168.1.105,192.168.1.106 \
> -profile=kubernetes   apiserver-csr.json | cfssljson -bare /etc/kubernetes/pki/apiserver
2026/02/01 16:34:05 [INFO] generate received request
2026/02/01 16:34:05 [INFO] received CSR
2026/02/01 16:34:05 [INFO] generating key: rsa-2048
2026/02/01 16:34:05 [INFO] encoded CSR
2026/02/01 16:34:05 [INFO] signed certificate with serial number 263860407441477765454688823236856182989136326292

生成apiserver聚合证书
cat > front-proxy-ca-csr.json  << EOF 
{
  "CN": "kubernetes",
  "key": {
     "algo": "rsa",
     "size": 2048
  },
  "ca": {
    "expiry": "876000h"
  }
}
EOF

# 这个JSON文件表示了生成一个名为"kubernetes"的证书的配置信息。这个证书是用来进行Kubernetes集群的身份验证和安全通信。
# 
# 配置信息包括以下几个部分：
# 
# 1. "CN": "kubernetes"：这表示了证书的通用名称（Common Name），也就是证书所代表的实体的名称。在这里，证书的通用名称被设置为"kubernetes"，表示这个证书是用来代表Kubernetes集群。
# 
# 2. "key"：这是用来生成证书的密钥相关的配置。在这里，配置使用了RSA算法，并且设置了密钥的大小为2048位。
# 
# 3. "ca"：这个字段指定了证书的颁发机构（Certificate Authority）相关的配置。在这里，配置指定了证书的有效期为876000小时，即100年。这意味着该证书在100年内将被视为有效，过期后需要重新生成。
# 
# 总之，这个JSON文件中的配置信息描述了如何生成一个用于Kubernetes集群的证书，包括证书的通用名称、密钥算法和大小以及证书的有效期。

cfssl gencert   -initca front-proxy-ca-csr.json | cfssljson -bare /etc/kubernetes/pki/front-proxy-ca 
# 具体的解释如下：
# 
# cfssl是一个用于生成TLS/SSL证书的工具，它支持PKI、JSON格式配置文件以及与许多其他集成工具的配合使用。
# 
# gencert参数表示生成证书的操作。-initca参数表示初始化一个CA（证书颁发机构）。CA是用于签发其他证书的根证书。front-proxy-ca-csr.json是一个JSON格式的配置文件，其中包含了CA的详细信息，如私钥、公钥、有效期等。这个文件提供了生成CA证书所需的信息。
# 
# | 符号表示将上一个命令的输出作为下一个命令的输入。
# 
# cfssljson是cfssl工具的一个子命令，用于格式化cfssl生成的JSON数据。 -bare参数表示直接输出裸证书，即只生成证书文件，不包含其他格式的文件。/etc/kubernetes/pki/front-proxy-ca是指定生成的证书文件的路径和名称。
# 
# 所以，这条命令的含义是使用cfssl工具根据配置文件ca-csr.json生成一个CA证书，并将证书文件保存在/etc/kubernetes/pki/front-proxy-ca路径下。
[root@k8s-master01 pki]# cat > front-proxy-ca-csr.json  << EOF 
> {
>   "CN": "kubernetes",
>   "key": {
>      "algo": "rsa",
>      "size": 2048
>   },
>   "ca": {
>     "expiry": "876000h"
>   }
> }
> EOF
[root@k8s-master01 pki]# cfssl gencert   -initca front-proxy-ca-csr.json | cfssljson -bare /etc/kubernetes/pki/front-proxy-ca 
2026/02/01 16:35:58 [INFO] generating a new CA key and certificate from CSR
2026/02/01 16:35:58 [INFO] generate received request
2026/02/01 16:35:58 [INFO] received CSR
2026/02/01 16:35:58 [INFO] generating key: rsa-2048
2026/02/01 16:35:58 [INFO] encoded CSR
2026/02/01 16:35:58 [INFO] signed certificate with serial number 88922894268734575264489921220221872273298455827

cat > front-proxy-client-csr.json  << EOF 
{
  "CN": "front-proxy-client",
  "key": {
     "algo": "rsa",
     "size": 2048
  }
}
EOF

# 这是一个JSON格式的配置文件，用于描述一个名为"front-proxy-client"的配置。配置包括两个字段：CN和key。
# 
# - CN（Common Name）字段表示证书的通用名称，这里为"front-proxy-client"。
# - key字段描述了密钥的算法和大小。"algo"表示使用RSA算法，"size"表示密钥大小为2048位。
# 
# 该配置文件用于生成一个SSL证书，用于在前端代理客户端进行认证和数据传输的加密。这个证书中的通用名称是"front-proxy-client"，使用RSA算法生成，密钥大小为2048位。

cfssl gencert  \
-ca=/etc/kubernetes/pki/front-proxy-ca.pem   \
-ca-key=/etc/kubernetes/pki/front-proxy-ca-key.pem   \
-config=ca-config.json   \
-profile=kubernetes   front-proxy-client-csr.json | cfssljson -bare /etc/kubernetes/pki/front-proxy-client

# 这个命令使用cfssl工具生成一个用于Kubernetes的front-proxy-client证书。
# 
# 主要参数解释如下：
# - `-ca=/etc/kubernetes/pki/front-proxy-ca.pem`: 指定用于签署证书的根证书文件路径。
# - `-ca-key=/etc/kubernetes/pki/front-proxy-ca-key.pem`: 指定用于签署证书的根证书的私钥文件路径。
# - `-config=ca-config.json`: 指定用于配置证书签署的配置文件路径。该配置文件描述了证书生成的一些规则，如加密算法和有效期等。
# - `-profile=kubernetes`: 指定生成证书时使用的配置文件中定义的profile，其中包含了一些默认的参数。
# - `front-proxy-client-csr.json`: 指定用于生成证书的CSR文件路径，该文件包含了证书请求的相关信息。
# - `| cfssljson -bare /etc/kubernetes/pki/front-proxy-client`: 通过管道将生成的证书输出到cfssljson工具进行解析，并通过`-bare`参数将证书和私钥分别保存到指定路径。
# 
# 这个命令的作用是根据提供的CSR文件和配置信息，使用指定的根证书和私钥生成一个前端代理客户端的证书，并将证书和私钥分别保存到`/etc/kubernetes/pki/front-proxy-client.pem`和`/etc/kubernetes/pki/front-proxy-client-key.pem`文件中。
[root@k8s-master01 pki]# cat > front-proxy-client-csr.json  << EOF 
> {
>   "CN": "front-proxy-client",
>   "key": {
>      "algo": "rsa",
>      "size": 2048
>   }
> }
> EOF
[root@k8s-master01 pki]# cfssl gencert  \
> -ca=/etc/kubernetes/pki/front-proxy-ca.pem   \
> -ca-key=/etc/kubernetes/pki/front-proxy-ca-key.pem   \
> -config=ca-config.json   \
> -profile=kubernetes   front-proxy-client-csr.json | cfssljson -bare /etc/kubernetes/pki/front-proxy-client
2026/02/01 16:37:03 [INFO] generate received request
2026/02/01 16:37:03 [INFO] received CSR
2026/02/01 16:37:03 [INFO] generating key: rsa-2048
2026/02/01 16:37:03 [INFO] encoded CSR
2026/02/01 16:37:03 [INFO] signed certificate with serial number 132246626373861303970168599593851062475791250199
2026/02/01 16:37:03 [WARNING] This certificate lacks a "hosts" field. This makes it unsuitable for
websites. For more information see the Baseline Requirements for the Issuance and Management
of Publicly-Trusted Certificates, v.1.1.6, from the CA/Browser Forum (https://cabforum.org);
specifically, section 10.2.3 ("Information Requirements").

生成controller-manage的证书
cat > manager-csr.json << EOF 
{
  "CN": "system:kube-controller-manager",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "system:kube-controller-manager",
      "OU": "Kubernetes-manual"
    }
  ]
}
EOF
# 这是一个用于生成密钥对（公钥和私钥）的JSON配置文件。下面是针对该文件中每个字段的详细解释：
# 
# - "CN": 值为"system:kube-controller-manager"，代表通用名称（Common Name），是此密钥对的主题（subject）。
# - "key": 这个字段用来定义密钥算法和大小。
#   - "algo": 值为"rsa"，表示使用RSA算法。
#   - "size": 值为2048，表示生成的密钥大小为2048位。
# - "names": 这个字段用来定义密钥对的各个名称字段。
#   - "C": 值为"CN"，表示国家（Country）名称是"CN"（中国）。
#   - "ST": 值为"Beijing"，表示省/州（State/Province）名称是"Beijing"（北京）。
#   - "L": 值为"Beijing"，表示城市（Locality）名称是"Beijing"（北京）。
#   - "O": 值为"system:kube-controller-manager"，表示组织（Organization）名称是"system:kube-controller-manager"。
#   - "OU": 值为"Kubernetes-manual"，表示组织单位（Organizational Unit）名称是"Kubernetes-manual"。
# 
# 这个JSON配置文件基本上是告诉生成密钥对的工具，生成一个带有特定名称和属性的密钥对。


cfssl gencert \
   -ca=/etc/kubernetes/pki/ca.pem \
   -ca-key=/etc/kubernetes/pki/ca-key.pem \
   -config=ca-config.json \
   -profile=kubernetes \
   manager-csr.json | cfssljson -bare /etc/kubernetes/pki/controller-manager


# 这是一个命令行操作，使用cfssl工具生成证书。
# 
# 1. `cfssl gencert` 是cfssl工具的命令，用于生成证书。
# 2. `-ca` 指定根证书的路径和文件名，这里是`/etc/kubernetes/pki/ca.pem`。
# 3. `-ca-key` 指定根证书的私钥的路径和文件名，这里是`/etc/kubernetes/pki/ca-key.pem`。
# 4. `-config` 指定配置文件的路径和文件名，这里是`ca-config.json`。
# 5. `-profile` 指定证书使用的配置文件中的配置模板，这里是`kubernetes`。
# 6. `manager-csr.json` 是证书签发请求的配置文件，用于生成证书签发请求。
# 7. `|` 管道操作符，将前一条命令的输出作为后一条命令的输入。
# 8. `cfssljson -bare` 是 cfssl 工具的命令，作用是将证书签发请求的输出转换为PKCS＃1、PKCS＃8和x509 PEM文件。
# 9. `/etc/kubernetes/pki/controller-manager` 是转换后的 PEM 文件的存储位置和文件名。
# 
# 这个命令的作用是根据根证书和私钥、配置文件以及证书签发请求的配置文件，生成经过签发的控制器管理器证书和私钥，并将转换后的 PEM 文件保存到指定的位置。

[root@k8s-master01 pki]# cat > manager-csr.json << EOF 
> {
>   "CN": "system:kube-controller-manager",
>   "key": {
>     "algo": "rsa",
>     "size": 2048
>   },
>   "names": [
>     {
>       "C": "CN",
>       "ST": "Beijing",
>       "L": "Beijing",
>       "O": "system:kube-controller-manager",
>       "OU": "Kubernetes-manual"
>     }
>   ]
> }
> EOF
[root@k8s-master01 pki]# cfssl gencert \
>    -ca=/etc/kubernetes/pki/ca.pem \
>    -ca-key=/etc/kubernetes/pki/ca-key.pem \
>    -config=ca-config.json \
>    -profile=kubernetes \
>    manager-csr.json | cfssljson -bare /etc/kubernetes/pki/controller-manager
2026/02/01 16:40:08 [INFO] generate received request
2026/02/01 16:40:08 [INFO] received CSR
2026/02/01 16:40:08 [INFO] generating key: rsa-2048
2026/02/01 16:40:08 [INFO] encoded CSR
2026/02/01 16:40:08 [INFO] signed certificate with serial number 196973419513463251764726983495541610350422132771
2026/02/01 16:40:08 [WARNING] This certificate lacks a "hosts" field. This makes it unsuitable for
websites. For more information see the Baseline Requirements for the Issuance and Management
of Publicly-Trusted Certificates, v.1.1.6, from the CA/Browser Forum (https://cabforum.org);
specifically, section 10.2.3 ("Information Requirements").


# 设置一个集群项
# 在《5.高可用配置》选择使用那种高可用方案
# 若使用 haproxy、keepalived 那么为 `--server=https://192.168.1.36:6443`
# 若使用 nginx方案，那么为 `--server=https://127.0.0.1:8443`
kubectl config set-cluster kubernetes \
  --certificate-authority=/etc/kubernetes/pki/ca.pem \
  --embed-certs=true \
  --server=https://192.168.1.106:6443 \
  --kubeconfig=/etc/kubernetes/controller-manager.kubeconfig

# kubectl config set-cluster命令用于配置集群信息。
# --certificate-authority选项指定了集群的证书颁发机构（CA）的路径，这个CA会验证kube-apiserver提供的证书是否合法。
# --embed-certs选项用于将证书嵌入到生成的kubeconfig文件中，这样就不需要在kubeconfig文件中单独指定证书文件路径。
# --server选项指定了kube-apiserver的地址，这里使用的是127.0.0.1:8443，表示使用本地主机上的kube-apiserver，默认端口为6443。
# --kubeconfig选项指定了生成的kubeconfig文件的路径和名称，这里指定为/etc/kubernetes/controller-manager.kubeconfig。
# 综上所述，kubectl config set-cluster命令的作用是在kubeconfig文件中设置集群信息，包括证书颁发机构、证书、kube-apiserver地址等。
[root@k8s-master01 pki]# kubectl config set-cluster kubernetes \
>   --certificate-authority=/etc/kubernetes/pki/ca.pem \
>   --embed-certs=true \
>   --server=https://192.168.1.106:6443 \
>   --kubeconfig=/etc/kubernetes/controller-manager.kubeconfig
Cluster "kubernetes" set.
[root@k8s-master01 pki]# 


# 设置一个环境项，一个上下文
kubectl config set-context system:kube-controller-manager@kubernetes \
    --cluster=kubernetes \
    --user=system:kube-controller-manager \
    --kubeconfig=/etc/kubernetes/controller-manager.kubeconfig

# 这个命令用于配置 Kubernetes 控制器管理器的上下文信息。下面是各个参数的详细解释：
# 1. `kubectl config set-context system:kube-controller-manager@kubernetes`: 设置上下文的名称为 `system:kube-controller-manager@kubernetes`，这是一个标识符，用于唯一标识该上下文。
# 2. `--cluster=kubernetes`: 指定集群的名称为 `kubernetes`，这是一个现有集群的标识符，表示要管理的 Kubernetes 集群。
# 3. `--user=system:kube-controller-manager`: 指定使用的用户身份为 `system:kube-controller-manager`。这是一个特殊的用户身份，具有控制 Kubernetes 控制器管理器的权限。
# 4. `--kubeconfig=/etc/kubernetes/controller-manager.kubeconfig`: 指定 kubeconfig 文件的路径为 `/etc/kubernetes/controller-manager.kubeconfig`。kubeconfig 文件是一个用于管理 Kubernetes 配置的文件，包含了集群、用户和上下文的相关信息。
# 通过运行这个命令，可以将这些配置信息保存到 `/etc/kubernetes/controller-manager.kubeconfig` 文件中，以便在后续的操作中使用。
[root@k8s-master01 pki]# kubectl config set-context system:kube-controller-manager@kubernetes \
>     --cluster=kubernetes \
>     --user=system:kube-controller-manager \
>     --kubeconfig=/etc/kubernetes/controller-manager.kubeconfig
Context "system:kube-controller-manager@kubernetes" created.


  # 设置一个用户项
kubectl config set-credentials system:kube-controller-manager \
   --client-certificate=/etc/kubernetes/pki/controller-manager.pem \
   --client-key=/etc/kubernetes/pki/controller-manager-key.pem \
   --embed-certs=true \
   --kubeconfig=/etc/kubernetes/controller-manager.kubeconfig
# 上述命令是用于设置 Kubernetes 的 controller-manager 组件的客户端凭据。下面是每个参数的详细解释：
# 
# - `kubectl config`: 是使用 kubectl 命令行工具的配置子命令。
# - `set-credentials`: 是定义一个新的用户凭据配置的子命令。
# - `system:kube-controller-manager`: 是设置用户凭据的名称，`system:` 是 Kubernetes API Server 内置的身份验证器使用的用户标识符前缀，它表示是一个系统用户，在本例中是 kube-controller-manager 组件使用的身份。
# - `--client-certificate=/etc/kubernetes/pki/controller-manager.pem`: 指定 controller-manager.pem 客户端证书的路径。
# - `--client-key=/etc/kubernetes/pki/controller-manager-key.pem`: 指定 controller-manager-key.pem 客户端私钥的路径。
# - `--embed-certs=true`: 表示将证书和私钥直接嵌入到生成的 kubeconfig 文件中，而不是通过引用外部文件。
# - `--kubeconfig=/etc/kubernetes/controller-manager.kubeconfig`: 指定生成的 kubeconfig 文件的路径和文件名，即 controller-manager.kubeconfig。
# 
# 通过运行上述命令，将根据提供的证书和私钥信息，为 kube-controller-manager 创建一个 kubeconfig 文件，以便后续使用该文件进行身份验证和访问 Kubernetes API。
[root@k8s-master01 pki]# kubectl config set-credentials system:kube-controller-manager \
>    --client-certificate=/etc/kubernetes/pki/controller-manager.pem \
>    --client-key=/etc/kubernetes/pki/controller-manager-key.pem \
>    --embed-certs=true \
>    --kubeconfig=/etc/kubernetes/controller-manager.kubeconfig
User "system:kube-controller-manager" set.


# 设置默认环境
kubectl config use-context system:kube-controller-manager@kubernetes \
     --kubeconfig=/etc/kubernetes/controller-manager.kubeconfig

# 这个命令是用来指定kubectl使用指定的上下文环境来执行操作。上下文环境是kubectl用来确定要连接到哪个Kubernetes集群以及使用哪个身份验证信息的配置。
# 
# 在这个命令中，`kubectl config use-context`是用来设置当前上下文环境的命令。 `system:kube-controller-manager@kubernetes`是指定的上下文名称，它告诉kubectl要使用的Kubernetes集群和身份验证信息。 
# `--kubeconfig=/etc/kubernetes/controller-manager.kubeconfig`是用来指定使用的kubeconfig文件的路径。kubeconfig文件是存储集群连接和身份验证信息的配置文件。
# 通过执行这个命令，kubectl将使用指定的上下文来执行后续的操作，包括部署和管理Kubernetes资源。
[root@k8s-master01 pki]# kubectl config use-context system:kube-controller-manager@kubernetes \
>      --kubeconfig=/etc/kubernetes/controller-manager.kubeconfig
Switched to context "system:kube-controller-manager@kubernetes".

生成kube-scheduler的证书
cat > scheduler-csr.json << EOF 
{
  "CN": "system:kube-scheduler",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "system:kube-scheduler",
      "OU": "Kubernetes-manual"
    }
  ]
}
EOF
# 这个命令是用来创建一个叫做scheduler-csr.json的文件，并将其中的内容赋值给该文件。
# 
# 文件内容是一个JSON格式的文本，包含了一个描述证书请求的结构。
# 
# 具体内容如下：
# 
# - "CN": "system:kube-scheduler"：Common Name字段，表示该证书的名称为system:kube-scheduler。
# - "key": {"algo": "rsa", "size": 2048}：key字段指定生成证书时使用的加密算法是RSA，并且密钥的长度为2048位。
# - "names": [...]：names字段定义了证书中的另外一些标识信息。
# - "C": "CN"：Country字段，表示国家/地区为中国。
# - "ST": "Beijing"：State字段，表示省/市为北京。
# - "L": "Beijing"：Locality字段，表示所在城市为北京。
# - "O": "system:kube-scheduler"：Organization字段，表示组织为system:kube-scheduler。
# - "OU": "Kubernetes-manual"：Organizational Unit字段，表示组织单元为Kubernetes-manual。
# 
# 而EOF是一个占位符，用于标记开始和结束的位置。在开始的EOF之后到结束的EOF之间的内容将会被写入到scheduler-csr.json文件中。
# 
# 总体来说，这个命令用于生成一个描述kube-scheduler证书请求的JSON文件。

cfssl gencert \
   -ca=/etc/kubernetes/pki/ca.pem \
   -ca-key=/etc/kubernetes/pki/ca-key.pem \
   -config=ca-config.json \
   -profile=kubernetes \
   scheduler-csr.json | cfssljson -bare /etc/kubernetes/pki/scheduler

# 上述命令是使用cfssl工具生成Kubernetes Scheduler的证书。
# 
# 具体解释如下：
# 
# 1. `cfssl gencert`：使用cfssl工具生成证书。
# 2. `-ca=/etc/kubernetes/pki/ca.pem`：指定根证书文件的路径。在这里，是指定根证书的路径为`/etc/kubernetes/pki/ca.pem`。
# 3. `-ca-key=/etc/kubernetes/pki/ca-key.pem`：指定根证书私钥文件的路径。在这里，是指定根证书私钥的路径为`/etc/kubernetes/pki/ca-key.pem`。
# 4. `-config=ca-config.json`：指定证书配置文件的路径。在这里，是指定证书配置文件的路径为`ca-config.json`。
# 5. `-profile=kubernetes`：指定证书的配置文件中的一个配置文件模板。在这里，是指定配置文件中的`kubernetes`配置模板。
# 6. `scheduler-csr.json`：指定Scheduler的证书签名请求文件（CSR）的路径。在这里，是指定请求文件的路径为`scheduler-csr.json`。
# 7. `|`（管道符号）：将前一个命令的输出作为下一个命令的输入。
# 8. `cfssljson`：将cfssl工具生成的证书签名请求(CSR)进行解析。
# 9. `-bare /etc/kubernetes/pki/scheduler`：指定输出路径和前缀。在这里，是将解析的证书签名请求生成以下文件：`/etc/kubernetes/pki/scheduler.pem`（包含了证书）、`/etc/kubernetes/pki/scheduler-key.pem`（包含了私钥）。
# 
# 总结来说，这个命令的目的是根据根证书、根证书私钥、证书配置文件、CSR文件等生成Kubernetes Scheduler的证书和私钥文件。
[root@k8s-master01 pki]# cat > scheduler-csr.json << EOF 
> {
>   "CN": "system:kube-scheduler",
>   "key": {
>     "algo": "rsa",
>     "size": 2048
>   },
>   "names": [
>     {
>       "C": "CN",
>       "ST": "Beijing",
>       "L": "Beijing",
>       "O": "system:kube-scheduler",
>       "OU": "Kubernetes-manual"
>     }
>   ]
> }
> EOF
[root@k8s-master01 pki]# cfssl gencert \
>    -ca=/etc/kubernetes/pki/ca.pem \
>    -ca-key=/etc/kubernetes/pki/ca-key.pem \
>    -config=ca-config.json \
>    -profile=kubernetes \
>    scheduler-csr.json | cfssljson -bare /etc/kubernetes/pki/scheduler
2026/02/01 16:46:31 [INFO] generate received request
2026/02/01 16:46:31 [INFO] received CSR
2026/02/01 16:46:31 [INFO] generating key: rsa-2048
2026/02/01 16:46:32 [INFO] encoded CSR
2026/02/01 16:46:32 [INFO] signed certificate with serial number 26376394747899155366429204187644694579900806351
2026/02/01 16:46:32 [WARNING] This certificate lacks a "hosts" field. This makes it unsuitable for
websites. For more information see the Baseline Requirements for the Issuance and Management
of Publicly-Trusted Certificates, v.1.1.6, from the CA/Browser Forum (https://cabforum.org);
specifically, section 10.2.3 ("Information Requirements").



# 在《5.高可用配置》选择使用那种高可用方案
# 若使用 haproxy、keepalived 那么为 `--server=https://192.168.1.36:6443`
# 若使用 nginx方案，那么为 `--server=https://127.0.0.1:8443`

kubectl config set-cluster kubernetes \
  --certificate-authority=/etc/kubernetes/pki/ca.pem \
  --embed-certs=true \
  --server=https://192.168.1.106:6443 \
  --kubeconfig=/etc/kubernetes/scheduler.kubeconfig

# 该命令用于配置一个名为"kubernetes"的集群，并将其应用到/etc/kubernetes/scheduler.kubeconfig文件中。
# 
# 该命令的解释如下：
# - `kubectl config set-cluster kubernetes`: 设置一个集群并命名为"kubernetes"。
# - `--certificate-authority=/etc/kubernetes/pki/ca.pem`: 指定集群使用的证书授权机构的路径。
# - `--embed-certs=true`: 该标志指示将证书嵌入到生成的kubeconfig文件中。
# - `--server=https://127.0.0.1:8443`: 指定集群的 API server 位置。
# - `--kubeconfig=/etc/kubernetes/scheduler.kubeconfig`: 指定要保存 kubeconfig 文件的路径和名称。
[root@k8s-master01 pki]# cat > scheduler-csr.json << EOF 
> {
>   "CN": "system:kube-scheduler",
>   "key": {
>     "algo": "rsa",
>     "size": 2048
>   },
>   "names": [
>     {
>       "C": "CN",
>       "ST": "Beijing",
>       "L": "Beijing",
>       "O": "system:kube-scheduler",
>       "OU": "Kubernetes-manual"
>     }
>   ]
> }
> EOF
[root@k8s-master01 pki]# cfssl gencert \
>    -ca=/etc/kubernetes/pki/ca.pem \
>    -ca-key=/etc/kubernetes/pki/ca-key.pem \
>    -config=ca-config.json \
>    -profile=kubernetes \
>    scheduler-csr.json | cfssljson -bare /etc/kubernetes/pki/scheduler
2026/02/01 16:46:31 [INFO] generate received request
2026/02/01 16:46:31 [INFO] received CSR
2026/02/01 16:46:31 [INFO] generating key: rsa-2048
2026/02/01 16:46:32 [INFO] encoded CSR
2026/02/01 16:46:32 [INFO] signed certificate with serial number 26376394747899155366429204187644694579900806351
2026/02/01 16:46:32 [WARNING] This certificate lacks a "hosts" field. This makes it unsuitable for
websites. For more information see the Baseline Requirements for the Issuance and Management
of Publicly-Trusted Certificates, v.1.1.6, from the CA/Browser Forum (https://cabforum.org);
specifically, section 10.2.3 ("Information Requirements").

kubectl config set-credentials system:kube-scheduler \
     --client-certificate=/etc/kubernetes/pki/scheduler.pem \
     --client-key=/etc/kubernetes/pki/scheduler-key.pem \
     --embed-certs=true \
     --kubeconfig=/etc/kubernetes/scheduler.kubeconfig
# 这段命令是用于设置 kube-scheduler 组件的身份验证凭据，并生成相应的 kubeconfig 文件。
# 
# 解释每个选项的含义如下：
# - `kubectl config set-credentials system:kube-scheduler`：设置 `system:kube-scheduler` 用户的身份验证凭据。
# - `--client-certificate=/etc/kubernetes/pki/scheduler.pem`：指定一个客户端证书文件，用于基于证书的身份验证。在这种情况下，指定了 kube-scheduler 组件的证书文件路径。
# - `--client-key=/etc/kubernetes/pki/scheduler-key.pem`：指定与客户端证书相对应的客户端私钥文件。
# - `--embed-certs=true`：将客户端证书和私钥嵌入到生成的 kubeconfig 文件中。
# - `--kubeconfig=/etc/kubernetes/scheduler.kubeconfig`：指定生成的 kubeconfig 文件的路径和名称。
# 
# 该命令的目的是为 kube-scheduler 组件生成一个 kubeconfig 文件，以便进行身份验证和访问集群资源。kubeconfig 文件是一个包含了连接到 Kubernetes 集群所需的所有配置信息的文件，包括服务器地址、证书和秘钥等。
[root@k8s-master01 pki]#   --certificate-authority=/etc/kubernetes/pki/ca.pem \
>   --embed-certs=true \
>   --server=https://192.168.1.106:6443 \
>   --kubeconfig=/etc/kubernetes/scheduler.kubeconfig
-bash: --certificate-authority=/etc/kubernetes/pki/ca.pem: No such file or directory
[root@k8s-master01 pki]# kubectl config set-cluster kubernetes \
>   --certificate-authority=/etc/kubernetes/pki/ca.pem \
>   --embed-certs=true \
>   --server=https://192.168.1.106:6443 \
>   --kubeconfig=/etc/kubernetes/scheduler.kubeconfig
Cluster "kubernetes" set.


kubectl config set-context system:kube-scheduler@kubernetes \
     --cluster=kubernetes \
     --user=system:kube-scheduler \
     --kubeconfig=/etc/kubernetes/scheduler.kubeconfig

# 该命令用于设置一个名为"system:kube-scheduler@kubernetes"的上下文，具体配置如下：
# 
# 1. --cluster=kubernetes: 指定集群的名称为"kubernetes"，这个集群是在当前的kubeconfig文件中已经定义好的。
# 2. --user=system:kube-scheduler: 指定用户的名称为"system:kube-scheduler"，这个用户也是在当前的kubeconfig文件中已经定义好的。这个用户用于认证和授权kube-scheduler组件访问Kubernetes集群的权限。
# 3. --kubeconfig=/etc/kubernetes/scheduler.kubeconfig: 指定kubeconfig文件的路径为"/etc/kubernetes/scheduler.kubeconfig"，这个文件将被用来保存上下文的配置信息。
# 
# 这个命令的作用是将上述的配置信息保存到指定的kubeconfig文件中，以便后续使用该文件进行认证和授权访问Kubernetes集群。

kubectl config use-context system:kube-scheduler@kubernetes \
     --kubeconfig=/etc/kubernetes/scheduler.kubeconfig

# 上述命令是使用`kubectl`命令来配置Kubernetes集群中的调度器组件。
# 
# `kubectl config use-context`命令用于切换`kubectl`当前使用的上下文。上下文是Kubernetes集群、用户和命名空间的组合，用于确定`kubectl`的连接目标。下面解释这个命令的不同部分：
# 
# - `system:kube-scheduler@kubernetes`是一个上下文名称。它指定了使用`kube-scheduler`用户和`kubernetes`命名空间的系统级别上下文。系统级别上下文用于操作Kubernetes核心组件。
# 
# - `--kubeconfig=/etc/kubernetes/scheduler.kubeconfig`用于指定Kubernetes配置文件的路径。Kubernetes配置文件包含连接到Kubernetes集群所需的身份验证和连接信息。
# 
# 通过运行以上命令，`kubectl`将使用指定的上下文和配置文件，以便在以后的命令中能正确地与Kubernetes集群中的调度器组件进行交互。

[root@k8s-master01 pki]# kubectl config set-context system:kube-controller-manager@kubernetes \
>     --cluster=kubernetes \
>     --user=system:kube-controller-manager \
>     --kubeconfig=/etc/kubernetes/controller-manager.kubeconfig
Context "system:kube-controller-manager@kubernetes" created.
[root@k8s-master01 pki]# kubectl config set-credentials system:kube-controller-manager \
>    --client-certificate=/etc/kubernetes/pki/controller-manager.pem \
>    --client-key=/etc/kubernetes/pki/controller-manager-key.pem \
>    --embed-certs=true \
>    --kubeconfig=/etc/kubernetes/controller-manager.kubeconfig
User "system:kube-controller-manager" set.
[root@k8s-master01 pki]# kubectl config use-context system:kube-controller-manager@kubernetes \
>      --kubeconfig=/etc/kubernetes/controller-manager.kubeconfig
Switched to context "system:kube-controller-manager@kubernetes".
[root@k8s-master01 pki]# cat > scheduler-csr.json << EOF 
> {
>   "CN": "system:kube-scheduler",
>   "key": {
>     "algo": "rsa",
>     "size": 2048
>   },
>   "names": [
>     {
>       "C": "CN",
>       "ST": "Beijing",
>       "L": "Beijing",
>       "O": "system:kube-scheduler",
>       "OU": "Kubernetes-manual"
>     }
>   ]
> }
> EOF
[root@k8s-master01 pki]# cfssl gencert \
>    -ca=/etc/kubernetes/pki/ca.pem \
>    -ca-key=/etc/kubernetes/pki/ca-key.pem \
>    -config=ca-config.json \
>    -profile=kubernetes \
>    scheduler-csr.json | cfssljson -bare /etc/kubernetes/pki/scheduler
2026/02/01 16:46:31 [INFO] generate received request
2026/02/01 16:46:31 [INFO] received CSR
2026/02/01 16:46:31 [INFO] generating key: rsa-2048
2026/02/01 16:46:32 [INFO] encoded CSR
2026/02/01 16:46:32 [INFO] signed certificate with serial number 26376394747899155366429204187644694579900806351
2026/02/01 16:46:32 [WARNING] This certificate lacks a "hosts" field. This makes it unsuitable for
websites. For more information see the Baseline Requirements for the Issuance and Management
of Publicly-Trusted Certificates, v.1.1.6, from the CA/Browser Forum (https://cabforum.org);
specifically, section 10.2.3 ("Information Requirements").
[root@k8s-master01 pki]#   --certificate-authority=/etc/kubernetes/pki/ca.pem \
>   --embed-certs=true \
>   --server=https://192.168.1.106:6443 \
>   --kubeconfig=/etc/kubernetes/scheduler.kubeconfig
-bash: --certificate-authority=/etc/kubernetes/pki/ca.pem: No such file or directory
[root@k8s-master01 pki]# kubectl config set-cluster kubernetes \
>   --certificate-authority=/etc/kubernetes/pki/ca.pem \
>   --embed-certs=true \
>   --server=https://192.168.1.106:6443 \
>   --kubeconfig=/etc/kubernetes/scheduler.kubeconfig
Cluster "kubernetes" set.
[root@k8s-master01 pki]# kubectl config set-credentials system:kube-scheduler \
>      --client-certificate=/etc/kubernetes/pki/scheduler.pem \
>      --client-key=/etc/kubernetes/pki/scheduler-key.pem \
>      --embed-certs=true \
>      --kubeconfig=/etc/kubernetes/scheduler.kubeconfig
User "system:kube-scheduler" set.
[root@k8s-master01 pki]# kubectl config set-context system:kube-scheduler@kubernetes \
>      --cluster=kubernetes \
>      --user=system:kube-scheduler \
>      --kubeconfig=/etc/kubernetes/scheduler.kubeconfig
Context "system:kube-scheduler@kubernetes" created.
[root@k8s-master01 pki]# kubectl config use-context system:kube-scheduler@kubernetes \
>      --kubeconfig=/etc/kubernetes/scheduler.kubeconfig
Switched to context "system:kube-scheduler@kubernetes".


生成admin的证书配置
cat > admin-csr.json << EOF 
{
  "CN": "admin",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "system:masters",
      "OU": "Kubernetes-manual"
    }
  ]
}
EOF
# 这段代码是一个JSON格式的配置文件，用于创建和配置一个名为"admin"的Kubernetes凭证。
# 
# 这个凭证包含以下字段：
# 
# - "CN": "admin": 这是凭证的通用名称，表示这是一个管理员凭证。
# - "key": 这是一个包含证书密钥相关信息的对象。
#   - "algo": "rsa"：这是使用的加密算法类型，这里是RSA加密算法。
#   - "size": 2048：这是密钥的大小，这里是2048位。
# - "names": 这是一个包含证书名称信息的数组。
#   - "C": "CN"：这是证书的国家/地区字段，这里是中国。
#   - "ST": "Beijing"：这是证书的省/州字段，这里是北京。
#   - "L": "Beijing"：这是证书的城市字段，这里是北京。
#   - "O": "system:masters"：这是证书的组织字段，这里是system:masters，表示系统的管理员组。
#   - "OU": "Kubernetes-manual"：这是证书的部门字段，这里是Kubernetes-manual。
# 
# 通过这个配置文件创建的凭证将具有管理员权限，并且可以用于管理Kubernetes集群。

cfssl gencert \
   -ca=/etc/kubernetes/pki/ca.pem \
   -ca-key=/etc/kubernetes/pki/ca-key.pem \
   -config=ca-config.json \
   -profile=kubernetes \
   admin-csr.json | cfssljson -bare /etc/kubernetes/pki/admin

# 上述命令是使用cfssl工具生成Kubernetes admin的证书。
# 
# 具体解释如下：
# 
# 1. `cfssl gencert`：使用cfssl工具生成证书。
# 2. `-ca=/etc/kubernetes/pki/ca.pem`：指定根证书文件的路径。在这里，是指定根证书的路径为`/etc/kubernetes/pki/ca.pem`。
# 3. `-ca-key=/etc/kubernetes/pki/ca-key.pem`：指定根证书私钥文件的路径。在这里，是指定根证书私钥的路径为`/etc/kubernetes/pki/ca-key.pem`。
# 4. `-config=ca-config.json`：指定证书配置文件的路径。在这里，是指定证书配置文件的路径为`ca-config.json`。
# 5. `-profile=kubernetes`：指定证书的配置文件中的一个配置文件模板。在这里，是指定配置文件中的`kubernetes`配置模板。
# 6. `admin-csr.json`：指定admin的证书签名请求文件（CSR）的路径。在这里，是指定请求文件的路径为`admin-csr.json`。
# 7. `|`（管道符号）：将前一个命令的输出作为下一个命令的输入。
# 8. `cfssljson`：将cfssl工具生成的证书签名请求(CSR)进行解析。
# 9. `-bare /etc/kubernetes/pki/admin`：指定输出路径和前缀。在这里，是将解析的证书签名请求生成以下文件：`/etc/kubernetes/pki/admin.pem`（包含了证书）、`/etc/kubernetes/pki/admin-key.pem`（包含了私钥）。
# 
# 总结来说，这个命令的目的是根据根证书、根证书私钥、证书配置文件、CSR文件等生成Kubernetes Scheduler的证书和私钥文件。
[root@k8s-master01 pki]# cat > admin-csr.json << EOF 
> {
>   "CN": "admin",
>   "key": {
>     "algo": "rsa",
>     "size": 2048
>   },
>   "names": [
>     {
>       "C": "CN",
>       "ST": "Beijing",
>       "L": "Beijing",
>       "O": "system:masters",
>       "OU": "Kubernetes-manual"
>     }
>   ]
> }
> EOF
[root@k8s-master01 pki]# cfssl gencert \
>    -ca=/etc/kubernetes/pki/ca.pem \
>    -ca-key=/etc/kubernetes/pki/ca-key.pem \
>    -config=ca-config.json \
>    -profile=kubernetes \
>    admin-csr.json | cfssljson -bare /etc/kubernetes/pki/admin
2026/02/01 16:54:05 [INFO] generate received request
2026/02/01 16:54:05 [INFO] received CSR
2026/02/01 16:54:05 [INFO] generating key: rsa-2048
2026/02/01 16:54:05 [INFO] encoded CSR
2026/02/01 16:54:05 [INFO] signed certificate with serial number 24503141848049962704341246287357656393783479271
2026/02/01 16:54:05 [WARNING] This certificate lacks a "hosts" field. This makes it unsuitable for
websites. For more information see the Baseline Requirements for the Issuance and Management
of Publicly-Trusted Certificates, v.1.1.6, from the CA/Browser Forum (https://cabforum.org);
specifically, section 10.2.3 ("Information Requirements").


# 在《5.高可用配置》选择使用那种高可用方案
# 若使用 haproxy、keepalived 那么为 `--server=https://192.168.1.106:6443`
# 若使用 nginx方案，那么为 `--server=https://127.0.0.1:8443`

kubectl config set-cluster kubernetes \
  --certificate-authority=/etc/kubernetes/pki/ca.pem \
  --embed-certs=true \
  --server=https://192.168.1.106:6443 \
  --kubeconfig=/etc/kubernetes/admin.kubeconfig

[root@k8s-master01 pki]# kubectl config set-cluster kubernetes \
>   --certificate-authority=/etc/kubernetes/pki/ca.pem \
>   --embed-certs=true \
>   --server=https://192.168.1.106:6443 \
>   --kubeconfig=/etc/kubernetes/admin.kubeconfig
Cluster "kubernetes" set.

# 该命令用于配置一个名为"kubernetes"的集群，并将其应用到/etc/kubernetes/scheduler.kubeconfig文件中。
# 
# 该命令的解释如下：
# - `kubectl config set-cluster kubernetes`: 设置一个集群并命名为"kubernetes"。
# - `--certificate-authority=/etc/kubernetes/pki/ca.pem`: 指定集群使用的证书授权机构的路径。
# - `--embed-certs=true`: 该标志指示将证书嵌入到生成的kubeconfig文件中。
# - `--server=https://127.0.0.1:8443`: 指定集群的 API server 位置。
# - `--kubeconfig=/etc/kubernetes/admin.kubeconfig`: 指定要保存 kubeconfig 文件的路径和名称。

kubectl config set-credentials kubernetes-admin  \
  --client-certificate=/etc/kubernetes/pki/admin.pem     \
  --client-key=/etc/kubernetes/pki/admin-key.pem     \
  --embed-certs=true     \
  --kubeconfig=/etc/kubernetes/admin.kubeconfig
# 这段命令是用于设置 kubernetes-admin 组件的身份验证凭据，并生成相应的 kubeconfig 文件。
# 
# 解释每个选项的含义如下：
# - `kubectl config set-credentials kubernetes-admin`：设置 `kubernetes-admin` 用户的身份验证凭据。
# - `--client-certificate=/etc/kubernetes/pki/admin.pem`：指定一个客户端证书文件，用于基于证书的身份验证。在这种情况下，指定了 admin 组件的证书文件路径。
# - `--client-key=/etc/kubernetes/pki/admin-key.pem`：指定与客户端证书相对应的客户端私钥文件。
# - `--embed-certs=true`：将客户端证书和私钥嵌入到生成的 kubeconfig 文件中。
# - `--kubeconfig=/etc/kubernetes/admin.kubeconfig`：指定生成的 kubeconfig 文件的路径和名称。
# 
# 该命令的目的是为 admin 组件生成一个 kubeconfig 文件，以便进行身份验证和访问集群资源。kubeconfig 文件是一个包含了连接到 Kubernetes 集群所需的所有配置信息的文件，包括服务器地址、证书和秘钥等。


kubectl config set-context kubernetes-admin@kubernetes    \
  --cluster=kubernetes     \
  --user=kubernetes-admin     \
  --kubeconfig=/etc/kubernetes/admin.kubeconfig

# 该命令用于设置一个名为"kubernetes-admin@kubernetes"的上下文，具体配置如下：
# 
# 1. --cluster=kubernetes: 指定集群的名称为"kubernetes"，这个集群是在当前的kubeconfig文件中已经定义好的。
# 2. --user=kubernetes-admin: 指定用户的名称为"kubernetes-admin"，这个用户也是在当前的kubeconfig文件中已经定义好的。这个用户用于认证和授权admin组件访问Kubernetes集群的权限。
# 3. --kubeconfig=/etc/kubernetes/admin.kubeconfig: 指定kubeconfig文件的路径为"/etc/kubernetes/admin.kubeconfig"，这个文件将被用来保存上下文的配置信息。
# 
# 这个命令的作用是将上述的配置信息保存到指定的kubeconfig文件中，以便后续使用该文件进行认证和授权访问Kubernetes集群。


kubectl config use-context kubernetes-admin@kubernetes  --kubeconfig=/etc/kubernetes/admin.kubeconfig
# 上述命令是使用`kubectl`命令来配置Kubernetes集群中的调度器组件。
# 
# `kubectl config use-context`命令用于切换`kubectl`当前使用的上下文。上下文是Kubernetes集群、用户和命名空间的组合，用于确定`kubectl`的连接目标。下面解释这个命令的不同部分：
# 
# - `kubernetes-admin@kubernetes`是一个上下文名称。它指定了使用`kubernetes-admin`用户和`kubernetes`命名空间的系统级别上下文。系统级别上下文用于操作Kubernetes核心组件。
# 
# - `--kubeconfig=/etc/kubernetes/admin.kubeconfig`用于指定Kubernetes配置文件的路径。Kubernetes配置文件包含连接到Kubernetes集群所需的身份验证和连接信息。
# 
# 通过运行以上命令，`kubectl`将使用指定的上下文和配置文件，以便在以后的命令中能正确地与Kubernetes集群中的调度器组件进行交互。

[root@k8s-master01 pki]# kubectl config set-credentials system:kube-scheduler \
>      --client-certificate=/etc/kubernetes/pki/scheduler.pem \
>      --client-key=/etc/kubernetes/pki/scheduler-key.pem \
>      --embed-certs=true \
>      --kubeconfig=/etc/kubernetes/scheduler.kubeconfig
User "system:kube-scheduler" set.
[root@k8s-master01 pki]# kubectl config set-context system:kube-scheduler@kubernetes \
>      --cluster=kubernetes \
>      --user=system:kube-scheduler \
>      --kubeconfig=/etc/kubernetes/scheduler.kubeconfig
Context "system:kube-scheduler@kubernetes" created.
[root@k8s-master01 pki]# kubectl config use-context system:kube-scheduler@kubernetes \
>      --kubeconfig=/etc/kubernetes/scheduler.kubeconfig
Switched to context "system:kube-scheduler@kubernetes".
[root@k8s-master01 pki]# cat > admin-csr.json << EOF 
> {
>   "CN": "admin",
>   "key": {
>     "algo": "rsa",
>     "size": 2048
>   },
>   "names": [
>     {
>       "C": "CN",
>       "ST": "Beijing",
>       "L": "Beijing",
>       "O": "system:masters",
>       "OU": "Kubernetes-manual"
>     }
>   ]
> }
> EOF
[root@k8s-master01 pki]# cfssl gencert \
>    -ca=/etc/kubernetes/pki/ca.pem \
>    -ca-key=/etc/kubernetes/pki/ca-key.pem \
>    -config=ca-config.json \
>    -profile=kubernetes \
>    admin-csr.json | cfssljson -bare /etc/kubernetes/pki/admin
2026/02/01 16:54:05 [INFO] generate received request
2026/02/01 16:54:05 [INFO] received CSR
2026/02/01 16:54:05 [INFO] generating key: rsa-2048
2026/02/01 16:54:05 [INFO] encoded CSR
2026/02/01 16:54:05 [INFO] signed certificate with serial number 24503141848049962704341246287357656393783479271
2026/02/01 16:54:05 [WARNING] This certificate lacks a "hosts" field. This makes it unsuitable for
websites. For more information see the Baseline Requirements for the Issuance and Management
of Publicly-Trusted Certificates, v.1.1.6, from the CA/Browser Forum (https://cabforum.org);
specifically, section 10.2.3 ("Information Requirements").
[root@k8s-master01 pki]# kubectl config set-cluster kubernetes \
>   --certificate-authority=/etc/kubernetes/pki/ca.pem \
>   --embed-certs=true \
>   --server=https://192.168.1.106:6443 \
>   --kubeconfig=/etc/kubernetes/admin.kubeconfig
Cluster "kubernetes" set.
[root@k8s-master01 pki]# kubectl config set-credentials kubernetes-admin  \
>   --client-certificate=/etc/kubernetes/pki/admin.pem     \
>   --client-key=/etc/kubernetes/pki/admin-key.pem     \
>   --embed-certs=true     \
>   --kubeconfig=/etc/kubernetes/admin.kubeconfig
User "kubernetes-admin" set.
[root@k8s-master01 pki]# kubectl config set-context kubernetes-admin@kubernetes    \
>   --cluster=kubernetes     \
>   --user=kubernetes-admin     \
>   --kubeconfig=/etc/kubernetes/admin.kubeconfig
Context "kubernetes-admin@kubernetes" created.
[root@k8s-master01 pki]# kubectl config use-context kubernetes-admin@kubernetes  --kubeconfig=/etc/kubernetes/admin.kubeconfig
Switched to context "kubernetes-admin@kubernetes".


创建kube-proxy证书

cat > kube-proxy-csr.json  << EOF 
{
  "CN": "system:kube-proxy",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "Beijing",
      "L": "Beijing",
      "O": "system:kube-proxy",
      "OU": "Kubernetes-manual"
    }
  ]
}
EOF
# 这段代码是一个JSON格式的配置文件，用于创建和配置一个名为"kube-proxy-csr"的Kubernetes凭证。
# 
# 这个凭证包含以下字段：
# 
# - "CN": "system:kube-proxy": 这是凭证的通用名称，表示这是一个管理员凭证。
# - "key": 这是一个包含证书密钥相关信息的对象。
#   - "algo": "rsa"：这是使用的加密算法类型，这里是RSA加密算法。
#   - "size": 2048：这是密钥的大小，这里是2048位。
# - "names": 这是一个包含证书名称信息的数组。
#   - "C": "CN"：这是证书的国家/地区字段，这里是中国。
#   - "ST": "Beijing"：这是证书的省/州字段，这里是北京。
#   - "L": "Beijing"：这是证书的城市字段，这里是北京。
#   - "O": "system:kube-proxy"：这是证书的组织字段，这里是system:kube-proxy。
#   - "OU": "Kubernetes-manual"：这是证书的部门字段，这里是Kubernetes-manual。
# 
# 通过这个配置文件创建的凭证将具有管理员权限，并且可以用于管理Kubernetes集群。

cfssl gencert \
   -ca=/etc/kubernetes/pki/ca.pem \
   -ca-key=/etc/kubernetes/pki/ca-key.pem \
   -config=ca-config.json \
   -profile=kubernetes \
   kube-proxy-csr.json | cfssljson -bare /etc/kubernetes/pki/kube-proxy

# 上述命令是使用cfssl工具生成Kubernetes admin的证书。
# 
# 具体解释如下：
# 
# 1. `cfssl gencert`：使用cfssl工具生成证书。
# 2. `-ca=/etc/kubernetes/pki/ca.pem`：指定根证书文件的路径。在这里，是指定根证书的路径为`/etc/kubernetes/pki/ca.pem`。
# 3. `-ca-key=/etc/kubernetes/pki/ca-key.pem`：指定根证书私钥文件的路径。在这里，是指定根证书私钥的路径为`/etc/kubernetes/pki/ca-key.pem`。
# 4. `-config=ca-config.json`：指定证书配置文件的路径。在这里，是指定证书配置文件的路径为`ca-config.json`。
# 5. `-profile=kubernetes`：指定证书的配置文件中的一个配置文件模板。在这里，是指定配置文件中的`kubernetes`配置模板。
# 6. `kube-proxy-csr.json`：指定admin的证书签名请求文件（CSR）的路径。在这里，是指定请求文件的路径为`kube-proxy-csr.json`。
# 7. `|`（管道符号）：将前一个命令的输出作为下一个命令的输入。
# 8. `cfssljson`：将cfssl工具生成的证书签名请求(CSR)进行解析。
# 9. `-bare /etc/kubernetes/pki/kube-proxy`：指定输出路径和前缀。在这里，是将解析的证书签名请求生成以下文件：`/etc/kubernetes/pki/kube-proxy.pem`（包含了证书）、`/etc/kubernetes/pki/kube-proxy-key.pem`（包含了私钥）。
# 
# 总结来说，这个命令的目的是根据根证书、根证书私钥、证书配置文件、CSR文件等生成Kubernetes Scheduler的证书和私钥文件。


# 在《5.高可用配置》选择使用那种高可用方案
# 若使用 haproxy、keepalived 那么为 `--server=https://192.168.1.106:6443`
# 若使用 nginx方案，那么为 `--server=https://127.0.0.1:8443`

kubectl config set-cluster kubernetes     \
  --certificate-authority=/etc/kubernetes/pki/ca.pem     \
  --embed-certs=false     \
  --server=https://192.168.1.106:6443     \
  --kubeconfig=/etc/kubernetes/kube-proxy.kubeconfig
# 该命令用于配置一个名为"kubernetes"的集群，并将其应用到/etc/kubernetes/kube-proxy.kubeconfig文件中。
# 
# 该命令的解释如下：
# - `kubectl config set-cluster kubernetes`: 设置一个集群并命名为"kubernetes"。
# - `--certificate-authority=/etc/kubernetes/pki/ca.pem`: 指定集群使用的证书授权机构的路径。
# - `--embed-certs=true`: 该标志指示将证书嵌入到生成的kubeconfig文件中。
# - `--server=https://127.0.0.1:8443`: 指定集群的 API server 位置。
# - `--kubeconfig=/etc/kubernetes/kube-proxy.kubeconfig`: 指定要保存 kubeconfig 文件的路径和名称。

kubectl config set-credentials kube-proxy  \
  --client-certificate=/etc/kubernetes/pki/kube-proxy.pem     \
  --client-key=/etc/kubernetes/pki/kube-proxy-key.pem     \
  --embed-certs=false     \
  --kubeconfig=/etc/kubernetes/kube-proxy.kubeconfig
# 这段命令是用于设置 kube-proxy 组件的身份验证凭据，并生成相应的 kubeconfig 文件。
# 
# 解释每个选项的含义如下：
# - `kubectl config set-credentials kube-proxy`：设置 `kube-proxy` 用户的身份验证凭据。
# - `--client-certificate=/etc/kubernetes/pki/kube-proxy.pem`：指定一个客户端证书文件，用于基于证书的身份验证。在这种情况下，指定了 kube-proxy 组件的证书文件路径。
# - `--client-key=/etc/kubernetes/pki/kube-proxy-key.pem`：指定与客户端证书相对应的客户端私钥文件。
# - `--embed-certs=true`：将客户端证书和私钥嵌入到生成的 kubeconfig 文件中。
# - `--kubeconfig=/etc/kubernetes/kube-proxy.kubeconfig`：指定生成的 kubeconfig 文件的路径和名称。
# 
# 该命令的目的是为 kube-proxy 组件生成一个 kubeconfig 文件，以便进行身份验证和访问集群资源。kubeconfig 文件是一个包含了连接到 Kubernetes 集群所需的所有配置信息的文件，包括服务器地址、证书和秘钥等。

kubectl config set-context kube-proxy@kubernetes    \
  --cluster=kubernetes     \
  --user=kube-proxy     \
  --kubeconfig=/etc/kubernetes/kube-proxy.kubeconfig

# 该命令用于设置一个名为"kube-proxy@kubernetes"的上下文，具体配置如下：
# 
# 1. --cluster=kubernetes: 指定集群的名称为"kubernetes"，这个集群是在当前的kubeconfig文件中已经定义好的。
# 2. --user=kube-proxy: 指定用户的名称为"kube-proxy"，这个用户也是在当前的kubeconfig文件中已经定义好的。这个用户用于认证和授权kube-proxy组件访问Kubernetes集群的权限。
# 3. --kubeconfig=/etc/kubernetes/kube-proxy.kubeconfig: 指定kubeconfig文件的路径为"/etc/kubernetes/kube-proxy.kubeconfig"，这个文件将被用来保存上下文的配置信息。
# 
# 这个命令的作用是将上述的配置信息保存到指定的kubeconfig文件中，以便后续使用该文件进行认证和授权访问Kubernetes集群。

kubectl config use-context kube-proxy@kubernetes  --kubeconfig=/etc/kubernetes/kube-proxy.kubeconfig
# 上述命令是使用`kubectl`命令来配置Kubernetes集群中的调度器组件。
# 
# `kubectl config use-context`命令用于切换`kubectl`当前使用的上下文。上下文是Kubernetes集群、用户和命名空间的组合，用于确定`kubectl`的连接目标。下面解释这个命令的不同部分：
# 
# - `kube-proxy@kubernetes`是一个上下文名称。它指定了使用`kube-proxy`用户和`kubernetes`命名空间的系统级别上下文。系统级别上下文用于操作Kubernetes核心组件。
# 
# - `--kubeconfig=/etc/kubernetes/kube-proxy.kubeconfig`用于指定Kubernetes配置文件的路径。Kubernetes配置文件包含连接到Kubernetes集群所需的身份验证和连接信息。
# 
# 通过运行以上命令，`kubectl`将使用指定的上下文和配置文件，以便在以后的命令中能正确地与Kubernetes集群中的调度器组件进行交互。

[root@k8s-master01 pki]# cat > kube-proxy-csr.json  << EOF 
> {
>   "CN": "system:kube-proxy",
>   "key": {
>     "algo": "rsa",
>     "size": 2048
>   },
>   "names": [
>     {
>       "C": "CN",
>       "ST": "Beijing",
>       "L": "Beijing",
>       "O": "system:kube-proxy",
>       "OU": "Kubernetes-manual"
>     }
>   ]
> }
> EOF
[root@k8s-master01 pki]# cfssl gencert \
>    -ca=/etc/kubernetes/pki/ca.pem \
>    -ca-key=/etc/kubernetes/pki/ca-key.pem \
>    -config=ca-config.json \
>    -profile=kubernetes \
>    kube-proxy-csr.json | cfssljson -bare /etc/kubernetes/pki/kube-proxy
2026/02/01 17:04:57 [INFO] generate received request
2026/02/01 17:04:57 [INFO] received CSR
2026/02/01 17:04:57 [INFO] generating key: rsa-2048
2026/02/01 17:04:57 [INFO] encoded CSR
2026/02/01 17:04:57 [INFO] signed certificate with serial number 236089380467674225779138599862788128111997036188
2026/02/01 17:04:57 [WARNING] This certificate lacks a "hosts" field. This makes it unsuitable for
websites. For more information see the Baseline Requirements for the Issuance and Management
of Publicly-Trusted Certificates, v.1.1.6, from the CA/Browser Forum (https://cabforum.org);
specifically, section 10.2.3 ("Information Requirements").
[root@k8s-master01 pki]# kubectl config set-cluster kubernetes     \
>   --certificate-authority=/etc/kubernetes/pki/ca.pem     \
>   --embed-certs=true     \
>   --server=https://192.168.1.106:6443     \
>   --kubeconfig=/etc/kubernetes/kube-proxy.kubeconfig
Cluster "kubernetes" set.
[root@k8s-master01 pki]# kubectl config set-credentials kube-proxy  \
>   --client-certificate=/etc/kubernetes/pki/kube-proxy.pem     \
>   --client-key=/etc/kubernetes/pki/kube-proxy-key.pem     \
>   --embed-certs=true     \
>   --kubeconfig=/etc/kubernetes/kube-proxy.kubeconfig
User "kube-proxy" set.
[root@k8s-master01 pki]# kubectl config set-context kube-proxy@kubernetes    \
>   --cluster=kubernetes     \
>   --user=kube-proxy     \
>   --kubeconfig=/etc/kubernetes/kube-proxy.kubeconfig
Context "kube-proxy@kubernetes" created.
[root@k8s-master01 pki]# kubectl config use-context kube-proxy@kubernetes  --kubeconfig=/etc/kubernetes/kube-proxy.kubeconfig
Switched to context "kube-proxy@kubernetes".


ServiceAccount Key ——secret
openssl genrsa -out /etc/kubernetes/pki/sa.key 2048
openssl rsa -in /etc/kubernetes/pki/sa.key -pubout -out /etc/kubernetes/pki/sa.pub

# 这两个命令是使用OpenSSL工具生成RSA密钥对。
# 
# 命令1：openssl genrsa -out /etc/kubernetes/pki/sa.key 2048
# 该命令用于生成私钥文件。具体解释如下：
# - openssl：openssl命令行工具。
# - genrsa：生成RSA密钥对。
# - -out /etc/kubernetes/pki/sa.key：指定输出私钥文件的路径和文件名。
# - 2048：指定密钥长度为2048位。
# 
# 命令2：openssl rsa -in /etc/kubernetes/pki/sa.key -pubout -out /etc/kubernetes/pki/sa.pub
# 该命令用于从私钥中导出公钥。具体解释如下：
# - openssl：openssl命令行工具。
# - rsa：与私钥相关的RSA操作。
# - -in /etc/kubernetes/pki/sa.key：指定输入私钥文件的路径和文件名。
# - -pubout：指定输出公钥。
# - -out /etc/kubernetes/pki/sa.pub：指定输出公钥文件的路径和文件名。
# 
# 总结：通过以上两个命令，我们可以使用OpenSSL工具生成一个RSA密钥对，并将私钥保存在/etc/kubernetes/pki/sa.key文件中，将公钥保存在/etc/kubernetes/pki/sa.pub文件中。

[root@k8s-master01 pki]# kubectl config use-context kube-proxy@kubernetes  --kubeconfig=/etc/kubernetes/kube-proxy.kubeconfig
Switched to context "kube-proxy@kubernetes".
[root@k8s-master01 pki]# openssl genrsa -out /etc/kubernetes/pki/sa.key 2048
Generating RSA private key, 2048 bit long modulus (2 primes)
....................................+++++
.....................................+++++
e is 65537 (0x010001)
[root@k8s-master01 pki]# openssl rsa -in /etc/kubernetes/pki/sa.key -pubout -out /etc/kubernetes/pki/sa.pub
writing RSA key


将证书发送到其他master节点
#其他节点创建目录
mkdir  /etc/kubernetes/pki/ -p
for NODE in k8s-master02 k8s-master03; do  for FILE in $(ls /etc/kubernetes/pki | grep -v etcd); do  scp /etc/kubernetes/pki/${FILE} $NODE:/etc/kubernetes/pki/${FILE}; done;  for FILE in admin.kubeconfig controller-manager.kubeconfig scheduler.kubeconfig; do  scp /etc/kubernetes/${FILE} $NODE:/etc/kubernetes/${FILE}; done; done



[root@k8s-master01 pki]# ll /etc/kubernetes/pki/
total 140
-rw-r--r-- 1 root root  225 Feb  1 16:53 admin-csr.json-----------------
-rw------- 1 root root 1679 Feb  1 16:54 admin-key.pem
-rw-r--r-- 1 root root 1025 Feb  1 16:54 admin.csr
-rw-r--r-- 1 root root 1444 Feb  1 16:54 admin.pem
-rw-r--r-- 1 root root  230 Feb  1 16:17 apiserver-csr.json-----------------
-rw------- 1 root root 1675 Feb  1 16:34 apiserver-key.pem
-rw-r--r-- 1 root root 1350 Feb  1 16:34 apiserver.csr
-rw-r--r-- 1 root root 1749 Feb  1 16:34 apiserver.pem
-rw-r--r-- 1 root root  294 Feb  1 16:32 ca-config.json-----------------
-rw-r--r-- 1 root root  265 Feb  1 16:17 ca-csr.json------------
-rw------- 1 root root 1679 Feb  1 16:17 ca-key.pem
-rw-r--r-- 1 root root 1070 Feb  1 16:17 ca.csr
-rw-r--r-- 1 root root 1363 Feb  1 16:17 ca.pem
-rw------- 1 root root 1679 Feb  1 16:40 controller-manager-key.pem
-rw-r--r-- 1 root root 1082 Feb  1 16:40 controller-manager.csr
-rw-r--r-- 1 root root 1501 Feb  1 16:40 controller-manager.pem
-rw-r--r-- 1 root root  118 Feb  1 16:34 front-proxy-ca-csr.json---------------
-rw------- 1 root root 1679 Feb  1 16:35 front-proxy-ca-key.pem
-rw-r--r-- 1 root root  940 Feb  1 16:35 front-proxy-ca.csr
-rw-r--r-- 1 root root 1094 Feb  1 16:35 front-proxy-ca.pem
-rw-r--r-- 1 root root   87 Feb  1 16:36 front-proxy-client-csr.json-----------
-rw------- 1 root root 1679 Feb  1 16:37 front-proxy-client-key.pem
-rw-r--r-- 1 root root  903 Feb  1 16:37 front-proxy-client.csr
-rw-r--r-- 1 root root 1188 Feb  1 16:37 front-proxy-client.pem
-rw-r--r-- 1 root root  240 Feb  1 17:04 kube-proxy-csr.json-----------
-rw------- 1 root root 1679 Feb  1 17:04 kube-proxy-key.pem
-rw-r--r-- 1 root root 1045 Feb  1 17:04 kube-proxy.csr
-rw-r--r-- 1 root root 1464 Feb  1 17:04 kube-proxy.pem
-rw-r--r-- 1 root root  266 Feb  1 16:39 manager-csr.json-------------
-rw------- 1 root root 1679 Feb  1 17:08 sa.key
-rw-r--r-- 1 root root  451 Feb  1 17:08 sa.pub
-rw-r--r-- 1 root root  248 Feb  1 16:46 scheduler-csr.json------------
-rw------- 1 root root 1679 Feb  1 16:46 scheduler-key.pem
-rw-r--r-- 1 root root 1058 Feb  1 16:46 scheduler.csr
-rw-r--r-- 1 root root 1476 Feb  1 16:46 scheduler.pem
[root@k8s-master01 pki]# ls /etc/kubernetes/pki/ |wc -l
35  35-9 json =26
[root@k8s-master01 pki]# 



k8s系统组件配置
k8s-master01节点创建etcd配置文件
cat > /etc/etcd/etcd.config.yml << EOF 
name: 'k8s-master01'
data-dir: /var/lib/etcd
wal-dir: /var/lib/etcd/wal
snapshot-count: 5000
heartbeat-interval: 100
election-timeout: 1000
quota-backend-bytes: 0

listen-peer-urls: 'https://192.168.1.101:2380'
listen-client-urls: 'https://192.168.1.101:2379,http://127.0.0.1:2379'
max-snapshots: 3
max-wals: 5
cors:
initial-advertise-peer-urls: 'https://192.168.1.101:2380'
advertise-client-urls: 'https://192.168.1.101:2379'
discovery:
discovery-fallback: 'proxy'
discovery-proxy:
discovery-srv:
initial-cluster: 'k8s-master01=https://192.168.1.101:2380,k8s-master02=https://192.168.1.102:2380,k8s-master03=https://192.168.1.103:2380'
initial-cluster-token: 'etcd-k8s-cluster'
initial-cluster-state: 'new'
strict-reconfig-check: false
enable-v2: true
enable-pprof: true
proxy: 'off'
proxy-failure-wait: 5000
proxy-refresh-interval: 30000
proxy-dial-timeout: 1000
proxy-write-timeout: 5000
proxy-read-timeout: 0
client-transport-security:
  cert-file: '/etc/kubernetes/pki/etcd/etcd.pem'
  key-file: '/etc/kubernetes/pki/etcd/etcd-key.pem'
  client-cert-auth: true
  trusted-ca-file: '/etc/kubernetes/pki/etcd/etcd-ca.pem'
  auto-tls: true
peer-transport-security:
  cert-file: '/etc/kubernetes/pki/etcd/etcd.pem'
  key-file: '/etc/kubernetes/pki/etcd/etcd-key.pem'
  peer-client-cert-auth: true
  trusted-ca-file: '/etc/kubernetes/pki/etcd/etcd-ca.pem'
  auto-tls: true
debug: false
log-package-levels:
log-outputs: [default]
force-new-cluster: false
EOF

k8s-master02节点创建etcd配置文件
cat > /etc/etcd/etcd.config.yml << EOF 
name: 'k8s-master02'
data-dir: /var/lib/etcd
wal-dir: /var/lib/etcd/wal
snapshot-count: 5000
heartbeat-interval: 100
election-timeout: 1000
quota-backend-bytes: 0
listen-peer-urls: 'https://192.168.1.102:2380'
listen-client-urls: 'https://192.168.1.102:2379,http://127.0.0.1:2379'
max-snapshots: 3
max-wals: 5
cors:
initial-advertise-peer-urls: 'https://192.168.1.102:2380'
advertise-client-urls: 'https://192.168.1.102:2379'
discovery:
discovery-fallback: 'proxy'
discovery-proxy:
discovery-srv:
initial-cluster: 'k8s-master01=https://192.168.1.101:2380,k8s-master02=https://192.168.1.102:2380,k8s-master03=https://192.168.1.103:2380'
initial-cluster-token: 'etcd-k8s-cluster'
initial-cluster-state: 'new'
strict-reconfig-check: false
enable-v2: true
enable-pprof: true
proxy: 'off'
proxy-failure-wait: 5000
proxy-refresh-interval: 30000
proxy-dial-timeout: 1000
proxy-write-timeout: 5000
proxy-read-timeout: 0
client-transport-security:
  cert-file: '/etc/kubernetes/pki/etcd/etcd.pem'
  key-file: '/etc/kubernetes/pki/etcd/etcd-key.pem'
  client-cert-auth: true
  trusted-ca-file: '/etc/kubernetes/pki/etcd/etcd-ca.pem'
  auto-tls: true
peer-transport-security:
  cert-file: '/etc/kubernetes/pki/etcd/etcd.pem'
  key-file: '/etc/kubernetes/pki/etcd/etcd-key.pem'
  peer-client-cert-auth: true
  trusted-ca-file: '/etc/kubernetes/pki/etcd/etcd-ca.pem'
  auto-tls: true
debug: false
log-package-levels:
log-outputs: [default]
force-new-cluster: false
EOF

k8s-master03节点创建etcd配置文件
cat > /etc/etcd/etcd.config.yml << EOF 
name: 'k8s-master03'
data-dir: /var/lib/etcd
wal-dir: /var/lib/etcd/wal
snapshot-count: 5000
heartbeat-interval: 100
election-timeout: 1000
quota-backend-bytes: 0
listen-peer-urls: 'https://192.168.1.103:2380'
listen-client-urls: 'https://192.168.1.103:2379,http://127.0.0.1:2379'
max-snapshots: 3
max-wals: 5
cors:
initial-advertise-peer-urls: 'https://192.168.1.103:2380'
advertise-client-urls: 'https://192.168.1.103:2379'
discovery:
discovery-fallback: 'proxy'
discovery-proxy:
discovery-srv:
initial-cluster: 'k8s-master01=https://192.168.1.101:2380,k8s-master02=https://192.168.1.102:2380,k8s-master03=https://192.168.1.103:2380'
initial-cluster-token: 'etcd-k8s-cluster'
initial-cluster-state: 'new'
strict-reconfig-check: false
enable-v2: true
enable-pprof: true
proxy: 'off'
proxy-failure-wait: 5000
proxy-refresh-interval: 30000
proxy-dial-timeout: 1000
proxy-write-timeout: 5000
proxy-read-timeout: 0
client-transport-security:
  cert-file: '/etc/kubernetes/pki/etcd/etcd.pem'
  key-file: '/etc/kubernetes/pki/etcd/etcd-key.pem'
  client-cert-auth: true
  trusted-ca-file: '/etc/kubernetes/pki/etcd/etcd-ca.pem'
  auto-tls: true
peer-transport-security:
  cert-file: '/etc/kubernetes/pki/etcd/etcd.pem'
  key-file: '/etc/kubernetes/pki/etcd/etcd-key.pem'
  peer-client-cert-auth: true
  trusted-ca-file: '/etc/kubernetes/pki/etcd/etcd-ca.pem'
  auto-tls: true
debug: false
log-package-levels:
log-outputs: [default]
force-new-cluster: false
EOF

创建etcd.service并启动---所有master节点操作
cat > /usr/lib/systemd/system/etcd.service << EOF

[Unit]
Description=Etcd Service
Documentation=https://coreos.com/etcd/docs/latest/
After=network.target

[Service]
Type=notify
ExecStart=/usr/local/bin/etcd --config-file=/etc/etcd/etcd.config.yml
Restart=on-failure
RestartSec=10
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
Alias=etcd3.service

EOF
# 这是一个系统服务配置文件，用于启动和管理Etcd服务。
# 
# [Unit] 部分包含了服务的一些基本信息，它定义了服务的描述和文档链接，并指定了服务应在网络连接之后启动。
# 
# [Service] 部分定义了服务的具体配置。在这里，服务的类型被设置为notify，意味着当服务成功启动时，它将通知系统。ExecStart 指定了启动服务时要执行的命令，这里是运行 /usr/local/bin/etcd 命令并传递一个配置文件 /etc/etcd/etcd.config.yml。Restart 设置为 on-failure，意味着当服务失败时将自动重启，并且在10秒后进行重启。LimitNOFILE 指定了服务的最大文件打开数。
# 
# [Install] 部分定义了服务的安装配置。WantedBy 指定了服务应该被启动的目标，这里是 multi-user.target，表示在系统进入多用户模式时启动。Alias 定义了一个别名，可以通过etcd3.service来引用这个服务。
# 
# 这个配置文件描述了如何启动和管理Etcd服务，并将其安装到系统中。通过这个配置文件，可以确保Etcd服务在系统启动后自动启动，并在出现问题时进行重启。


创建etcd证书目录-----> master节点操作
mkdir /etc/kubernetes/pki/etcd
ln -s /etc/etcd/ssl/* /etc/kubernetes/pki/etcd/

systemctl daemon-reload
# 用于重新加载systemd管理的单位文件。当你新增或修改了某个单位文件（如.service文件、.socket文件等），需要运行该命令来刷新systemd对该文件的配置。

systemctl enable --now etcd.service
# 启用并立即启动etcd.service单元。etcd.service是etcd守护进程的systemd服务单元。

systemctl restart etcd.service
# 重启etcd.service单元，即重新启动etcd守护进程。

systemctl status etcd.service
# etcd.service单元的当前状态，包括运行状态、是否启用等信息。


查看etcd状态
export ETCDCTL_API=3
etcdctl --endpoints="192.168.1.103:2379,192.168.1.102:2379,192.168.1.101:2379" --cacert=/etc/kubernetes/pki/etcd/etcd-ca.pem --cert=/etc/kubernetes/pki/etcd/etcd.pem --key=/etc/kubernetes/pki/etcd/etcd-key.pem  endpoint status --write-out=table

[root@k8s-master03 ssl]# systemctl daemon-reload
[root@k8s-master03 ssl]# systemctl enable --now etcd.service
Created symlink /etc/systemd/system/etcd3.service → /usr/lib/systemd/system/etcd.service.
Created symlink /etc/systemd/system/multi-user.target.wants/etcd.service → /usr/lib/systemd/system/etcd.service.
[root@k8s-master03 ssl]# systemctl restart etcd.service
[root@k8s-master03 ssl]# systemctl status etcd.service
● etcd.service - Etcd Service
   Loaded: loaded (/usr/lib/systemd/system/etcd.service; enabled; vendor preset: disabled)
   Active: active (running) since Sun 2026-02-01 18:07:02 CST; 20s ago
     Docs: https://coreos.com/etcd/docs/latest/
 Main PID: 5317 (etcd)
    Tasks: 7 (limit: 42916)
   Memory: 27.5M
   CGroup: /system.slice/etcd.service
           └─5317 /usr/local/bin/etcd --config-file=/etc/etcd/etcd.config.yml

Feb 01 18:07:02 k8s-master03 etcd[5317]: {"level":"info","ts":"2026-02-01T18:07:02.689846+0800","caller":"v3rpc/health.go:61","msg":"grpc service status changed","service":"","status":"SERVING"}
Feb 01 18:07:02 k8s-master03 etcd[5317]: {"level":"info","ts":"2026-02-01T18:07:02.690136+0800","caller":"embed/serve.go:210","msg":"serving client traffic insecurely; this is strongly discouraged!","traffic":"grpc+http","address":"127.0.0.1:2379"}
Feb 01 18:07:02 k8s-master03 etcd[5317]: {"level":"info","ts":"2026-02-01T18:07:02.690312+0800","caller":"embed/serve.go:124","msg":"ready to serve client requests"}
Feb 01 18:07:02 k8s-master03 etcd[5317]: {"level":"info","ts":"2026-02-01T18:07:02.690741+0800","caller":"v3rpc/health.go:61","msg":"grpc service status changed","service":"","status":"SERVING"}
Feb 01 18:07:02 k8s-master03 etcd[5317]: {"level":"info","ts":"2026-02-01T18:07:02.691275+0800","caller":"embed/serve.go:275","msg":"serving client traffic securely","traffic":"grpc+http","address":"192.168.1.103:2379"}
Feb 01 18:07:02 k8s-master03 etcd[5317]: {"level":"info","ts":"2026-02-01T18:07:02.691845+0800","caller":"etcdmain/main.go:44","msg":"notifying init daemon"}
Feb 01 18:07:02 k8s-master03 etcd[5317]: {"level":"info","ts":"2026-02-01T18:07:02.691883+0800","caller":"etcdmain/main.go:50","msg":"successfully notified init daemon"}
Feb 01 18:07:02 k8s-master03 systemd[1]: Started Etcd Service.
Feb 01 18:07:07 k8s-master03 etcd[5317]: {"level":"warn","ts":"2026-02-01T18:07:07.599040+0800","caller":"rafthttp/probing_status.go:82","msg":"prober found high clock drift","round-tripper-name":"ROUND_TRIPPER_RAFT_MESSAGE","remote-peer-id":"e3adc675ac3b3dbd","clock-drift":"31.905816106s","rtt":"2.429699ms"}
Feb 01 18:07:07 k8s-master03 etcd[5317]: {"level":"warn","ts":"2026-02-01T18:07:07.599172+0800","caller":"rafthttp/probing_status.go:82","msg":"prober found high clock drift","round-tripper-name":"ROUND_TRIPPER_SNAPSHOT","remote-peer-id":"e3adc675ac3b3dbd","clock-drift":"31.905737665s","rtt":"2.48294ms"}
[root@k8s-master03 ssl]# export ETCDCTL_API=3
[root@k8s-master03 ssl]# etcdctl --endpoints="192.168.1.103:2379,192.168.1.102:2379,192.168.1.101:2379" --cacert=/etc/kubernetes/pki/etcd/etcd-ca.pem --cert=/etc/kubernetes/pki/etcd/etcd.pem --key=/etc/kubernetes/pki/etcd/etcd-key.pem  endpoint status --write-out=table
+--------------------+------------------+---------+---------+-----------+------------+-----------+------------+--------------------+--------+
|      ENDPOINT      |        ID        | VERSION | DB SIZE | IS LEADER | IS LEARNER | RAFT TERM | RAFT INDEX | RAFT APPLIED INDEX | ERRORS |
+--------------------+------------------+---------+---------+-----------+------------+-----------+------------+--------------------+--------+
| 192.168.1.103:2379 |  d913ef651a37726 |  3.5.26 |   20 kB |     false |      false |         5 |         15 |                 15 |        |
| 192.168.1.102:2379 | a77e5ca7bd4dc035 |  3.5.26 |   20 kB |     false |      false |         5 |         15 |                 15 |        |
| 192.168.1.101:2379 | e3adc675ac3b3dbd |  3.5.26 |   20 kB |      true |      false |         5 |         15 |                 15 |        |
+--------------------+------------------+---------+---------+-----------+------------+-----------+------------+--------------------+--------+


安装keepalived和haproxy服务
systemctl disable --now firewalld
setenforce 0
sed -i 's#SELINUX=enforcing#SELINUX=disabled#g' /etc/selinux/config
yum -y install keepalived haproxy

3台master节点配置
# cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.bak

cat >/etc/haproxy/haproxy.cfg<<"EOF"
global
 maxconn 2000
 ulimit-n 16384
 log 127.0.0.1 local0 err
 stats timeout 30s

defaults
 log global
 mode http
 option httplog
 timeout connect 5000
 timeout client 50000
 timeout server 50000
 timeout http-request 15s
 timeout http-keep-alive 15s


frontend monitor-in
 bind *:33305
 mode http
 option httplog
 monitor-uri /monitor

frontend k8s-master
 bind 0.0.0.0:9443
 bind 127.0.0.1:9443
 mode tcp
 option tcplog
 tcp-request inspect-delay 5s
 default_backend k8s-master


backend k8s-master
 mode tcp
 option tcplog
 option tcp-check
 balance roundrobin
 default-server inter 10s downinter 5s rise 2 fall 2 slowstart 60s maxconn 250 maxqueue 256 weight 100
  server k8s-master01 192.168.1.101:6443 check
  server k8s-master02 192.168.1.102:6443 check
  server k8s-master03 192.168.1.103:6443 check
EOF


Master01配置keepalived master节点
#cp /etc/keepalived/keepalived.conf /etc/keepalived/keepalived.conf.bak

cat > /etc/keepalived/keepalived.conf << EOF
! Configuration File for keepalived

global_defs {
    router_id LVS_DEVEL
}

vrrp_script chk_apiserver {
    script "/etc/keepalived/check_apiserver.sh"
    interval 5
    weight -5
    fall 2
    rise 1
}

vrrp_instance VI_1 {
    state MASTER
    interface ens160
    mcast_src_ip 192.168.1.101
    virtual_router_id 51
    priority 100
    nopreempt
    advert_int 2

    authentication {
        auth_type PASS
        auth_pass K8SHA_KA_AUTH
    }

    virtual_ipaddress {
        192.168.1.106
    }

    track_script {
        chk_apiserver
    }
}
EOF
Master02配置keepalived backup节点
# cp /etc/keepalived/keepalived.conf /etc/keepalived/keepalived.conf.bak

cat > /etc/keepalived/keepalived.conf << EOF
! Configuration File for keepalived

global_defs {
    router_id LVS_DEVEL
}

vrrp_script chk_apiserver {
    script "/etc/keepalived/check_apiserver.sh"
    interval 5
    weight -5
    fall 2
    rise 1
}

vrrp_instance VI_1 {
    state BACKUP
    interface ens160
    mcast_src_ip 192.168.1.102
    virtual_router_id 51
    priority 100
    nopreempt
    advert_int 2

    authentication {
        auth_type PASS
        auth_pass K8SHA_KA_AUTH
    }

    virtual_ipaddress {
        192.168.1.106
    }

    track_script {
        chk_apiserver
    }
}
EOF

Master03配置keepalived backup节点

# cp /etc/keepalived/keepalived.conf /etc/keepalived/keepalived.conf.bak

cat > /etc/keepalived/keepalived.conf << EOF
! Configuration File for keepalived

global_defs {
    router_id LVS_DEVEL
}

vrrp_script chk_apiserver {
    script "/etc/keepalived/check_apiserver.sh"
    interval 5
    weight -5
    fall 2
    rise 1
}

vrrp_instance VI_1 {
    state BACKUP
    interface ens160
    mcast_src_ip 192.168.1.103
    virtual_router_id 51
    priority 100
    nopreempt
    advert_int 2

    authentication {
        auth_type PASS
        auth_pass K8SHA_KA_AUTH
    }

    virtual_ipaddress {
        192.168.1.106
    }

    track_script {
        chk_apiserver
    }
}
EOF

健康检查脚本配置（lb主机）（3台都执行）

cat >  /etc/keepalived/check_apiserver.sh << EOF
#!/bin/bash

err=0
for k in \$(seq 1 3)
do
    check_code=\$(pgrep haproxy)
    if [[ \$check_code == "" ]]; then
        err=\$(expr \$err + 1)
        sleep 1
        continue
    else
        err=0
        break
    fi
done

if [[ \$err != "0" ]]; then
    echo "systemctl stop keepalived"
    /usr/bin/systemctl stop keepalived
    exit 1
else
    exit 0
fi
EOF

# 给脚本授权

chmod +x /etc/keepalived/check_apiserver.sh


systemctl daemon-reload
# 用于重新加载systemd管理的单位文件。当你新增或修改了某个单位文件（如.service文件、.socket文件等），需要运行该命令来刷新systemd对该文件的配置。
systemctl enable --now haproxy.service
# 启用并立即启动haproxy.service单元。haproxy.service是haproxy守护进程的systemd服务单元。
systemctl enable --now keepalived.service
# 启用并立即启动keepalived.service单元。keepalived.service是keepalived守护进程的systemd服务单元。
systemctl status haproxy.service
# haproxy.service单元的当前状态，包括运行状态、是否启用等信息。
systemctl status keepalived.service
# keepalived.service单元的当前状态，包括运行状态、是否启用等信息。


验证是否可以漂移
[root@k8s-master01 etcd]# ip addr | grep 192.168.1.106
    inet 192.168.1.36/32 scope global ens160
[root@k8s-master01 etcd]# systemctl stop haproxy
另外的master（2、3）
[root@k8s-master0* ssl]# ip addr | grep 192.168.1.36
    inet 192.168.1.36/32 scope global ens160
验证结束后
[root@k8s-master01 etcd]# systemctl start haproxy

创建apiserver（所有master节点）
master01节点配置
# 若关闭IPv6 删除 --service-cluster-ip-range 的 IPv6 即可
cat > /usr/lib/systemd/system/kube-apiserver.service << EOF
[Unit]
Description=Kubernetes API Server
Documentation=https://github.com/kubernetes/kubernetes
After=network.target

[Service]
ExecStart=/usr/local/bin/kube-apiserver \
      --v=2  \
      --allow-privileged=true  \
      --bind-address=0.0.0.0  \
      --secure-port=6443  \
      --advertise-address=192.168.1.101 \
      --service-cluster-ip-range=10.96.0.0/12  \
      --service-node-port-range=30000-32767  \
      --etcd-servers=https://192.168.1.101:2379,https://192.168.1.102:2379,https://192.168.1.103:2379 \
      --etcd-cafile=/etc/etcd/ssl/etcd-ca.pem  \
      --etcd-certfile=/etc/etcd/ssl/etcd.pem  \
      --etcd-keyfile=/etc/etcd/ssl/etcd-key.pem  \
      --client-ca-file=/etc/kubernetes/pki/ca.pem  \
      --tls-cert-file=/etc/kubernetes/pki/apiserver.pem  \
      --tls-private-key-file=/etc/kubernetes/pki/apiserver-key.pem  \
      --kubelet-client-certificate=/etc/kubernetes/pki/apiserver.pem  \
      --kubelet-client-key=/etc/kubernetes/pki/apiserver-key.pem  \
      --service-account-key-file=/etc/kubernetes/pki/sa.pub  \
      --service-account-signing-key-file=/etc/kubernetes/pki/sa.key  \
      --service-account-issuer=https://kubernetes.default.svc.cluster.local \
      --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname  \
      --enable-admission-plugins=NamespaceLifecycle,LimitRanger,ServiceAccount,DefaultStorageClass,DefaultTolerationSeconds,NodeRestriction,ResourceQuota  \
      --authorization-mode=Node,RBAC  \
      --enable-bootstrap-token-auth=true  \
      --requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.pem  \
      --proxy-client-cert-file=/etc/kubernetes/pki/front-proxy-client.pem  \
      --proxy-client-key-file=/etc/kubernetes/pki/front-proxy-client-key.pem  \
      --requestheader-allowed-names=aggregator  \
      --requestheader-group-headers=X-Remote-Group  \
      --requestheader-extra-headers-prefix=X-Remote-Extra-  \
      --requestheader-username-headers=X-Remote-User \
      --enable-aggregator-routing=true
Restart=on-failure
RestartSec=10s
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target

EOF


master02节点配置
# 若关闭IPv6 删除 --service-cluster-ip-range 的 IPv6 即可
cat > /usr/lib/systemd/system/kube-apiserver.service << EOF
[Unit]
Description=Kubernetes API Server
Documentation=https://github.com/kubernetes/kubernetes
After=network.target

[Service]
ExecStart=/usr/local/bin/kube-apiserver \
      --v=2  \
      --allow-privileged=true  \
      --bind-address=0.0.0.0  \
      --secure-port=6443  \
      --advertise-address=192.168.1.102 \
      --service-cluster-ip-range=10.96.0.0/12  \
      --service-node-port-range=30000-32767  \
      --etcd-servers=https://192.168.1.101:2379,https://192.168.1.102:2379,https://192.168.1.103:2379 \
      --etcd-cafile=/etc/etcd/ssl/etcd-ca.pem  \
      --etcd-certfile=/etc/etcd/ssl/etcd.pem  \
      --etcd-keyfile=/etc/etcd/ssl/etcd-key.pem  \
      --client-ca-file=/etc/kubernetes/pki/ca.pem  \
      --tls-cert-file=/etc/kubernetes/pki/apiserver.pem  \
      --tls-private-key-file=/etc/kubernetes/pki/apiserver-key.pem  \
      --kubelet-client-certificate=/etc/kubernetes/pki/apiserver.pem  \
      --kubelet-client-key=/etc/kubernetes/pki/apiserver-key.pem  \
      --service-account-key-file=/etc/kubernetes/pki/sa.pub  \
      --service-account-signing-key-file=/etc/kubernetes/pki/sa.key  \
      --service-account-issuer=https://kubernetes.default.svc.cluster.local \
      --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname  \
      --enable-admission-plugins=NamespaceLifecycle,LimitRanger,ServiceAccount,DefaultStorageClass,DefaultTolerationSeconds,NodeRestriction,ResourceQuota  \
      --authorization-mode=Node,RBAC  \
      --enable-bootstrap-token-auth=true  \
      --requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.pem  \
      --proxy-client-cert-file=/etc/kubernetes/pki/front-proxy-client.pem  \
      --proxy-client-key-file=/etc/kubernetes/pki/front-proxy-client-key.pem  \
      --requestheader-allowed-names=aggregator  \
      --requestheader-group-headers=X-Remote-Group  \
      --requestheader-extra-headers-prefix=X-Remote-Extra-  \
      --requestheader-username-headers=X-Remote-User \
      --enable-aggregator-routing=true
Restart=on-failure
RestartSec=10s
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target

EOF


master03节点配置
# 若关闭IPv6 删除 --service-cluster-ip-range 的 IPv6 即可
cat > /usr/lib/systemd/system/kube-apiserver.service << EOF
[Unit]
Description=Kubernetes API Server
Documentation=https://github.com/kubernetes/kubernetes
After=network.target

[Service]
ExecStart=/usr/local/bin/kube-apiserver \
      --v=2  \
      --allow-privileged=true  \
      --bind-address=0.0.0.0  \
      --secure-port=6443  \
      --advertise-address=192.168.1.101 \
      --service-cluster-ip-range=10.96.0.0/12  \
      --service-node-port-range=30000-32767  \
      --etcd-servers=https://192.168.1.101:2379,https://192.168.1.102:2379,https://192.168.1.103:2379 \
      --etcd-cafile=/etc/etcd/ssl/etcd-ca.pem  \
      --etcd-certfile=/etc/etcd/ssl/etcd.pem  \
      --etcd-keyfile=/etc/etcd/ssl/etcd-key.pem  \
      --client-ca-file=/etc/kubernetes/pki/ca.pem  \
      --tls-cert-file=/etc/kubernetes/pki/apiserver.pem  \
      --tls-private-key-file=/etc/kubernetes/pki/apiserver-key.pem  \
      --kubelet-client-certificate=/etc/kubernetes/pki/apiserver.pem  \
      --kubelet-client-key=/etc/kubernetes/pki/apiserver-key.pem  \
      --service-account-key-file=/etc/kubernetes/pki/sa.pub  \
      --service-account-signing-key-file=/etc/kubernetes/pki/sa.key  \
      --service-account-issuer=https://kubernetes.default.svc.cluster.local \
      --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname  \
      --enable-admission-plugins=NamespaceLifecycle,LimitRanger,ServiceAccount,DefaultStorageClass,DefaultTolerationSeconds,NodeRestriction,ResourceQuota  \
      --authorization-mode=Node,RBAC  \
      --enable-bootstrap-token-auth=true  \
      --requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.pem  \
      --proxy-client-cert-file=/etc/kubernetes/pki/front-proxy-client.pem  \
      --proxy-client-key-file=/etc/kubernetes/pki/front-proxy-client-key.pem  \
      --requestheader-allowed-names=aggregator  \
      --requestheader-group-headers=X-Remote-Group  \
      --requestheader-extra-headers-prefix=X-Remote-Extra-  \
      --requestheader-username-headers=X-Remote-User \
      --enable-aggregator-routing=true
Restart=on-failure
RestartSec=10s
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target

EOF

验证 curl -k https://192.168.1.101:6443/healthz    OK 

配置kube-controller-manager service  --> 3台 master
cat > /usr/lib/systemd/system/kube-controller-manager.service << 'EOF'
[Unit]
Description=Kubernetes Controller Manager
Documentation=https://github.com/kubernetes/kubernetes
After=network.target

[Service]
ExecStart=/usr/local/bin/kube-controller-manager \
  --v=2 \
  --bind-address=0.0.0.0 \
  --root-ca-file=/etc/kubernetes/pki/ca.pem \
  --cluster-signing-cert-file=/etc/kubernetes/pki/ca.pem \
  --cluster-signing-key-file=/etc/kubernetes/pki/ca-key.pem \
  --service-account-private-key-file=/etc/kubernetes/pki/sa.key \
  --kubeconfig=/etc/kubernetes/controller-manager.kubeconfig \
  --leader-elect=true \
  --use-service-account-credentials=true \
  --node-monitor-grace-period=40s \
  --node-monitor-period=5s \
  --controllers=*,bootstrapsigner,tokencleaner \
  --allocate-node-cidrs=true \
  --service-cluster-ip-range=10.96.0.0/12 \
  --cluster-cidr=172.16.0.0/12 \
  --node-cidr-mask-size-ipv4=24 \
  --requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.pem

Restart=always
RestartSec=10s

[Install]
WantedBy=multi-user.target
EOF



systemctl daemon-reload
# 用于重新加载systemd管理的单位文件。当你新增或修改了某个单位文件（如.service文件、.socket文件等），需要运行该命令来刷新systemd对该文件的配置。

systemctl enable --now kube-controller-manager.service
# 启用并立即启动kube-controller-manager.service单元。kube-controller-manager.service是kube-controller-manager守护进程的systemd服务单元。

systemctl restart kube-controller-manager.service
# 重启kube-controller-manager.service单元，即重新启动etcd守护进程。

systemctl status kube-controller-manager.service
# kube-controller-manager.service单元的当前状态，包括运行状态、是否启用等信息


[root@k8s-master03 ssl]# curl -k https://192.168.1.101:10257/healthz
ok[root@k8s-master03 ssl]# 


配置kube-scheduler service---- 3台 master
cat > /usr/lib/systemd/system/kube-scheduler.service << EOF

[Unit]
Description=Kubernetes Scheduler
Documentation=https://github.com/kubernetes/kubernetes
After=network.target

[Service]
ExecStart=/usr/local/bin/kube-scheduler \\
      --v=2 \\
      --bind-address=0.0.0.0 \\
      --leader-elect=true \\
      --kubeconfig=/etc/kubernetes/scheduler.kubeconfig

Restart=always
RestartSec=10s

[Install]
WantedBy=multi-user.target

EOF


systemctl daemon-reload
# 用于重新加载systemd管理的单位文件。当你新增或修改了某个单位文件（如.service文件、.socket文件等），需要运行该命令来刷新systemd对该文件的配置。

systemctl enable --now kube-scheduler.service
# 启用并立即启动kube-scheduler.service单元。kube-scheduler.service是kube-scheduler守护进程的systemd服务单元。

systemctl restart kube-scheduler.service
# 重启kube-scheduler.service单元，即重新启动etcd守护进程。

systemctl status kube-scheduler.service


TLS Bootstrapping配置
在master01上配置

kubectl config set-cluster kubernetes \
  --certificate-authority=/etc/kubernetes/pki/ca.pem \
  --embed-certs=false \
  --server=https://192.168.1.106:6443 \
  --kubeconfig=/etc/kubernetes/bootstrap-kubelet.kubeconfig
  
  
  创建token 
echo "$(head -c 6 /dev/urandom | md5sum | head -c 6)"."$(head -c 16 /dev/urandom | md5sum | head -c 16)"

kubectl config set-credentials tls-bootstrap-token-user     \
--token=0c8d01.35e427d7d3ee67d0 \
--kubeconfig=/etc/kubernetes/bootstrap-kubelet.kubeconfig



[root@k8s-master01 etcd]# kubectl config set-cluster kubernetes \
>   --certificate-authority=/etc/kubernetes/pki/ca.pem \
>   --embed-certs=true \
>   --server=https://192.168.1.106:6443 \
>   --kubeconfig=/etc/kubernetes/bootstrap-kubelet.kubeconfig
Cluster "kubernetes" set.
[root@k8s-master01 etcd]# echo "$(head -c 6 /dev/urandom | md5sum | head -c 6)"."$(head -c 16 /dev/urandom | md5sum | head -c 16)"
0c8d01.35e427d7d3ee67d0
[root@k8s-master01 etcd]# kubectl config set-credentials tls-bootstrap-token-user     \
> --token=0c8d01.35e427d7d3ee67d0 \
> --kubeconfig=/etc/kubernetes/bootstrap-kubelet.kubeconfig
User "tls-bootstrap-token-user" set.
[root@k8s-master01 etcd]# 

kubectl config set-context tls-bootstrap-token-user@kubernetes     \
--cluster=kubernetes     \
--user=tls-bootstrap-token-user     \
--kubeconfig=/etc/kubernetes/bootstrap-kubelet.kubeconfig
# 这是一个使用 kubectl 命令设置上下文信息的命令示例。下面是对每个选项的详细解释：
# 
# config set-context tls-bootstrap-token-user@kubernetes：指定要设置的上下文名称为 "tls-bootstrap-token-user@kubernetes"，表示要修改名为 "tls-bootstrap-token-user@kubernetes" 的上下文配置。
# --cluster=kubernetes：指定上下文关联的集群名称为 "kubernetes"，表示使用名为 "kubernetes" 的集群配置。
# --user=tls-bootstrap-token-user：指定上下文关联的用户凭证名称为 "tls-bootstrap-token-user"，表示使用名为 "tls-bootstrap-token-user" 的用户凭证配置。
# --kubeconfig=/etc/kubernetes/bootstrap-kubelet.kubeconfig：指定 kubeconfig 文件的路径和名称，这里是 /etc/kubernetes/bootstrap-kubelet.kubeconfig。
# 通过执行此命令，你可以设置名为 "tls-bootstrap-token-user@kubernetes" 的上下文，并将其关联到名为 "kubernetes" 的集群配置和名为 "tls-bootstrap-token-user" 的用户凭证配置。这样，bootstrap-kubelet.kubeconfig 文件就包含了完整的上下文信息，可以用于指定与 Kubernetes 集群建立连接时要使用的集群和凭证。请确保路径和文件名与实际环境中的配置相匹配。


kubectl config use-context tls-bootstrap-token-user@kubernetes     \
--kubeconfig=/etc/kubernetes/bootstrap-kubelet.kubeconfig
# 这是一个使用 kubectl 命令设置当前上下文的命令示例。下面是对每个选项的详细解释：
# 
# config use-context tls-bootstrap-token-user@kubernetes：指定要使用的上下文名称为 "tls-bootstrap-token-user@kubernetes"，表示要将当前上下文切换为名为 "tls-bootstrap-token-user@kubernetes" 的上下文。
# --kubeconfig=/etc/kubernetes/bootstrap-kubelet.kubeconfig：指定 kubeconfig 文件的路径和名称，这里是 /etc/kubernetes/bootstrap-kubelet.kubeconfig。
# 通过执行此命令，你可以将当前上下文设置为名为 "tls-bootstrap-token-user@kubernetes" 的上下文。这样，当你执行其他 kubectl 命令时，它们将使用该上下文与 Kubernetes 集群进行交互。请确保路径和文件名与实际环境中的配置相匹配。



# token的位置在bootstrap.secret.yaml，如果修改的话到这个文件修改   操作了 这个 就是admin 
mkdir -p /root/.kube ; cp /etc/kubernetes/admin.kubeconfig /root/.kube/config




[root@k8s-master01 etcd]# kubectl config set-context tls-bootstrap-token-user@kubernetes     \
> --cluster=kubernetes     \
> --user=tls-bootstrap-token-user     \
> --kubeconfig=/etc/kubernetes/bootstrap-kubelet.kubeconfig
Context "tls-bootstrap-token-user@kubernetes" created.
[root@k8s-master01 etcd]# kubectl config use-context tls-bootstrap-token-user@kubernetes     \
> --kubeconfig=/etc/kubernetes/bootstrap-kubelet.kubeconfig
Switched to context "tls-bootstrap-token-user@kubernetes".
[root@k8s-master01 etcd]# 



查看集群状态，没问题的话继续后续操作

export ETCDCTL_API=3
etcdctl --endpoints="192.168.1.103:2379,192.168.1.102:2379,192.168.1.101:2379" --cacert=/etc/kubernetes/pki/etcd/etcd-ca.pem --cert=/etc/kubernetes/pki/etcd/etcd.pem --key=/etc/kubernetes/pki/etcd/etcd-key.pem  endpoint status --write-out=table

[root@k8s-master01 etcd]# kubectl get cs
Warning: v1 ComponentStatus is deprecated in v1.19+
NAME                 STATUS    MESSAGE   ERROR
scheduler            Healthy   ok        
controller-manager   Healthy   ok        
etcd-0               Healthy   ok   




cat > bootstrap.secret.yaml << EOF
apiVersion: v1
kind: Secret
metadata:
  name: bootstrap-token-0c8d01
  namespace: kube-system
type: bootstrap.kubernetes.io/token
stringData:
  description: "The default bootstrap token generated by 'kubelet '."
  token-id: 0c8d01
  token-secret: 35e427d7d3ee67d0
  usage-bootstrap-authentication: "true"
  usage-bootstrap-signing: "true"
  auth-extra-groups:  system:bootstrappers:default-node-token,system:bootstrappers:worker,system:bootstrappers:ingress

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: kubelet-bootstrap
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:node-bootstrapper
subjects:
- apiGroup: rbac.authorization.k8s.io
  kind: Group
  name: system:bootstrappers:default-node-token
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: node-autoapprove-bootstrap
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:certificates.k8s.io:certificatesigningrequests:nodeclient
subjects:
- apiGroup: rbac.authorization.k8s.io
  kind: Group
  name: system:bootstrappers:default-node-token
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: node-autoapprove-certificate-rotation
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:certificates.k8s.io:certificatesigningrequests:selfnodeclient
subjects:
- apiGroup: rbac.authorization.k8s.io
  kind: Group
  name: system:nodes
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  annotations:
    rbac.authorization.kubernetes.io/autoupdate: "true"
  labels:
    kubernetes.io/bootstrapping: rbac-defaults
  name: system:kube-apiserver-to-kubelet
rules:
  - apiGroups:
      - ""
    resources:
      - nodes/proxy
      - nodes/stats
      - nodes/log
      - nodes/spec
      - nodes/metrics
    verbs:
      - "*"
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: system:kube-apiserver
  namespace: ""
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:kube-apiserver-to-kubelet
subjects:
  - apiGroup: rbac.authorization.k8s.io
    kind: User
    name: kube-apiserver
EOF

# 切记执行，别忘记！！！
kubectl create -f bootstrap.secret.yaml


[root@k8s-master01 etcd]# kubectl create -f bootstrap.secret.yaml
secret/bootstrap-token-106524 created
clusterrolebinding.rbac.authorization.k8s.io/kubelet-bootstrap created
clusterrolebinding.rbac.authorization.k8s.io/node-autoapprove-bootstrap created
clusterrolebinding.rbac.authorization.k8s.io/node-autoapprove-certificate-rotation created
clusterrole.rbac.authorization.k8s.io/system:kube-apiserver-to-kubelet created
clusterrolebinding.rbac.authorization.k8s.io/system:kube-apiserver created
 
 
在master01上将证书复制到node节点
cd /etc/kubernetes/

for NODE in k8s-master02 k8s-master03 k8s-node01 k8s-node02; do ssh $NODE mkdir -p /etc/kubernetes/pki; for FILE in pki/ca.pem pki/ca-key.pem pki/front-proxy-ca.pem bootstrap-kubelet.kubeconfig kube-proxy.kubeconfig; do scp /etc/kubernetes/$FILE $NODE:/etc/kubernetes/${FILE}; done; done


使用Containerd作为Runtime

mkdir -p /var/lib/kubelet /var/log/kubernetes /etc/systemd/system/kubelet.service.d /etc/kubernetes/manifests/

# 所有k8s节点配置kubelet service
cat > /usr/lib/systemd/system/kubelet.service << EOF

[Unit]
Description=Kubernetes Kubelet
Documentation=https://github.com/kubernetes/kubernetes
After=network-online.target firewalld.service containerd.service
Wants=network-online.target
Requires=containerd.service

[Service]
ExecStart=/usr/local/bin/kubelet \\
    --bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.kubeconfig  \\
    --kubeconfig=/etc/kubernetes/kubelet.kubeconfig \\
    --config=/etc/kubernetes/kubelet-conf.yml \\
    --container-runtime-endpoint=unix:///run/containerd/containerd.sock  
  

[Install]
WantedBy=multi-user.target
EOF
 # --node-labels=node.kubernetes.io/node= 此时我不打
systemctl stop kubelet



所有k8s节点创建kubelet的配置文件

cat > /etc/kubernetes/kubelet-conf.yml <<EOF
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
address: 0.0.0.0
port: 10250
readOnlyPort: 10255
authentication:
  anonymous:
    enabled: false
  webhook:
    cacheTTL: 2m0s
    enabled: true
  x509:
    clientCAFile: /etc/kubernetes/pki/ca.pem
authorization:
  mode: Webhook
  webhook:
    cacheAuthorizedTTL: 5m0s
    cacheUnauthorizedTTL: 30s
cgroupDriver: systemd
cgroupsPerQOS: true
clusterDNS:
- 10.96.0.10
clusterDomain: cluster.local
containerLogMaxFiles: 5
containerLogMaxSize: 10Mi
contentType: application/vnd.kubernetes.protobuf
cpuCFSQuota: true
cpuManagerPolicy: none
cpuManagerReconcilePeriod: 10s
enableControllerAttachDetach: true
enableDebuggingHandlers: true
enforceNodeAllocatable:
- pods
eventBurst: 10
eventRecordQPS: 5
evictionHard:
  imagefs.available: 15%
  memory.available: 100Mi
  nodefs.available: 10%
  nodefs.inodesFree: 5%
evictionPressureTransitionPeriod: 5m0s
failSwapOn: true
fileCheckFrequency: 20s
hairpinMode: promiscuous-bridge
healthzBindAddress: 127.0.0.1
healthzPort: 10248
httpCheckFrequency: 20s
imageGCHighThresholdPercent: 85
imageGCLowThresholdPercent: 80
imageMinimumGCAge: 2m0s
iptablesDropBit: 15
iptablesMasqueradeBit: 14
kubeAPIBurst: 10
kubeAPIQPS: 5
makeIPTablesUtilChains: true
maxOpenFiles: 1000000
maxPods: 110
nodeStatusUpdateFrequency: 10s
oomScoreAdj: -999
podPidsLimit: -1
registryBurst: 10
registryPullQPS: 5
resolvConf: /etc/resolv.conf
rotateCertificates: true
runtimeRequestTimeout: 2m0s
serializeImagePulls: true
staticPodPath: /etc/kubernetes/manifests
streamingConnectionIdleTimeout: 4h0m0s
syncFrequency: 1m0s
volumeStatsAggPeriod: 1m0s
EOF


启动kubelet

systemctl daemon-reload
# 用于重新加载systemd管理的单位文件。当你新增或修改了某个单位文件（如.service文件、.socket文件等），需要运行该命令来刷新systemd对该文件的配置。

systemctl enable --now kubelet.service
# 启用并立即启动kubelet.service单元。kubelet.service是kubelet守护进程的systemd服务单元。

systemctl restart kubelet.service
# 重启kubelet.service单元，即重新启动kubelet守护进程。

systemctl status kubelet.service

[root@k8s-master01 pki]# kubectl  get node
NAME           STATUS     ROLES    AGE     VERSION
k8s-master01   NotReady   <none>   6h55m   v1.34.1
k8s-master02   NotReady   <none>   6h51m   v1.34.1
k8s-master03   NotReady   <none>   6h51m   v1.34.1
k8s-node01     NotReady   <none>   6h51m   v1.34.1
k8s-node02     NotReady   <none>   6h51m   v1.34.1


**所有k8s节点添加kube-proxy的service文件**


cat >  /usr/lib/systemd/system/kube-proxy.service << EOF
[Unit]
Description=Kubernetes Kube Proxy
Documentation=https://github.com/kubernetes/kubernetes
After=network.target

[Service]
ExecStart=/usr/local/bin/kube-proxy \\
  --config=/etc/kubernetes/kube-proxy.yaml \\
  --cluster-cidr=172.16.0.0/12 \\
  --v=2
Restart=always
RestartSec=10s

[Install]
WantedBy=multi-user.target

EOF

# 这是一个 systemd 服务单元文件的示例，用于配置 Kubernetes Kube Proxy 服务。下面是对其中一些字段的详细解释：
# 
# [Unit]
# 
# Description: 描述了该服务单元的用途，这里是 Kubernetes Kube Proxy。
# Documentation: 指定了该服务单元的文档地址，即 https://github.com/kubernetes/kubernetes。
# After: 指定该服务单元应在 network.target（网络目标）之后启动。
# [Service]
# 
# ExecStart: 指定了启动 Kube Proxy 服务的命令。通过 /usr/local/bin/kube-proxy 命令启动，并指定了配置文件的路径为 /etc/kubernetes/kube-proxy.yaml，同时指定了日志级别为 2。
# Restart: 配置了服务在失败或退出后自动重启。
# RestartSec: 配置了重启间隔，这里是每次重启之间的等待时间为 10 秒。
# [Install]
# 
# WantedBy: 指定了该服务单元的安装目标为 multi-user.target（多用户目标），表示该服务将在多用户模式下启动。
# 通过配置这些字段，你可以启动和管理 Kubernetes Kube Proxy 服务。请注意，你需要根据实际情况修改 ExecStart 中的路径和文件名，确保与你的环境一致。另外，可以根据需求修改其他字段的值，以满足你的特定要求。


所有k8s节点添加kube-proxy的配置

cat > /etc/kubernetes/kube-proxy.yaml << EOF
apiVersion: kubeproxy.config.k8s.io/v1alpha1
bindAddress: 0.0.0.0
clientConnection:
  acceptContentTypes: ""
  burst: 10
  contentType: application/vnd.kubernetes.protobuf
  kubeconfig: /etc/kubernetes/kube-proxy.kubeconfig
  qps: 5
clusterCIDR: 172.16.0.0/12
configSyncPeriod: 15m0s
conntrack:
  max: null
  maxPerCore: 32768
  min: 131072
  tcpCloseWaitTimeout: 1h0m0s
  tcpEstablishedTimeout: 24h0m0s
enableProfiling: false
healthzBindAddress: 0.0.0.0:10256
hostnameOverride: ""
iptables:
  masqueradeAll: false
  masqueradeBit: 14
  minSyncPeriod: 0s
  syncPeriod: 30s
ipvs:
  masqueradeAll: true
  minSyncPeriod: 5s
  scheduler: "rr"
  syncPeriod: 30s
kind: KubeProxyConfiguration
metricsBindAddress: 127.0.0.1:10249
mode: "ipvs"
nodePortAddresses: null
oomScoreAdj: -999
portRange: ""
udpIdleTimeout: 250ms
EOF

# 这是一个Kubernetes的kube-proxy组件配置文件示例。以下是每个配置项的详细解释：
# 1. apiVersion: kubeproxy.config.k8s.io/v1alpha1
#    - 指定该配置文件的API版本。
# 2. bindAddress: 0.0.0.0
#    - 指定kube-proxy使用的监听地址。0.0.0.0表示监听所有网络接口。
# 3. clientConnection:
#    - 客户端连接配置项。
#    a. acceptContentTypes: ""
#       - 指定接受的内容类型。
#    b. burst: 10
#       - 客户端请求超出qps设置时的最大突发请求数。
#    c. contentType: application/vnd.kubernetes.protobuf
#       - 指定客户端请求的内容类型。
#    d. kubeconfig: /etc/kubernetes/kube-proxy.kubeconfig
#       - kube-proxy使用的kubeconfig文件路径。
#    e. qps: 5
#       - 每秒向API服务器发送的请求数量。
# 4. clusterCIDR: 172.16.0.0/12,fc00:2222::/112
#    - 指定集群使用的CIDR范围，用于自动分配Pod IP。
# 5. configSyncPeriod: 15m0s
#    - 指定kube-proxy配置同步到节点的频率。
# 6. conntrack:
#    - 连接跟踪设置。
#    a. max: null
#       - 指定连接跟踪的最大值。
#    b. maxPerCore: 32768
#       - 指定每个核心的最大连接跟踪数.
#    c. min: 131072
#       - 指定最小的连接跟踪数。
#    d. tcpCloseWaitTimeout: 1h0m0s
#       - 指定处于CLOSE_WAIT状态的TCP连接的超时时间。
#    e. tcpEstablishedTimeout: 24h0m0s
#       - 指定已建立的TCP连接的超时时间。
# 7. enableProfiling: false
#    - 是否启用性能分析。
# 8. healthzBindAddress: 0.0.0.0:10256
#    - 指定健康检查监听地址和端口。
# 9. hostnameOverride: ""
#    - 指定覆盖默认主机名的值。
# 10. iptables:
#     - iptables设置。
#     a. masqueradeAll: false
#        - 是否对所有流量使用IP伪装。
#     b. masqueradeBit: 14
#        - 指定伪装的Bit标记。
#     c. minSyncPeriod: 0s
#        - 指定同步iptables规则的最小间隔。
#     d. syncPeriod: 30s
#        - 指定同步iptables规则的时间间隔。
# 11. ipvs:
#     - ipvs设置。
#     a. masqueradeAll: true
#        - 是否对所有流量使用IP伪装。
#     b. minSyncPeriod: 5s
#        - 指定同步ipvs规则的最小间隔。
#     c. scheduler: "rr"
#        - 指定ipvs默认使用的调度算法。
#     d. syncPeriod: 30s
#        - 指定同步ipvs规则的时间间隔。
# 12. kind: KubeProxyConfiguration
#     - 指定该配置文件的类型。
# 13. metricsBindAddress: 127.0.0.1:10249
#     - 指定指标绑定的地址和端口。
# 14. mode: "ipvs"
#     - 指定kube-proxy的模式。这里指定为ipvs，使用IPVS代理模式。
# 15. nodePortAddresses: null
#     - 指定可用于NodePort的网络地址。
# 16. oomScoreAdj: -999
#     - 指定kube-proxy的OOM优先级。
# 17. portRange: ""
#     - 指定可用于服务端口范围。
# 18. udpIdleTimeout: 250ms
#     - 指定UDP连接的空闲超时时间。

# 同步 kube-proxy.pem
scp /etc/kubernetes/pki/kube-proxy.pem root@192.168.1.104:/etc/kubernetes/pki/
scp /etc/kubernetes/pki/kube-proxy-key.pem root@192.168.1.104:/etc/kubernetes/pki/

scp /etc/kubernetes/pki/kube-proxy.pem root@192.168.1.105:/etc/kubernetes/pki/
scp /etc/kubernetes/pki/kube-proxy-key.pem root@192.168.1.105:/etc/kubernetes/pki/
node 节点执行
chmod 644 /etc/kubernetes/pki/kube-proxy.pem
chmod 600 /etc/kubernetes/pki/kube-proxy-key.pem


 systemctl daemon-reload

systemctl enable --now kube-proxy.service


systemctl restart kube-proxy.service


systemctl status kube-proxy.service



更改calico网段
master01 执行
# 安装operator。 
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.30.3/manifests/tigera-operator.yaml


# 下载配置文件
curl https://raw.githubusercontent.com/projectcalico/calico/v3.30.3/manifests/custom-resources.yaml -O


# 修改地址池
vim custom-resources.yaml
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  registry: quay.io
  calicoNetwork:
    ipPools:
    - name: ipv4-ippool
      cidr: 172.16.0.0/12
      blockSize: 26
      encapsulation: IPIP
      natOutgoing: Enabled
      nodeSelector: all()
    nodeAddressAutodetectionV4:
      interface: "eth.*|en.*"



# 执行安装
kubectl create -f custom-resources.yaml

crictl pull quay.io/tigera/operator:v1.38.6


# 安装客户端
curl -L https://github.com/projectcalico/calico/releases/download/v3.30.3/calicoctl-linux-arm64 -o /usr/local/bin/calicoctl


# 给客户端添加执行权限
chmod +x /usr/local/bin/calicoctl


# 查看集群节点
./calicoctl get nodes
# 查看集群节点状态
./calicoctl node status
#查看地址池
./calicoctl get ipPool
./calicoctl get ipPool -o yaml


[root@k8s-master01 bin]# ./calico get nodes
-bash: ./calico: No such file or directory
[root@k8s-master01 bin]# ./calicoctl get nodes
NAME           
k8s-master01   
k8s-master02   
k8s-master03   
k8s-node01     
k8s-node02     

[root@k8s-master01 bin]# ./calicoctl node status
Calico process is running.

IPv4 BGP status
+---------------+-------------------+-------+----------+-------------+
| PEER ADDRESS  |     PEER TYPE     | STATE |  SINCE   |    INFO     |
+---------------+-------------------+-------+----------+-------------+
| 192.168.1.102 | node-to-node mesh | up    | 03:00:16 | Established |
| 192.168.1.103 | node-to-node mesh | up    | 03:00:16 | Established |
| 192.168.1.104 | node-to-node mesh | up    | 03:00:15 | Established |
| 192.168.1.105 | node-to-node mesh | up    | 03:00:15 | Established |
+---------------+-------------------+-------+----------+-------------+

IPv6 BGP status
No IPv6 peers found.

[root@k8s-master01 bin]# ./calicoctl get ipPool
NAME                  CIDR            SELECTOR   
default-ipv4-ippool   172.16.0.0/12   all()     

# Calico 核心镜像
crictl pull quay.io/calico/node:v3.30.3
crictl pull quay.io/calico/kube-controllers:v3.30.3
crictl pull quay.io/calico/typha:v3.30.3
crictl pull quay.io/calico/csi:v3.30.3

# Tigera operator
crictl pull quay.io/tigera/operator:v1.38.6

# Pause 镜像
crictl pull registry.aliyuncs.com/google_containers/pause:3.9
crictl pull docker.io/calico/pod2daemon-flexvol:v3.30.3
  
[root@k8s-master01 calico]# kubectl describe daemonset calico-node -n calico-system | grep Image
    Image:           quay.io/calico/pod2daemon-flexvol:v3.30.3
    Image:           quay.io/calico/cni:v3.30.3
    Image:           quay.io/calico/node:v3.30.3
[root@k8s-master01 /]# kubectl get pod -A
NAMESPACE          NAME                                       READY   STATUS    RESTARTS       AGE
calico-apiserver   calico-apiserver-79f895dbc5-2pxg2          1/1     Running   0              92m
calico-apiserver   calico-apiserver-79f895dbc5-clfk4          1/1     Running   0              93m
calico-system      calico-kube-controllers-795dd54fcf-dlkgb   1/1     Running   0              92m
calico-system      calico-node-48jql                          1/1     Running   0              92m
calico-system      calico-node-4wh8j                          1/1     Running   0              92m
calico-system      calico-node-k65xh                          1/1     Running   0              92m
calico-system      calico-node-nj9ml                          1/1     Running   0              92m
calico-system      calico-node-tjbtf                          1/1     Running   0              92m
calico-system      calico-typha-569dddb756-9kkk6              1/1     Running   0              92m
calico-system      calico-typha-569dddb756-bbv66              1/1     Running   0              92m
calico-system      calico-typha-569dddb756-gsl8s              1/1     Running   0              92m
calico-system      csi-node-driver-5wjmq                      2/2     Running   0              92m
calico-system      csi-node-driver-dr9sn                      2/2     Running   0              92m
calico-system      csi-node-driver-h2clx                      2/2     Running   0              92m
calico-system      csi-node-driver-j976z                      2/2     Running   0              92m
calico-system      csi-node-driver-rnbfn                      2/2     Running   0              92m
calico-system      goldmane-677c59849f-6ccqm                  1/1     Running   0              90m
calico-system      whisker-5985d9c7d4-fxqt9                   2/2     Running   0              90m
default            test-pod                                   1/1     Running   0              41m
tigera-operator    tigera-operator-db78d5bd4-zqkg2            1/1     Running   3 (122m ago)   3h16m



验证dns   
[root@k8s-master01 calico]# kubectl run test-pod \
>   --image=quay.io/prometheus/busybox \
>   --restart=Never \
>   -- sleep 3600
pod/test-pod created

[root@k8s-master01 calico]# kubectl get pod test-pod -o wide
NAME       READY   STATUS    RESTARTS   AGE   IP              NODE         NOMINATED NODE   READINESS GATES
test-pod   1/1     Running   0          24s   172.27.14.198   k8s-node02   <none>           <none>

[root@k8s-master01 calico]# kubectl exec -it test-pod -- ping 172.27.14.198
PING 172.27.14.198 (172.27.14.198): 56 data bytes
64 bytes from 172.27.14.198: seq=0 ttl=64 time=0.046 ms
64 bytes from 172.27.14.198: seq=1 ttl=64 time=0.085 ms
64 bytes from 172.27.14.198: seq=2 ttl=64 time=0.056 ms


[root@k8s-master03 pki]# kubectl exec -it test-pod -- ping 172.27.14.198
PING 172.27.14.198 (172.27.14.198): 56 data bytes
64 bytes from 172.27.14.198: seq=0 ttl=64 time=0.035 ms
64 bytes from 172.27.14.198: seq=1 ttl=64 time=0.061 ms
64 bytes from 172.27.14.198: seq=2 ttl=64 time=0.068 ms







安装CoreDNS
只在master01操作
wget https://get.helm.sh/helm-v3.14.4-linux-arm64.tar.gz
tar -zxvf helm-v3.14.4-linux-arm64.tar.gz
mv linux-arm64/helm /usr/local/bin/helm
chmod +x /usr/local/bin/helm


helm repo add coredns https://coredns.github.io/helm
helm repo update
helm pull coredns/coredns --version 1.45.2

[root@k8s-master01 coredns]# helm repo update
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "coredns" chart repository
Update Complete. ⎈Happy Helming!⎈
[root@k8s-master01 coredns]# helm pull coredns/coredns --version 1.45.2
[root@k8s-master01 coredns]# ls -al 
total 20
drwxr-xr-x 2 root root    32 Feb  2 13:01 .
drwxr-xr-x 6 root root   319 Feb  2 12:50 ..
-rw-r--r-- 1 root root 20092 Feb  2 13:01 coredns-1.45.2.tgz
[root@k8s-master01 coredns]# pwd 
/etc/kubernetes/coredns
[root@k8s-master01 coredns]# ls -al
total 88
drwxr-xr-x 4 root root   135 Feb  2 13:09 .
drwxr-xr-x 6 root root   319 Feb  2 12:50 ..
-rw-r--r-- 1 root root   348 Jan 23 15:57 .helmignore
-rw-r--r-- 1 root root   547 Jan 23 15:57 Chart.yaml
-rw-r--r-- 1 root root 35152 Jan 23 15:57 README.md
-rw-r--r-- 1 root root 20092 Feb  2 13:01 coredns-1.45.2.tgz
drwxr-xr-x 2 root root  4096 Feb  2 13:03 templates
drwxr-xr-x 2 root root  4096 Feb  2 13:03 tests
-rw-r--r-- 1 root root 13207 Jan 23 15:57 values.yaml

修改 valuse.yaml clusterIP
[root@k8s-master01 coredns]# cat values.yaml | grep clusterIP:
  clusterIP: "10.96.0.10"
# 修改为国内源
sed -i "s#registry.k8s.io/#k8s.m.daocloud.io/#g" values.yaml



[root@k8s-master01 coredns]# kubectl run dns-test --rm -it --restart=Never --image=busybox:1.36 -- sh
All commands and output from this session will be recorded in container logs, including credentials and sensitive information passed through the command prompt.
If you don't see a command prompt, try pressing enter.
/ # 
/ # nslookup kubernetes.default.svc.cluster.local
Server:		10.96.0.10
Address:	10.96.0.10:53


Name:	kubernetes.default.svc.cluster.local
Address: 10.96.0.1



以下步骤只在master01操作

wget https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml -O metrics-server.yaml 
安装Metrics-server
# 修改配置
vim metrics-server.yaml 

---
# 1
    - args:
        - --cert-dir=/tmp
        - --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname
        - --kubelet-use-node-status-port
        - --metric-resolution=15s
        - --secure-port=10250
        - --kubelet-insecure-tls
        - --requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.pem
        - --requestheader-username-headers=X-Remote-User
        - --requestheader-group-headers=X-Remote-Group
        - --requestheader-extra-headers-prefix=X-Remote-Extra-  
        image: registry.aliyuncs.com/google_containers/metrics-server:v0.8.1

# 2
        volumeMounts:
        - mountPath: /tmp
          name: tmp-dir
        - name: ca-ssl
          mountPath: /etc/kubernetes/pki

# 3
      volumes:
      - emptyDir: {}
        name: tmp-dir
      - name: ca-ssl
        hostPath:
          path: /etc/kubernetes/pki
---

--------------
如果部署失败操作：
kubectl delete deployment metrics-server -n kube-system
kubectl delete service metrics-server -n kube-system
kubectl apply -f metrics-server.yaml 

--------------

# 执行部署
kubectl apply -f metrics-server.yaml 

[root@k8s-master01 metrics]# kubectl  top node
NAME           CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)   
k8s-master01   96m          4%       2609Mi          38%         
k8s-master02   70m          3%       2086Mi          31%         
k8s-master03   70m          3%       2187Mi          32%         
k8s-node01     37m          1%       1161Mi          17%         
k8s-node02     27m          1%       1148Mi          17%    


集群验证
cat<<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: busybox
  namespace: default
spec:
  containers:
  - name: busybox
    image: docker.io/library/busybox:1.28
    command:
      - sleep
      - "3600"
    imagePullPolicy: IfNotPresent
  restartPolicy: Always
EOF


[root@k8s-master01 colin]# cat<<EOF | kubectl apply -f -
> apiVersion: v1
> kind: Pod
> metadata:
>   name: busybox
>   namespace: default
> spec:
>   containers:
>   - name: busybox
>     image: docker.io/library/busybox:1.28
>     command:
>       - sleep
>       - "3600"
>     imagePullPolicy: IfNotPresent
>   restartPolicy: Always
> EOF
pod/busybox created
[root@k8s-master01 colin]# kubectl  get pod
NAME       READY   STATUS      RESTARTS   AGE
busybox    1/1     Running     0          17s
test-pod   0/1     Completed   0          11h

用pod解析默认命名空间中的kubernetes
[root@k8s-master01 colin]# kubectl get svc
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   25h
[root@k8s-master01 colin]# kubectl exec  busybox -n default -- nslookup kubernetes
Server:    10.96.0.10
Address 1: 10.96.0.10 coredns.kube-system.svc.cluster.local

Name:      kubernetes
Address 1: 10.96.0.1 kubernetes.default.svc.cluster.local


测试跨命名空间是否可以解析
[root@k8s-master01 colin]#  kubectl  get pod -A
NAMESPACE          NAME                                       READY   STATUS      RESTARTS      AGE
calico-apiserver   calico-apiserver-79f895dbc5-2pxg2          1/1     Running     0             12h
calico-apiserver   calico-apiserver-79f895dbc5-clfk4          1/1     Running     0             12h
calico-system      calico-kube-controllers-795dd54fcf-dlkgb   1/1     Running     0             12h
calico-system      calico-node-48jql                          1/1     Running     0             12h
calico-system      calico-node-4wh8j                          1/1     Running     0             12h
calico-system      calico-node-k65xh                          1/1     Running     0             12h
calico-system      calico-node-nj9ml                          1/1     Running     0             12h
calico-system      calico-node-tjbtf                          1/1     Running     0             12h
calico-system      calico-typha-569dddb756-9kkk6              1/1     Running     0             12h
calico-system      calico-typha-569dddb756-bbv66              1/1     Running     0             12h
calico-system      calico-typha-569dddb756-gsl8s              1/1     Running     0             12h
calico-system      csi-node-driver-5wjmq                      2/2     Running     0             12h
calico-system      csi-node-driver-dr9sn                      2/2     Running     0             12h
calico-system      csi-node-driver-h2clx                      2/2     Running     0             12h
calico-system      csi-node-driver-j976z                      2/2     Running     0             12h
calico-system      csi-node-driver-rnbfn                      2/2     Running     0             12h
calico-system      goldmane-677c59849f-6ccqm                  1/1     Running     0             12h
calico-system      whisker-5985d9c7d4-fxqt9                   2/2     Running     0             12h
default            busybox                                    1/1     Running     0             14m
default            test-pod                                   0/1     Completed   0             11h
kube-system        coredns-7cb8b588b4-rvzc9                   1/1     Running     0             10h
kube-system        metrics-server-7f9f7588c8-67s5b            1/1     Running     0             21m
tigera-operator    tigera-operator-db78d5bd4-zqkg2            1/1     Running     4 (85m ago)   14h

[root@k8s-master01 colin]# kubectl  get svc -A
NAMESPACE          NAME                              TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)         AGE
calico-apiserver   calico-api                        ClusterIP   10.105.222.46   <none>        443/TCP         14h
calico-system      calico-kube-controllers-metrics   ClusterIP   None            <none>        9094/TCP        12h
calico-system      calico-typha                      ClusterIP   10.99.64.109    <none>        5473/TCP        14h
calico-system      goldmane                          ClusterIP   10.109.149.3    <none>        7443/TCP        12h
calico-system      whisker                           ClusterIP   10.102.35.7     <none>        8081/TCP        12h
default            kubernetes                        ClusterIP   10.96.0.1       <none>        443/TCP         25h
kube-system        coredns                           ClusterIP   10.96.0.10      <none>        53/UDP,53/TCP   10h
kube-system        metrics-server                    ClusterIP   10.106.182.42   <none>        443/TCP         17m
[root@k8s-master01 colin]# kubectl exec  busybox -n default -- nslookup coredns.kube-system
Server:    10.96.0.10
Address 1: 10.96.0.10 coredns.kube-system.svc.cluster.local

Name:      coredns.kube-system
Address 1: 10.96.0.10 coredns.kube-system.svc.cluster.local



每个节点都必须要能访问Kubernetes的kubernetes svc 443和kube-dns的service 53

[root@k8s-master01 colin]# telnet 10.96.0.1 443
Trying 10.96.0.1...
Connected to 10.96.0.1.
Escape character is '^]'.
Connection closed by foreign host.
[root@k8s-master01 colin]# telnet 10.96.0.10 53
Trying 10.96.0.10...
Connected to 10.96.0.10.
Escape character is '^]'.
Connection closed by foreign host.
[root@k8s-master01 colin]# curl 10.96.0.10:53
curl: (52) Empty reply from server
[root@k8s-master01 colin]# 


Pod和Pod之前要能通

[root@k8s-master01 colin]# kubectl get pods --all-namespaces -o wide
NAMESPACE          NAME                                       READY   STATUS      RESTARTS       AGE   IP               NODE           NOMINATED NODE   READINESS GATES
calico-apiserver   calico-apiserver-79f895dbc5-2pxg2          1/1     Running     0              12h   172.17.125.3     k8s-node01     <none>           <none>
calico-apiserver   calico-apiserver-79f895dbc5-clfk4          1/1     Running     0              12h   172.25.244.197   k8s-master01   <none>           <none>
calico-system      calico-kube-controllers-795dd54fcf-dlkgb   1/1     Running     0              12h   172.25.92.66     k8s-master02   <none>           <none>
calico-system      calico-node-48jql                          1/1     Running     0              12h   192.168.1.103    k8s-master03   <none>           <none>
calico-system      calico-node-4wh8j                          1/1     Running     0              12h   192.168.1.105    k8s-node02     <none>           <none>
calico-system      calico-node-k65xh                          1/1     Running     0              12h   192.168.1.101    k8s-master01   <none>           <none>
calico-system      calico-node-nj9ml                          1/1     Running     0              12h   192.168.1.104    k8s-node01     <none>           <none>
calico-system      calico-node-tjbtf                          1/1     Running     0              12h   192.168.1.102    k8s-master02   <none>           <none>
calico-system      calico-typha-569dddb756-9kkk6              1/1     Running     0              12h   192.168.1.105    k8s-node02     <none>           <none>
calico-system      calico-typha-569dddb756-bbv66              1/1     Running     0              12h   192.168.1.101    k8s-master01   <none>           <none>
calico-system      calico-typha-569dddb756-gsl8s              1/1     Running     0              12h   192.168.1.102    k8s-master02   <none>           <none>
calico-system      csi-node-driver-5wjmq                      2/2     Running     0              12h   172.18.195.2     k8s-master03   <none>           <none>
calico-system      csi-node-driver-dr9sn                      2/2     Running     0              12h   172.25.244.200   k8s-master01   <none>           <none>
calico-system      csi-node-driver-h2clx                      2/2     Running     0              12h   172.25.92.67     k8s-master02   <none>           <none>
calico-system      csi-node-driver-j976z                      2/2     Running     0              12h   172.27.14.196    k8s-node02     <none>           <none>
calico-system      csi-node-driver-rnbfn                      2/2     Running     0              12h   172.17.125.2     k8s-node01     <none>           <none>
calico-system      goldmane-677c59849f-6ccqm                  1/1     Running     0              12h   172.18.195.4     k8s-master03   <none>           <none>
calico-system      whisker-5985d9c7d4-fxqt9                   2/2     Running     0              12h   172.17.125.4     k8s-node01     <none>           <none>
default            busybox                                    1/1     Running     0              28m   172.27.14.203    k8s-node02     <none>           <none>
default            test-pod                                   0/1     Completed   0              11h   <none>           k8s-node02     <none>           <none>
kube-system        coredns-7cb8b588b4-rvzc9                   1/1     Running     0              10h   172.27.14.199    k8s-node02     <none>           <none>
kube-system        metrics-server-7f9f7588c8-67s5b            1/1     Running     0              36m   172.25.244.205   k8s-master01   <none>           <none>
tigera-operator    tigera-operator-db78d5bd4-zqkg2            1/1     Running     4 (100m ago)   14h   192.168.1.103    k8s-master03   <none>           <none>
[root@k8s-master01 colin]# kubectl exec -ti busybox -- sh
/ # ping 192.168.1.105
PING 192.168.1.105 (192.168.1.105): 56 data bytes
64 bytes from 192.168.1.105: seq=0 ttl=64 time=0.175 ms
64 bytes from 192.168.1.105: seq=1 ttl=64 time=0.125 ms
64 bytes from 192.168.1.105: seq=2 ttl=64 time=0.126 ms
^C
--- 192.168.1.105 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max = 0.125/0.142/0.175 ms
/ # ping 192.168.1.106
PING 192.168.1.106 (192.168.1.106): 56 data bytes
64 bytes from 192.168.1.106: seq=0 ttl=63 time=0.293 ms
64 bytes from 192.168.1.106: seq=1 ttl=63 time=0.307 ms
64 bytes from 192.168.1.106: seq=2 ttl=63 time=0.506 ms
^C
--- 192.168.1.106 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max = 0.293/0.368/0.506 ms
/ # ping 192.168.1.104
PING 192.168.1.104 (192.168.1.104): 56 data bytes
64 bytes from 192.168.1.104: seq=0 ttl=63 time=0.607 ms
64 bytes from 192.168.1.104: seq=1 ttl=63 time=0.399 ms
64 bytes from 192.168.1.104: seq=2 ttl=63 time=0.411 ms
64 bytes from 192.168.1.104: seq=3 ttl=63 time=0.439 ms
^C
--- 192.168.1.104 ping statistics ---
4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max = 0.399/0.464/0.607 ms
/ # ping 192.168.1.1043
ping: bad address '192.168.1.1043'
/ # ping 192.168.1.103
PING 192.168.1.103 (192.168.1.103): 56 data bytes
64 bytes from 192.168.1.103: seq=0 ttl=63 time=0.404 ms
64 bytes from 192.168.1.103: seq=1 ttl=63 time=0.408 ms
^C
--- 192.168.1.103 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss

为所有 Master 节点添加标准污点（保证master 只能有系统pod 而不能有业务pod）
kubectl taint node k8s-master01 node-role.kubernetes.io/control-plane:NoSchedule
kubectl taint node k8s-master02 node-role.kubernetes.io/control-plane:NoSchedule
kubectl taint node k8s-master03 node-role.kubernetes.io/control-plane:NoSchedule

curl -o kubernetes-dashboard.yaml \
  https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml
kubectl apply -f kubernetes-dashboard.yaml

kubectl -n kubernetes-dashboard edit svc kubernetes-dashboard
找到 type: ClusterIP
改成 type: NodePort



[root@k8s-master01 kubernetes]# kubectl get svc -n kubernetes-dashboard
NAME                        TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
dashboard-metrics-scraper   ClusterIP   10.106.164.38   <none>        8000/TCP   2m5s
kubernetes-dashboard        ClusterIP   10.111.239.96   <none>        443/TCP    2m6s~~~~
[root@k8s-master01 kubernetes]# kubectl -n kubernetes-dashboard edit svc kubernetes-dashboard
service/kubernetes-dashboard edited
[root@k8s-master01 kubernetes]# kubectl get svc -n kubernetes-dashboard
NAME                        TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)         AGE
dashboard-metrics-scraper   ClusterIP   10.106.164.38   <none>        8000/TCP        5m48s
kubernetes-dashboard        NodePort    10.111.239.96   <none>        443:31721/TCP   5m49s
[root@k8s-master01 kubernetes]# 
https://192.168.1.105:31721/#/login 结果如下
``` 
![img_1.png](img_1.png)

```
# 创建token
cat > dashboard-user.yaml << EOF
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kube-system
EOF

kubectl  apply -f dashboard-user.yaml


kubectl -n kube-system create token admin-user
eyJhbGciOiJSUzI1NiIsImtpZCI6ImkxLUpXdlZMdE9qTWZaNFVON1ppTWZPcU83NkpyRWNNdWxXNm5CN3ZUajQifQ.eyJhdWQiOlsiaHR0cHM6Ly9rdWJlcm5ldGVzLmRlZmF1bHQuc3ZjLmNsdXN0ZXIubG9jYWwiXSwiZXhwIjoxNzU2NjE0NDk0LCJpYXQiOjE3NTY2MTA4OTQsImlzcyI6Imh0dHBzOi8va3ViZXJuZXRlcy5kZWZhdWx0LnN2Yy5jbHVzdGVyLmxvY2FsIiwianRpIjoiNjYxZTQ4YjgtNDZjMC00ZjM2LWI4MzUtNzYzMTUyNTgzYTZhIiwia3ViZXJuZXRlcy5pbyI6eyJuYW1lc3BhY2UiOiJrdWJlLXN5c3RlbSIsInNlcnZpY2VhY2NvdW50Ijp7Im5hbWUiOiJhZG1pbi11c2VyIiwidWlkIjoiNTA1ZGQ4NDItMWMxZC00YzBiLWIzN2ItNTlkMjAzNDNlYzA3In19LCJuYmYiOjE3NTY2MTA4OTQsInN1YiI6InN5c3RlbTpzZXJ2aWNlYWNjb3VudDprdWJlLXN5c3RlbTphZG1pbi11c2VyIn0.WzTJuDbniHcOrKvTe_kfjOM5DIdqf-DsJl0qfn3iiLhqnczk9UxPpBb97I7XXDSf1eyHcNyvOYzKIPxdr6duGDlHiJbkLszozJR26F_EHviufqEuBKiph6FarQtsy_q_yaVPW2g_7nq-tnwcV3I2rvms6p6pNvledAQ8eRt_fJGFJ1AJ8rc3jsAbA-SCrRTLTtYqmAOZqJnSkRwVXvQLr4twNIaQjz3YiZIreNlaLqLJcj0r8ozP2lQCtmDO6bVBAKCGpgytQFDLyHiJyu8HlpMLice4nmz7stIza1LtIRcy_OLPCfGNRNvju0WPDt7qZVV5z5oxepAEBWzTfoOCDQ

创建长期token
cat > dashboard-user-token.yaml << EOF
apiVersion: v1
kind: Secret
metadata:
  name: admin-user
  namespace: kube-system
  annotations:
    kubernetes.io/service-account.name: "admin-user"   
type: kubernetes.io/service-account-token  
EOF

kubectl  apply -f dashboard-user-token.yaml

# 查看密码
kubectl get secret admin-user -n kube-system -o jsonpath={".data.token"} | base64 -d


eyJhbGciOiJSUzI1NiIsImtpZCI6InB2OTBQVkVuZWtRVjYwekt2LXdtYS1XdWh3OTB0TEJjVzA2a1AwRjEtbTQifQ.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJrdWJlLXN5c3RlbSIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VjcmV0Lm5hbWUiOiJhZG1pbi11c2VyIiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZXJ2aWNlLWFjY291bnQubmFtZSI6ImFkbWluLXVzZXIiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC51aWQiOiJiMTJmMTYwNy0wNGE3LTRiZWMtYjJmMC01YTJhNDQzODEzODYiLCJzdWIiOiJzeXN0ZW06c2VydmljZWFjY291bnQ6a3ViZS1zeXN0ZW06YWRtaW4tdXNlciJ9.uJFVTV1XwxqYtb-RbuHjOQ75TsN_FblmAAqPKw8ZrOnH9Rh7XTGdBG5Sag1_pDv8E59oZgo9-XfIGnsp2TEpHJEPF4bgzQ3B7uBBmIXLEiw4nDJsi6RZ0BX6UXDZOAP7DuoZ_q50fQ7o9I6u8hmftPUQfjCArnhURoOo9NkYFSMkwsHnSisgTNZXVJe0nrKsUNIlAT5ysXYJ5-3StjqvDe44tOpp5fI16sNAPvw9LcoE6UY_wB_uZkWG3Tzs3CKyDdzm4WyEAGey7nbHTZh9x4se4x_R1YbfqPjZXRCS1-27pE12cT_s9kNKc7qf1ek3KAKMpVD9llOvoXs3iQhMrg

部署metallb
curl -4 -o metallb-native.yaml https://raw.githubusercontent.com/metallb/metallb/v0.15.2/config/manifests/metallb-native.yaml
kubectl apply -f metallb-native.yaml

[root@k8s-master01 kubernetes]# kubectl -n metallb-system get all 
NAME                              READY   STATUS    RESTARTS   AGE
pod/controller-7c6997b4f6-kq4jr   1/1     Running   0          40m
pod/speaker-7llwz                 1/1     Running   0          40m
pod/speaker-jcw24                 1/1     Running   0          40m
pod/speaker-pphv2                 1/1     Running   0          40m
pod/speaker-qm87d                 1/1     Running   0          40m
pod/speaker-rrwqn                 1/1     Running   0          37m

NAME                              TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
service/metallb-webhook-service   ClusterIP   10.104.23.148   <none>        443/TCP   107m

NAME                     DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
daemonset.apps/speaker   5         5         5       5            5           kubernetes.io/os=linux   107m

NAME                         READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/controller   1/1     1            1           107m

NAME                                    DESIRED   CURRENT   READY   AGE
replicaset.apps/controller-6599cd9c46   0         0         0       107m
replicaset.apps/controller-7c6997b4f6   1         1         1       45m







# 新版本metallb使用了CR（Custom Resources），这里我们通过IPAddressPool的CR，进行地址池的定义。
# 如果实例中不设置IPAddressPool选择器L2Advertisement；那么L2Advertisement默认为该实例所有的IPAddressPool相关联。
192.168.1.106 = 集群大脑的门牌号
MetalLB IP = 对外业务窗口

cat > metallb-config-ipaddresspool.yaml << EOF
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: first-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.1.200-192.168.1.210
EOF

# 进行L2关联地址池的绑定。

cat > metallb-config-L2Advertisement.yaml << EOF
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: example
  namespace: metallb-system
spec:
  ipAddressPools:
  - first-pool
EOF

# 执行部署
kubectl apply -f metallb-config-ipaddresspool.yaml
kubectl apply -f metallb-config-L2Advertisement.yaml


验证：
[root@k8s-master01 kubernetes]# ip a | grep 192.168.1.106
    inet 192.168.1.106/32 scope global ens160
[root@k8s-master01 kubernetes]# cat > metallb-config-ipaddresspool.yaml << EOF
> apiVersion: metallb.io/v1beta1
> kind: IPAddressPool
> metadata:
>   name: first-pool
>   namespace: metallb-system
> spec:
>   addresses:
>   - 192.168.1.200-192.168.1.210
> EOF
[root@k8s-master01 kubernetes]# cat > metallb-config-L2Advertisement.yaml << EOF
> apiVersion: metallb.io/v1beta1
> kind: L2Advertisement
> metadata:
>   name: example
>   namespace: metallb-system
> spec:
>   ipAddressPools:
>   - first-pool
> EOF
[root@k8s-master01 kubernetes]# kubectl apply -f metallb-config-ipaddresspool.yaml
ipaddresspool.metallb.io/first-pool created
[root@k8s-master01 kubernetes]# kubectl apply -f metallb-config-L2Advertisement.yaml
l2advertisement.metallb.io/example created

1️⃣ 先创建一个测试 Pod
kubectl run nginx-test \
  --image=nginx \
  --port=80

2️⃣ 暴露成 LoadBalancer Service（重点）
kubectl expose pod nginx-test \
  --name nginx-lb \
  --type LoadBalancer \
  --port 80

3️⃣ 看 MetalLB 有没有分 IP（关键）
kubectl get svc nginx-lb


[root@k8s-master01 kubernetes]# kubectl run nginx-test \
>   --image=nginx \
>   --port=80
pod/nginx-test created
[root@k8s-master01 kubernetes]# kubectl expose pod nginx-test \
>   --name nginx-lb \
>   --type LoadBalancer \
>   --port 80
service/nginx-lb exposed
[root@k8s-master01 kubernetes]# kubectl get svc nginx-lb
NAME       TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)        AGE
nginx-lb   LoadBalancer   10.104.217.26   192.168.1.200   80:31479/TCP   9s


[root@k8s-master01 kubernetes]# sysctl net.ipv4.conf.all.rp_filter
net.ipv4.conf.all.rp_filter = 0。# 如果为1 会杀死MetalLB
[root@k8s-master01 kubernetes]# 

在非k8s 集群节点的主机上 curl 测试
curl http://192.168.1.200
colin@ColindeMacBook-Pro Downloads % curl http://192.168.1.200

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>



curl -LO https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.1/deploy/static/provider/cloud/deploy.yaml -o ingress-nginx-arm.yaml
[root@k8s-master01 ingress-nginx]# cat  ingress-nginx-arm.yaml | grep image | grep -v \#
        image: registry.k8s.io/ingress-nginx/controller:v1.9.1@sha256:605a737877de78969493a4b1213b21de4ee425d2926906857b98050f57a95b25
        imagePullPolicy: IfNotPresent
        image: registry.k8s.io/ingress-nginx/kube-webhook-certgen:v20230407@sha256:543c40fd093964bc9ab509d3e791f9989963021f1e9e4c9c7b6700b02bfb227b
        imagePullPolicy: IfNotPresent
        image: registry.k8s.io/ingress-nginx/kube-webhook-certgen:v20230407@sha256:543c40fd093964bc9ab509d3e791f9989963021f1e9e4c9c7b6700b02bfb227b
        imagePullPolicy: IfNotPresent
        
更换如下：
[root@k8s-master01 ingress-nginx]#  cat  ingress-nginx-arm.yaml | grep image | grep -v \#
        image: registry-cn-hangzhou.ack.aliyuncs.com/acs/aliyun-ingress-controller:v1.12.6-release.1
        imagePullPolicy: IfNotPresent
        image: registry.cn-hangzhou.aliyuncs.com/google_containers/kube-webhook-certgen:v1.5.1
        imagePullPolicy: IfNotPresent
        image: registry.cn-hangzhou.aliyuncs.com/google_containers/kube-webhook-certgen:v1.5.1
        imagePullPolicy: IfNotPresent
[root@k8s-master01 ingress-nginx]# 
进行部署
kubectl apply -f ingress-nginx-arm.yaml
[root@k8s-master01 ingress-nginx]#  kubectl get all -n ingress-nginx

NAME                                            READY   STATUS      RESTARTS   AGE
pod/ingress-nginx-admission-create-8hp7c        0/1     Completed   0          2m23s
pod/ingress-nginx-admission-patch-ckphl         0/1     Completed   0          2m23s
pod/ingress-nginx-controller-559858d75d-56qkp   1/1     Running     0          2m23s

NAME                                         TYPE           CLUSTER-IP       EXTERNAL-IP     PORT(S)                      AGE
service/ingress-nginx-controller             LoadBalancer   10.103.138.236   192.168.1.201   80:32476/TCP,443:32192/TCP   57m
service/ingress-nginx-controller-admission   ClusterIP      10.100.231.66    <none>          443/TCP                      57m

NAME                                       READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/ingress-nginx-controller   1/1     1            1           2m23s

NAME                                                  DESIRED   CURRENT   READY   AGE
replicaset.apps/ingress-nginx-controller-559858d75d   1         1         1       2m23s

NAME                                       STATUS     COMPLETIONS   DURATION   AGE
job.batch/ingress-nginx-admission-create   Complete   1/1           5s         2m23s
job.batch/ingress-nginx-admission-patch    Complete   1/1           4s         2m23s
~~~~

nginx-test-ingress.yaml 
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-test-ingress
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: nginx-test.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx-test
            port:
              number: 80

[root@k8s-master01 colin]# cat nginx-test.yaml 
# nginx-test.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-test
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-test
  template:
    metadata:
      labels:
        app: nginx-test
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-test
  namespace: default
spec:
  selector:
    app: nginx-test
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80



nginx-test-ingress.yaml 
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-test-ingress
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: nginx-test.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx-test
            port:
              number: 80



colin@ColindeMacBook-Pro ~ % curl -v http://nginx-test.local/

* Host nginx-test.local:80 was resolved.
* IPv6: (none)
* IPv4: 192.168.1.200
*   Trying 192.168.1.200:80...
* Connected to nginx-test.local (192.168.1.200) port 80
> GET / HTTP/1.1
> Host: nginx-test.local
> User-Agent: curl/8.7.1
> Accept: */*
> 
* Request completely sent off
< HTTP/1.1 200 OK
< Date: Tue, 03 Feb 2026 05:33:36 GMT
< Content-Type: text/html
< Content-Length: 615
< Connection: keep-alive
< Last-Modified: Wed, 04 Feb 2026 20:18:43 GMT
< ETag: "6983a9a3-267"
< Accept-Ranges: bytes
< 
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
* Connection #0 to host nginx-test.local left intact
colin@ColindeMacBook-Pro ~ % 


```
![img_2.png](img_2.png)



```
[root@k8s-master01 etc]# tree kubernetes/
kubernetes/
|-- admin.kubeconfig
|-- bootstrap-kubelet.kubeconfig
|-- bootstrap.secret.yaml
|-- calico
|   |-- custom-resources.yaml
|   `-- tigera-operator.yaml
|-- controller-manager.kubeconfig
|-- coredns
|   |-- Chart.yaml
|   |-- README.md
|   |-- coredns-1.45.2.tgz
|-- dashboard-user-token.yaml
|-- dashboard-user.yaml
|-- ingress-nginx
|   |-- Chart.yaml
|   |-- OWNERS
|   |-- README.md
|   |-- README.md.gotmpl
|   
|   |-- ci
|   |   |-- admission-webhooks-cert-manager-values.yaml
|   |   |-- controller-configmap-addheaders-values.yaml
|   |   |-- controller-configmap-proxyheaders-values.yaml
|   |   |-- controller-configmap-values.yaml
|   |   |-- controller-daemonset-metrics-values.yaml
|   |   |-- controller-daemonset-podannotations-values.yaml
|   |   |-- controller-daemonset-values.yaml
|   |   |-- controller-deployment-metrics-values.yaml
|   |   |-- controller-deployment-podannotations-values.yaml
|   |   |-- controller-deployment-values.yaml
|   |   |-- controller-hpa-values.yaml
|   |   |-- controller-ingressclass-values.yaml
|   |   |-- controller-service-internal-values.yaml
|   |   `-- controller-service-values.yaml
|   |-- cloudbuild.yaml
|   |-- deploy.yaml
|   |-- ingress-nginx-arm.yaml
|   
|-- ingress-nginx-4.14.3.tgz
|-- kube-proxy.kubeconfig
|-- kube-proxy.yaml
|-- kubelet-conf.yml
|-- kubelet.kubeconfig
|-- kubernetes-dashboard.yaml
|-- manifests
|-- metallb-config-L2Advertisement.yaml
|-- metallb-config-ipaddresspool.yaml
|-- metallb-native.yaml
|-- metrics
|   `-- metrics-server.yaml
|-- pki
|   |-- admin-csr.json
|   |-- admin-key.pem
|   |-- admin.csr
|   |-- admin.pem
|   |-- apiserver-csr.json
|   |-- apiserver-key.pem
|   |-- apiserver.csr
|   |-- apiserver.pem
|   |-- bootstrap.secret.yaml
|   |-- ca-config.json
|   |-- ca-csr.json
|   |-- ca-key.pem
|   |-- ca.csr
|   |-- ca.pem
|   |-- controller-manager-key.pem
|   |-- controller-manager.csr
|   |-- controller-manager.pem
|   |-- etcd
|   |   |-- bootstrap.secret.yaml
|   |   |-- ca-config.json -> /etc/etcd/ssl/ca-config.json
|   |   |-- etcd-ca-csr.json -> /etc/etcd/ssl/etcd-ca-csr.json
|   |   |-- etcd-ca-key.pem -> /etc/etcd/ssl/etcd-ca-key.pem
|   |   |-- etcd-ca.csr -> /etc/etcd/ssl/etcd-ca.csr
|   |   |-- etcd-ca.pem -> /etc/etcd/ssl/etcd-ca.pem
|   |   |-- etcd-csr.json -> /etc/etcd/ssl/etcd-csr.json
|   |   |-- etcd-key.pem -> /etc/etcd/ssl/etcd-key.pem
|   |   |-- etcd.csr -> /etc/etcd/ssl/etcd.csr
|   |   `-- etcd.pem -> /etc/etcd/ssl/etcd.pem
|   |-- front-proxy-ca-csr.json
|   |-- front-proxy-ca-key.pem
|   |-- front-proxy-ca.csr
|   |-- front-proxy-ca.pem
|   |-- front-proxy-client-csr.json
|   |-- front-proxy-client-key.pem
|   |-- front-proxy-client.csr
|   |-- front-proxy-client.pem
|   |-- kube-proxy-csr.json
|   |-- kube-proxy-key.pem
|   |-- kube-proxy.csr
|   |-- kube-proxy.pem
|   |-- manager-csr.json
|   |-- sa.key
|   |-- sa.pub
|   |-- scheduler-csr.json
|   |-- scheduler-key.pem
|   |-- scheduler.csr
|   `-- scheduler.pem
`-- scheduler.kubeconfig

```

