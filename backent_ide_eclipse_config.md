### 安装阿里代码规范插件
1. 选择 **help** -> **Install New Software**  
2. 添加插件仓库 **add...** ，添加 https://p3c.alibaba.com/plugin/eclipse/update 并保存
3. 勾选 Ali-CodeAnalysis 插件，执行安装

### 安装lombok插件
1. 下载[lombok jar包](http://10.4.126.208:8080/download/softwares/lombok.jar)
2. 运行jar（java -jar lombok.jar）, 选择eclipse，执行**install/update**   
   如果lombok安装程序找不到eclipse，可以specify location手动配置eclipse安装目录
3. 如果是windows系统，eclipse的eclipse.ini 文件中，需要在-vmargs 配置前面，添加java的配置
```
-vm
C:\jdk1.8\bin\javaw.exe
```
4. 重启Eclipse