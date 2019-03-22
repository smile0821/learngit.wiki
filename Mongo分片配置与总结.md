## 服务器信息
服务器两台：10.146.157.115 | 10.93.156.243

mongos：10.146.157.115:20000[mongs] | 10.93.156.243:20000[mongos]

config：10.146.157.115:21000[mongoconfig] | 10.146.157.115:21001[mongoconfig] | 10.93.156.243:21000[mongoconfig]

shard1：10.146.157.115:22001[shard1] | 10.93.156.243:22001[shard1] | 10.93.156.243:22011[shard2]

shard2：10.146.157.115:22002[shard2] | 10.93.156.243:22002[shard3] | 10.93.156.243:22012[shard4]

注：[]中是对应服务器上的文件夹名称
## 前期准备
```
10.146.157.115:
mkdir -p /u01/data/mongoDB/mongos/{log}
mkdir -p /u01/data/mongoDB/mongoconf/{data,log}
mkdir -p /u01/data/mongoDB/mongoconf2/{data,log}
mkdir -p /u01/data/mongoDB/shard1/{data,log}
mkdir -p /u01/data/mongoDB/shard2/{data,log}
10.93.156.243:
mkdir -p /u01/data/mongoDB/mongos/{log}
mkdir -p /u01/data/mongoDB/mongoconf/{data,log}
mkdir -p /u01/data/mongoDB/shard1/{data,log}
mkdir -p /u01/data/mongoDB/shard2/{data,log}
mkdir -p /u01/data/mongoDB/shard3/{data,log}
mkdir -p /u01/data/mongoDB/shard4/{data,log}
```
## 启动config
启动三个配置，在两台服务器中对应文件夹下创建，同一台服务器中启动两个的，只修改端口号
vi /u01/data/mongoDB/mongoconfig/mongoconf.conf
```
dbpath=/u01/data/mongoDB/mongoconfig/data  #数据路径
logpath=/u01/data/mongoDB/mongoconfig/log/mongoconf.log  #日志路径
logappend=true  #新日志不覆盖旧日志，以追加方式生成
bind_ip=0.0.0.0 #不设置时默认只能本地连接，如localhost,127.0.0.0，设置为0.0.0.0表示所有IP均可连接，后续mongos节点这个参数一定要设置，避免本地代码提示连接失败
port=21000 #端口号
maxConns=1000  #最大连接数
journal=true  #是否记录日志
journalCommitInterval=200
fork=true  #后台启动
syncdelay=60 
oplogSize=1000
configsvr=true  #配置服务器
replSet=replconf #副本集名称
```
三个配置服务均启动

/u01/data/mongoDB/package/bin/mongod -f /u01/data/mongoDB/mongoconfig/mongoconf.conf
/u01/data/mongoDB/package/bin/mongod -f /u01/data/mongoDB/mongoconfig2/mongoconf.conf
/u01/data/mongoDB/package/bin/mongod -f /u01/data/mongoDB/mongoconfig/mongoconf.conf
登录任意一个进行配置服务器副本集初始化
```
/u01/data/mongoDB/package/bin/mongo --port 21000
>use admin
>config={_id:"replconf",members:[{_id:0,host:"10.146.157.115:21000",priority:1},{_id:1,host:"10.146.157.115:21001"},{_id:2,host:"10.93.156.243:21000"}]}
>rs.initiate(config);
>rs.status();
如果均为SECONDARY节点，强制其中的一台为PRIMARY命令如下：
cfg = rs.conf()
cfg.members[0].priority=1
rs.reconfig(cfg);
```
副本集statestr状态说明</br>
STARTUP：刚加入到复制集中，配置还未加载 </br>
STARTUP2：配置已加载完，初始化状态 </br>
RECOVERING：正在恢复，不适用读 </br>
ARBITER: 仲裁者 </br>
DOWN：节点不可到达 </br>
UNKNOWN：未获取其他节点状态而不知是什么状态，一般发生在只有两个成员的架构</br>
REMOVED：移除复制集 </br>
ROLLBACK：数据回滚，在回滚结束时，转移到RECOVERING或SECONDARY状态 </br>
FATAL：出错。查看日志grep “replSet FATAL”找出错原因，重新做同步 </br>
PRIMARY：主节点 </br>
SECONDARY：备份节点 </br>

