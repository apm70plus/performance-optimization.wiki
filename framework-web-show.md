# 通用的 WEB 开发依赖包

## 应用场景描述

- 需要快速构建一个Web工程, 提供最基本的Rest服务
- 自动提供动态的API接口文档
- 规范定义前后端交互数据结构
- 定义业务类异常和认证、授权类异常，提供全局统一的异常捕获和处理机制

## 功能描述
通用的Web依赖包, 结合了很多流行的开源框架  

- 集成SpringMVC, 对外提供最基本的Rest服务
- 集成Swagger, 能够支持为RESTful接口生成动态的接口文档, 减少项目前后端交流成本，降低接口文档的维护成本
- 集成Spring-Boot-Actuator, 提供对应用的监控和配置查看功能

## 快速使用手册
- 添加Mave工程的依赖到pom.xml

```xml
	<parent>
		<groupId>com.neusoft.tq.framework</groupId>
		<artifactId>framework-parent</artifactId>
		<version>2.0-SNAPSHOT</version>
	</parent>
	
	<dependencies>
		<!-- framework-web dependencies -->
		<dependency>
			<groupId>com.neusoft.tq.framework</groupId>
			<artifactId>framework-web</artifactId>
		</dependency>
		
		...
	</dependencies>
```

- 新建Application类作为程序启动入口，参考代码如下:

```
@SpringBootApplication
public class Application {

    public static void main(final String[] args) throws UnknownHostException {
        new SpringApplicationBuilder().source(Application.class).run(args);
    }
}
```

- 核心的配置项 (在src/main/resources/application.yml中配置)
spring-boot的通用配置参考官方文档  http://docs.spring.io/spring-boot/docs/1.4.0.RELEASE/reference/html/common-application-properties.html

```
bizfuse: 
    web: 
        async: # 异步线程池配置, 默认生效
            corePoolSize: 2 # the number of threads to keep in the pool, even if they are idle 默认值 2
            maxPoolSize: 50 # the maximum number of threads to allow in the pool 默认值 50
            queueCapacity: # the queue size to use for holding tasks before they are executed 默认值 10000
        # 跨域访问配置, 默认不生效. 取消注释才能生效.
        #corsPath: 
        #  - /w/storage
        swagger: # Swagger动态接口文档配置
            title: WebMVC API # 文档标题
            description: WEB API documentation # 文档描述
            version: 0.0.1 # API版本号
            termsOfServiceUrl: # 服务条款访问地址
            contactName: # 联系人
            contactUrl:  # 联系地址
            contactEmail: # 联系邮箱
            license:
            licenseUrl: 
            pathPatterns: # API 路径匹配表达式, 列表方式
              - /api/w/**
              - /api/m/**
```
 
 
