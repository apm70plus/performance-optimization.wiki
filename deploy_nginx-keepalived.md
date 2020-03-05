## nginx + keepalived高可用配置

keepalived 主备示意图（IP地址根据实际情况修改）：  
![nginx-keepalived](/uploads/3ee6ca65009b8b3a696d8f5c172fd814/nginx-keepalived.png)  

### 安装keepalived  
1.  下载安装包[keepalived-2.0.16.tar.gz](http://10.4.126.208:9090/download/softwares/keepalived-2.0.16.tar.gz)
1.  安装  
```
yum install -y popt-devel     
yum install  -y ipvsadm
yum install -y libnl*
yum install -y libnf*
yum install -y openssl-devel

tar -zxvf keepalived-2.0.16.tar.gz
cd keepalived-2.0.16
./configure --prefix=/usr/local/keepalived
make && make install

mkdir /etc/keepalived
cp /usr/local/keepalived/etc/keepalived/keepalived.conf /etc/keepalived/
cp /usr/local/keepalived/etc/rc.d/init.d/keepalived /etc/init.d/
cp /usr/local/keepalived/etc/sysconfig/keepalived /etc/sysconfig/

ln -s /usr/local/keepalived/sbin/keepalived /sbin/
cp /usr/local/keepalived/sbin/keepalived  /usr/sbin/

#设置Keepalived开机自启动
chkconfig keepalived on
```

### 配置nginx主从  

在**Master节点和Slave节点** /etc/keepalived目录下添加check_nginx.sh 文件（用于检测Nginx的存活状况）和keepalived.conf文件  

check_nginx.sh文件内容：  
```
#!/bin/bash
#时间变量，用于记录日志
d=`date --date today +%Y%m%d_%H:%M:%S`
#计算nginx进程数量
n=`ps -C nginx --no-heading|wc -l`
#如果进程为0，则启动nginx，并且再次检测nginx进程数量，
#如果还为0，说明nginx无法启动，此时需要关闭keepalived
if [ $n -eq "0" ]; then
        /etc/rc.d/init.d/nginx start
        n2=`ps -C nginx --no-heading|wc -l`
        if [ $n2 -eq "0"  ]; then
                echo "$d nginx down,keepalived will stop" >> /var/log/check_ng.log
                systemctl stop keepalived
        fi
fi

```

为check_nginx.sh 文件授权，便于脚本获得执行权限  
```
chmod -R 777 /etc/keepalived/check_nginx.sh
```

在**Master 节点** /etc/keepalived目录下，添加keepalived.conf 文件，interface、mcast_src_ip、virtual_ipaddress 根据实际情况修改：  
```
vrrp_script chk_nginx {  
 script "/etc/keepalived/check_nginx.sh"   //检测nginx进程的脚本  
 interval 2  
 weight -20  
}  

global_defs {  
 notification_email {  
     //可以添加邮件提醒  
 }  
}  
vrrp_instance VI_1 {  
 state MASTER                  #标示状态为MASTER 备份机为BACKUP
 interface ens33               #设置实例绑定的网卡(ip addr查看，需要根据个人网卡绑定)
 virtual_router_id 51          #同一实例下virtual_router_id必须相同   
 mcast_src_ip 192.168.43.101   
 priority 250                  #MASTER权重要高于BACKUP 比如BACKUP为240  
 advert_int 1                  #MASTER与BACKUP负载均衡器之间同步检查的时间间隔，单位是秒
 nopreempt                     #非抢占模式
 authentication {              #设置认证
        auth_type PASS         #主从服务器验证方式
        auth_pass 123456  
 }  
 track_script {  
        check_nginx  
 }  
 virtual_ipaddress {           #设置vip
        192.168.43.150         #可以多个虚拟IP，换行即可
 }  
}
```

在**Backup节点** etc/keepalived目录下添加 keepalived.conf 配置文件，interface、mcast_src_ip、virtual_ipaddress 根据实际情况修改：  
```
vrrp_script chk_nginx {  
 script "/etc/keepalived/check_nginx.sh"   //检测nginx进程的脚本  
 interval 2  
 weight -20  
}  

global_defs {  
 notification_email {  
     //可以添加邮件提醒  
 }  
}  
vrrp_instance VI_1 {  
 state BACKUP                  #标示状态为MASTER 备份机为BACKUP
 interface ens33               #设置实例绑定的网卡(ip addr查看)
 virtual_router_id 51          #同一实例下virtual_router_id必须相同   
 mcast_src_ip 192.168.43.102   
 priority 240                  #MASTER权重要高于BACKUP 比如BACKUP为240  
 advert_int 1                  #MASTER与BACKUP负载均衡器之间同步检查的时间间隔，单位是秒
 nopreempt                     #非抢占模式
 authentication {              #设置认证
        auth_type PASS         #主从服务器验证方式
        auth_pass 123456  
 }  
 track_script {  
        check_nginx  
 }  
 virtual_ipaddress {           #设置vip
        192.168.43.150         #可以多个虚拟IP，换行即可
 }  
}
```

启动Master，backup机器的Keepalived和 Nginx服务，验证是否生效  
```
keepalived  -D -f /etc/keepalived/keepalived.conf
service nginx start
```

