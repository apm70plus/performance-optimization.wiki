## nginx 安装

### 1. 下载安装包方式

[nginx-1.14.2.tar.gz](http://10.4.126.208:9090/download/software/nginx-1.14.2.tar.gz)  
[nginx启动脚本](uploads/cfeac660ad5c5f0fc045e5159d3929b6/nginx)  

### 执行下面的命令，完成安装

```
ROOT_PATH=`(pwd)`

yum install gcc-c++
yum install -y pcre pcre-devel
yum install -y zlib zlib-devel
yum install -y openssl openssl-devel

tar -zxvf nginx-1.14.2.tar.gz
cd nginx-1.14.2/
./configure --prefix=/usr/local/nginx
make && make install

cd $ROOT_PATH
#开机启动
cp nginx /etc/rc.d/init.d/
chmod -R 777 /etc/rc.d/init.d/nginx
chkconfig  nginx
```

### 2. yum安装方式

- 添加源  
```
sudo rpm -Uvh http://nginx.org/packages/centos/7/noarch/RPMS/nginx-release-centos-7-0.el7.ngx.noarch.rpm

```

- 安装Nginx  
```
sudo yum install -y nginx
```

### 3. SElinux 开启的话，其安全限制会导致nginx启动失败，提示无权绑定端口
```
sudo cat /var/log/audit/audit.log | grep nginx | grep denied | audit2allow -M mynginx
sudo semodule -i mynginx.pp
```