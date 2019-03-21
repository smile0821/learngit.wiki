## 服务器信息
&nbsp;&nbsp;服务器两台：10.146.157.115 | 10.93.156.243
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
touch 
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

## 非正常关闭后如何恢复
1. 删除数据路径下的.lock文件
2. 输入命令mongd --repair
3. 重启mongoDB