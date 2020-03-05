### 第一种方案
手动添加JPA的Maven依赖配置。

- 编辑pom.xml, 添加maven依赖，开发环境默认采用H2内存型数据库，环境零依赖，本地可以不用安装任何数据库  
```xml
	<dependencies>
		<dependency>
			<groupId>com.neusoft.tq.framework</groupId>
			<artifactId>framework-jpa</artifactId>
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

- application-dev.yml 和 application-prod.yml 添加数据源配置  

dev环境配置
```
spring: 
  datasource:
    driver-class-name: org.h2.Driver
    url: jdbc:h2:mem:demo_db;MVCC=TRUE;LOCK_TIMEOUT=10000
    username: sa
    password: 
    test-while-idle: true
    max-wait-millis: 30000
    validation-query: 'SELECT 1'
    time-between-eviction-runs-millis: 20000
    min-evictable-idle-time-millis: 28700
  jpa: 
    database-platform: org.hibernate.dialect.H2Dialect
    database: H2
    show-sql: true
    hibernate:
      ddl-auto: create-drop
```

prod环境配置
```
# //////////////////////// 可变参数配置-START  /////////////////////////////
DB_HOST: localhost
DB_USER: root
DB_PWD: 123456
DDL_AUTO: update
# //////////////////////// 可变参数配置-END  ////////////////////////////////
spring:
  datasource:
    url: jdbc:mysql://${DB_HOST}/demo_db?createDatabaseIfNotExist=true&useUnicode=true&characterEncoding=utf-8&autoReconnect=true
    driver-class-name: com.mysql.jdbc.Driver
    username: ${DB_USER}
    password: ${DB_PWD}
    test-while-idle: true
    max-wait-millis: 30000
    validation-query: 'SELECT 1'
    time-between-eviction-runs-millis: 20000
    min-evictable-idle-time-millis: 28700
  jpa:
    database-platform: org.hibernate.dialect.MySQL5InnoDBDialect
    hibernate.ddl-auto: ${DDL_AUTO}
    hibernate.show-sql: false
```

### 第二种方案
通过脚手架服务，直接生成[JPA demo工程](http://10.4.126.208:9090/webapp)，组件选择**web,jpa**  
![create-fileserver](uploads/302ffb539033ac4c6c4edbc5e84263e2/create-fileserver.jpg)  

### 之后就可以编写实体Model，数据仓库Repository进行基本的数据库操作了。
- 新建一个实体Model
```java

```
之后就可以启动服务，访问预留的测试页面 https://localhost:8443/upload.html 进行简单的上传、下载测试。  
可以查看swagger文档 https://localhost:8443/swagger-ui.html 了解具体接口描述。