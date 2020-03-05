## Linux JDK8安装

### 下载安装包

[jdk-8u73.tar.gz](http://10.4.126.208:9090/download/software/jdk-8u73.tar.gz)  

### 执行下面的命令安装

```
JDK_PATH=/usr/local/java

mkdir ${JDK_PATH}
tar -xvf jdk-8u73.tar.gz -C ${JDK_PATH}/

#set environment
echo 'export JAVA_HOME=/usr/local/java/jdk1.8.0_73'>>/etc/profile
echo 'export JRE_HOME=${JAVA_HOME}/jre'>>/etc/profile
echo 'export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib'>>/etc/profile
echo 'export PATH=${JAVA_HOME}/bin:$PATH'>>/etc/profile

export JAVA_HOME=/usr/local/java/jdk1.8.0_73
source /etc/profile
```