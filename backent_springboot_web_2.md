### 第一种方案
在2-1构建的web服务基础上，添加fileserver组件的maven依赖，并添加必要的配置和注解  

- 编辑pom.xml, 添加maven依赖，开发环境默认采用H2内存型数据库，环境零依赖，本地可以不用安装任何数据库  
```xml
	<dependencies>
		<dependency>
			<groupId>com.neusoft.tq.framework</groupId>
			<artifactId>framework-fileserver</artifactId>
		</dependency>
        ... 略
	</dependencies>
        <!-- 配置数据库的驱动依赖 -->
	<profiles>
		<profile>
			<id>dev</id>
			<activation>
				<activeByDefault>true</activeByDefault>
			</activation>
			<dependencies>
				<dependency>
					<groupId>com.h2database</groupId>
					<artifactId>h2</artifactId>
				</dependency>
			</dependencies>
		</profile>
		<profile>
			<id>prod</id>
			<dependencies>
				<dependency>
					<groupId>mysql</groupId>
					<artifactId>mysql-connector-java</artifactId>
				</dependency>
			</dependencies>
		</profile>
	</profiles>
```

- application-dev.yml 和 application-prod.yml 添加文件上传根目录配置  
```
framework:
  web:
    swagger:
      title: web-demo
      description: WEB-DEMO API DOC.
      version: 1.0.0
      pathPatterns: 
        - /api/**

# fileserver configuration
  fileserver:
    localstorage:
      path: /tmp/fileserver
```

- Application.java添加@EnableNeusoftFileServer 注解  
```java
@EnableNeusoftFileServer
@SpringBootApplication
public class Application {
    
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

```

### 第二种方案
通过脚手架服务，直接生成[文件服务demo工程](http://10.4.126.208:9090/webapp)，组件选择**fileserver**  
![create-fileserver](uploads/302ffb539033ac4c6c4edbc5e84263e2/create-fileserver.jpg)  

之后就可以启动服务，访问预留的测试页面 https://localhost:8443/upload.html 进行简单的上传、下载测试。  
可以查看swagger文档 https://localhost:8443/swagger-ui.html 了解具体接口描述。