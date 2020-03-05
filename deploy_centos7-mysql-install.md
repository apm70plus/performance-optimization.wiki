## centos7 mysql5.6 安装

### 下载软件包

[mysql-5.6.43-linux-glibc2.12-x86_64.tar.gz](http://10.4.126.208:9090/download/softwares/mysql-5.6.43-linux-glibc2.12-x86_64.tar.gz)  
[my.cnf](uploads/331c1fbb7a7f52b2a352baea8b415a8d/my.cnf)

### 执行下面命令，安装mysql  

```
# 创建一个管理数据库的新用户，例如：mysql 并创建所属组
groupadd mysql
useradd -g mysql mysql

tar -zxvf mysql-5.6.43-linux-glibc2.12-x86_64.tar.gz
mv mysql-5.6.43-linux-glibc2.12-x86_64 /usr/local/mysql

cp my.cnf /etc/my.cnf
chmod 644 /etc/my.cnf
chown -R mysql:mysql /usr/local/mysql

ln -s /var/lib/mysql/mysql.sock /tmp/mysql.sock

# 安装数据库
yum -y install autoconf
/usr/local/mysql/scripts/mysql_install_db --user=mysql --basedir=/usr/local/mysql/ --datadir=/usr/local/mysql/data/

# 设置开机启动脚本，并添加执行权限
cp /usr/local/mysql/support-files/mysql.server /etc/rc.d/init.d/mysqld  
chmod +x /etc/rc.d/init.d/mysqld

# 将mysqld服务加入到系统服务
chkconfig --add mysqld

# 启动mysql
service mysqld start

#安全初始化，配置root用户的密码
export PATH=/usr/local/mysql/bin:$PATH
/usr/local/mysql/bin/mysql_secure_installation
```

### 默认禁止远程连接，打开远程访问的方式

```
# %代表全部连接地址，也可以指定IP地址远程连接。
mysql>GRANT ALL PRIVILEGES ON *.* TO 'your username'@'%' IDENTIFIED BY 'your password' WITH  GRANT OPTION;
```