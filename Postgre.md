#### 高斯赋予某个用户某张表的查询权限
1. 进入高斯安装目录，并切换高斯用户
```
 su gdba
```
2. 登录项目管理库
```
 gsql -d titan_projectmgr -p 5431
```
3. 创建查询用户
```
 create role select_user login password 'abc=12345';
```
4. 赋予select_user这个用户bp_project_t表的查询权限
```
 grant select on bp_project_t to select_user;
```
5. 进入高斯data目录，添加select_user用户外部10.网段对titan_projectmgr库的访问权限
```
 vi pg_hba.conf
 host  all  titan    10.21.55.199/8            sha256
```