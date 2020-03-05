### 现象
最新的Mysql8驱动容易踩到时区的坑儿，以下是常见的排查方案，优先级由高到低，以供参考。

### 问题排查

### 1. 数据库连接
mysql新驱动包的URL写法有了变化，需要设置时区信息，否则默认是UTC时区

```
url: jdbc:mysql://localhost/test_db?useSSL=false&characterEncoding=utf-8&autoReconnect=true&serverTimezone=Asia/Shanghai
```

在mysql文档中写道，可用的时区都在/usr/share/zoneinfo目录下，可通过ll命令查看可选时区

### 2. JVM启动参数
常用启动参数，解决常见的字符编码、时区问题

```
java -Xmx2G -Djava.security.egd=file:/dev/./urandom -Dfile.encoding=UTF-8 -Duser.timezone=GMT+08 -jar xxx.jar
```

### 3. 排查主机时区
- 查看主机时区方法
```
#date [-R] 　　　#查看主机时间
#timedatectl	#查看主机时区
#tzselect	#选择时区，5 选择亚洲 > 9 选择中国时区 -> 1选择北京时间 -> 1 选择Yes
```

- 修改主机时区方法
可以使用`tzselect`或者手动修改，手动修改时区方法如下：

```
rm /etc/localtime
ln -s /usr/share/zoneinfo/Asia/Shanghai /etc/localtime          #上海时间
```

- 网络时钟同步

```
date                                      #查看当前系统时间
yum install -y ntpdate                    #安装ntpdate程序
ntpdate cn.pool.ntp.org                   #更新系统时间
date                                      #再次查看当前系统时间    
```

- 设置系统自动同步时间

```
vi /etc/crontab                            #设置定时任务

00 0 1 * * ntpdate -s cn.pool.ntp.org      --每月一号同步
* */1 * * * ntpdate -s cn.pool.ntp.org     --每一个小时同步
```

- 可选的时钟同步服务器

```
ntp1.aliyun.com
ntp2.aliyun.com
ntp3.aliyun.com
ntp4.aliyun.com
ntp5.aliyun.com
ntp6.aliyun.com
ntp7.aliyun.com
0.cn.pool.ntp.org
1.cn.pool.ntp.org
2.cn.pool.ntp.org
3.cn.pool.ntp.org
```

### 4. 排查数据库时区
Mysql数据库默认时区是UTC，可改为东八区。查看数据库时区：

```
show variables like '%time_zone%';

+------------------+--------+
| Variable_name    | Value  |
+------------------+--------+
| system_time_zone | UTC    |
| time_zone        | SYSTEM |
+------------------+--------+
```

临时修改系统时区方法，立刻生效（重启失效）：

```
mysql> set global time_zone='+08:00';
mysql> set time_zone='+08:00';
mysql> flush privileges;
```

修改my.cnf配置文件，一劳永逸：

```
[mysqld]
default-time-zone = '+08:00'
```

### 5. 构建Docker镜像，指定时区方法
Docker设置build参数
```
　　ENV TZ=Asia/Shanghai
　　RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone
```