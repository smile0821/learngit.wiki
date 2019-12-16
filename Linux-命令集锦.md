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

### 查看防火墙状态
systemctl status firewalld

### 关闭防火墙
systemctl stop firewalld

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