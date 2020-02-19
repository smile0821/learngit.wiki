### 授予name用户及用户组/u01/tmp的文件夹权限
chown -R name:group /u01/tmp


### 查看物理CPU的个数
cat /proc/cpuinfo | grep "physical id" | sort | uniq | wc -l

### 查看逻辑CPU的个数
cat /proc/cpuinfo | grep "processor" | wc -l

--查看CPU的主频
cat /proc/cpuinfo | grep MHz | uniq

### 查看CPU信息
cat /proc/cpuinfo | grep name | cut -f2 -d:| uniq -c

--查看Linux系统信息
cat /etc/issue | grep Linux

### 显示电脑及操作系统的相关信息
uname -a
Linux WUH1000144642 3.10.0-327.el7.x86_64 #1 SMP Thu Nov 19 22:10:57 UTC 2015 x86_64 x86_64 x86_64 GNU/Linux

### 查看正在运行的内核版本
cat /proc/version
Linux version 3.10.0-327.el7.x86_64 (builder@kbuilder.dev.centos.org) 
(gcc version 4.8.3 20140911 (Red Hat 4.8.3-9) (GCC) ) #1 SMP Thu Nov 19 22:10:57 UTC 2015

### 显示发行版本信息
cat /etc/issue

### 查看内存槽及内存条
dmidecode -t memory

### 查看内存的插槽数,已经使用多少插槽.每条内存多大
dmidecode -t memory | grep Size

### 内存大小
cat /proc/meminfo |grep MemTotal

### 查看空闲内存量
grep MemFree /proc/meminfo

### 系统时间查看
date

### 系统时间修改
date -s 11/03/2019 修改系统时间到2019年11月3日
date -s 12:45:30  修改系统时间到12:45:30

### 将当前时间和日期写入BIOS，避免重启后失效
hwclock -w 
或
/sbin/hwclock --systohc
https://www.cnblogs.com/Dodge/p/4278298.html

### 常用防火墙命令
1. systemctl status firewalld  //查看状态
2. systemctl start firewalld  //启动
3. systemctl stop firewalld  //关闭
4. systemctl disable firewalld //开机禁用
5. systemctl enable firewalld  //开机启用

### CentOS7开放6379端口
1. firewall-cmd --zone=public --add-port=6379/tcp --permanent
2. firewall-cmd --reload
3. systemctl restart firewalld
4. firewall-cmd --list-ports

### 网络端口常用操作命令
1. netstat -lnpt //查看监听的端口 (注:centos7默认没有 netstat 命令，需要安装 net-tools 工具，yum install -y net-tools)
2. netstat -lnpt |grep 5672  //检查端口被哪个进程占用
3. ps 6832 //查看进程的详细信息
4. kill -9 6832 //中止进程

### 删除用户
userdel -f mysql

### Linux中mysql开机自启设置步骤
1. touch /usr/lib/systemd/system/mysql.service
2. 配置文件
[Unit]
Description=MySQL Server
Documentation=man:mysqld(8)
Documentation=http://dev.mysql.com/doc/refman/en/using-systemd.html
After=network.target
After=syslog.target

[Install]
WantedBy=multi-user.target

[Service]
User=mysql
Group=mysql
ExecStart=/usr/local/mysql/bin/mysqld_safe &
LimitNOFILE = 5000
#Restart=on-failure
#RestartPreventExitStatus=1
#PrivateTmp=false
3. 通过systemctl来启动mysql
systemctl start mysql
4. 通过systemctl来设置mysql开机启动
systemctl enable mysql



### show status like '%connect%';
-Connections，试图连接到（不管是否成功）MySQL服务器的连接数。
-Max_used_connections，服务器启动后已经同时使用的连接的最大数量。
-Threads_connected，当前的连接数
-实际MySQL服务器允许的最大连接数16384

### 文件拷贝到远程机器
scp ./mongo-linux.1.x.tar.gz titan@10.xx.xxx.xx:/u01/titan

### 解压到指定文件夹下
tar -zxf ./mongo-linux.1.x.tar.gz -C /u01/titan/tools/

### 查看mysql的安装位置
which mysqld
### 查询mysql使用的配置文件默认路径
上面查询到的目录 --verbose --help | grep -A 1 'Default options'  
eg: /usr/local/mysql/bin/mysqld --verbose --help |grep -A 1 'Default options'


### 常用字段
```
uname -a # 查看内核/操作系统/CPU信息的linux系统信息  
head -n l /etc/issue # 查看操作系统版本  
cat /proc/cpuinfo # 查看CPU信息  
hostname # 查看计算机名的linux系统信息命令  
lspci -tv # 列出所有PCI设备   
lsusb -tv # 列出所有USB设备的linux系统信息命令  
lsmod # 列出加载的内核模块   
env # 查看环境变量资源  
free -m # 查看内存使用量和交换区使用量   
df -h # 查看各分区使用情况  
du -sh # 查看指定目录的大小   
grep MemTotal /proc/meminfo # 查看内存总量  
grep MemFree /proc/meminfo # 查看空闲内存量   
uptime # 查看系统运行时间、用户数、负载  
cat /proc/loadavg # 查看系统负载磁盘和分区   
mount | column -t # 查看挂接的分区状态  
fdisk -l # 查看所有分区   
swapon -s # 查看所有交换分区  
hdparm -i /dev/hda # 查看磁盘参数(仅适用于IDE设备)   
dmesg | grep IDE # 查看启动时IDE设备检测状况网络  
ifconfig # 查看所有网络接口的属性   
iptables -L # 查看防火墙设置  
route -n # 查看路由表   
netstat -lntp # 查看所有监听端口  
netstat -antp # 查看所有已经建立的连接   
netstat -s # 查看网络统计信息进程  
ps -ef # 查看所有进程   
top # 实时显示进程状态用户  
w # 查看活动用户   
id # 查看指定用户信息  
last # 查看用户登录日志   
cut -d: -f1 /etc/passwd # 查看系统所有用户  
cut -d: -f1 /etc/group # 查看系统所有组   
crontab -l # 查看当前用户的计划任务服务  
chkconfig –list # 列出所有系统服务   
chkconfig –list | grep on # 列出所有启动的系统服务程序  
rpm -qa # 查看所有安装的软件包   
cat /proc/cpuinfo ：查看CPU相关参数的linux系统命令  
cat /proc/partitions ：查看linux硬盘和分区信息的系统信息命令   
cat /proc/meminfo ：查看linux系统内存信息的linux系统命令  
cat /proc/version ：查看版本，类似uname -r   
cat /proc/ioports ：查看设备io端口  
cat /proc/interrupts ：查看中断   
cat /proc/pci ：查看pci设备的信息  
cat /proc/swaps ：查看所有swap分区的信息  
```