Spring boot 构建的jar包，在linux服务器上可以很方便的部署为内置服务，具体流程请耐心往后看。。。

### 1. 打包，该步骤略

### 2. centos7 系统部署服务

* /etc/systemd/system/目录下，增加服务文件

```
cd /etc/systemd/system/
# 文件名自己定
vim myapp.service
```

* 编辑服务文件，以下模版文件，只需要修改`Description` 和 `ExecStart` `ExecStop`两项即可，关联到服务的启动和停止脚本。

```
[Unit]
Description=apps
After=syslog.target

[Service]
Type=forking
ExecStart=/usr/local/apps/myapp/start.sh
ExecStop=/usr/local/apps/myapp/stop.sh
PrivateTmp=true


[Install]
WantedBy=multi-user.target

```
### 3. 服务启动、停止脚本参考

* start.sh

```shell
#!/bin/bash

JAR_PATH=/usr/local/apps/myapp/

nohup java -jar ${JAR_PATH}/app-0.0.1.jar > ${JAR_PATH}/log/app.log 2>&1 &
echo $! > /var/run/myapp.pid
```

* stop.sh

```shell
#!/bin/bash

PID=$(cat /var/run/myapp.pid)
kill $PID
```

### 4. 服务操作

* 启动服务

```
systemctl start myapp
```

* 停止服务

```
systemctl stop myapp
```

### 5. 注册开机启动

```
systemctl enable myapp
```