## 配置shard集群
### shard1配置
vi /u01/data/mongoDB/shard1/shard.conf
```
dbpath=/u01/data/mongoDB/shard1/data
logpath=/u01/data/mongoDB/shard1/log/shard1.log
port=22001
bind_ip=0.0.0.0
#bind_ip_all=true
logappend=true
fork=true
oplogSize=4096
journal=true
shardsvr=true
replSet=shard1
```
三个shard1均启动
/u01/data/mongoDB/package/bin/mongod -f /u01/data/mongoDB/shard1/shard.conf
/u01/data/mongoDB/package/bin/mongod -f /u01/data/mongoDB/shard1/shard.conf
/u01/data/mongoDB/package/bin/mongod -f /u01/data/mongoDB/shard2/shard.conf
登录任意一个shard1服务器配置副本集
```
/u01/data/mongoDB/package/bin/mongo --port 22001
use admin
shardcfg={_id:"shard1",members:[{_id:0,host:"10.146.157.115:22001"},{_id:1,host:"10.93.156.243:22001",arbiterOnly:true},{_id:2,host:"10.93.156.243:22011"}]}
rs.initiate(shardcfg);
```
### shard2配置
vi /u01/data/mongoDB/shard2/shard.conf
```
dbpath=/u01/data/mongoDB/shard2/data
logpath=/u01/data/mongoDB/shard2/log/shard2.log
port=22002
bind_ip=0.0.0.0
#bind_ip_all=true
logappend=true
fork=true
oplogSize=4096
journal=true
shardsvr=true
replSet=shard2
```
启动shard2
/u01/data/mongoDB/package/bin/mongod -f /u01/data/mongoDB/shard2/shard.conf
/u01/data/mongoDB/package/bin/mongod -f /u01/data/mongoDB/shard3/shard.conf
/u01/data/mongoDB/package/bin/mongod -f /u01/data/mongoDB/shard4/shard.conf
配置shard2副本集
```
/u01/data/mongoDB/package/bin/mongo --port 22002
use admin
shardcfg={_id:"shard2",members:[{_id:0,host:"10.146.157.115:22002"},{_id:1,host:"10.93.156.243:22002",arbiterOnly:true},{_id:2,host:"10.93.156.243:22012"}]}
rs.initiate(shardcfg);
```
## 配置路由服务器
```
/u01/data/mongoDB/package/bin/mongos -f /u01/data/mongoDB/mongos/mongos.conf
use admin
db.runCommand({addshard:"shard1/10.146.157.115:22001,10.93.156.243:22001,10.93.156.243:22011"})
db.runCommand({addshard:"shard2/10.146.157.115:22002,10.93.156.243:22002,10.93.156.243:22012"})
db.runCommand({enablesharding:"test"});
db.runCommand({shardcollection:"test.92a095df-42f0-4190-af25-53578c049998_1_be08757f-ef1d-411b-94cf-e607e4041cc8",key : {_id:"hashed"}})
```
## 配置文件参数解释
```
# 日志文件位置
logpath=/data/mongo/mongo.log

bind_ip=127.0.0.1,192.168.144.46

# 以追加方式写入日志
logappend=true

# 是否以守护进程方式运行
fork = true

# 默认27017
#port = 27017

# 数据库文件位置
dbpath=/data/mongo

# 启用定期记录CPU利用率和 I/O 等待
#cpu = true

# 是否以安全认证方式运行，默认是不认证的非安全方式
#noauth = true
#auth = true

# 详细记录输出
#verbose = true

# Inspect all client data for validity on receipt (useful for
# developing drivers)用于开发驱动程序时验证客户端请求
#objcheck = true

# Enable db quota management
# 启用数据库配额管理
#quota = true
# 设置oplog记录等级
# Set oplogging level where n is
#   0=off (default)
#   1=W
#   2=R
#   3=both
#   7=W+some reads
#diaglog=0

# Diagnostic/debugging option 动态调试项
#nocursors = true

# Ignore query hints 忽略查询提示
#nohints = true
# 禁用http界面，默认为localhost：28017
#nohttpinterface = true

# 关闭服务器端脚本，这将极大的限制功能
# Turns off server-side scripting.  This will result in greatly limited
# functionality
#noscripting = true
# 关闭扫描表，任何查询将会是扫描失败
# Turns off table scans.  Any query that would do a table scan fails.
#notablescan = true
# 关闭数据文件预分配
# Disable data file preallocation.
#noprealloc = true
# 为新数据库指定.ns文件的大小，单位:MB
# Specify .ns file size for new databases.
# nssize = 
# Replication Options 复制选项
# in replicated mongo databases, specify the replica set name here
replSet=testSet
replIndexPrefetch=_id_only
# maximum size in megabytes for replication operation log
#oplogSize=1024
# path to a key file storing authentication info for connections
# between replica set members
#指定存储身份验证信息的密钥文件的路径
#keyFile=/path/to/keyfile
```

## 添加mongodb的启动停止脚本
groupadd -g 27017 mongod
useradd -g 27017 -u 27017 mongod

```
cd /etc/init.d/
cat mongodb
#!/bin/bash
#
#chkconfig: 2345 80 90
#description: mongodb
start() {
 su - mongod -c "/u01/data/mongoDB/package/bin/mongod -f /u01/data/mongoDB/package/mongodb.cnf"
}

stop() {
  su - mongod -c "/u01/data/mongoDB/package/bin/mongod -f /u01/data/mongoDB/package/mongodb.cnf --shutdown"
}

case "$1" in
  start)
 start
 ;;
  stop)
 stop
 ;;
  restart)
 stop
 start
 ;;
  *)
 echo $"Usage: $0 {start|stop|restart}"
 exit 1
esac
```
chkconfig --add mongodb
chmod +x mongodb
chkconfig mongodb on

## 非正常关闭后如何恢复
1. 删除数据路径下的.lock文件
2. 输入命令mongd --repair
3. 重启mongoDB