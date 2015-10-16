### 1.创建虚拟机
### 2.在virtualbox设置中设置NAT网络和Host-Only网络
### 3.创建虚拟机
在网络设置在eth0使用NAT网络，eth1使用Host-Only网络
### 3.安装CentOS
### 4.在安装过程中配置网络，将网络打开。
### 5.检查网络配置

[source,shell]
----
ifconfig
----
### 6.更新yum
安装wget
[source,shell]
----
yum install -y wget
----
更新网易yum源
[source,shell]
----
cd /etc/yum.repos.d/
mv CentOS-Base.repo CentOS-Base.repo.backup
rm CentOS-Base.repo
wget http://mirrors.163.com/.help/CentOS6-Base-163.repo CentOS-Base.repo
yum clean all && yum makecache && yum update -y
----