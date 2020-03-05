## Spring Cloud介绍

### 概念
**微服务** 是一种以业务功能为主的服务设计概念。每一个微服务都是职责和功能单一，自主运行的业务功能，对外开放不受语言限制的 API (最常用的是 HTTP)，应用程序则是由一个或多个微服务组成。 （维基百科）  

### 微服务架构适用的场景

**架构的演进**

![jiagou-yanjin](https://raw.githubusercontent.com/wiki/apm70plus/performance-optimization/uploads/2682e97ffbdf058cd81cb36509e49a5c/jiagou-yanjin.png)

**单应用架构模式** 
- 开发简单
- 测试简单
- 部署简单

但是，如果具有较复杂的业务线，数百万行代码的项目，单体应用的问题就暴露出来了  
- 过于复杂，修改费时费力
- 小修改大部署
- 可靠性低
- 资源利用率低
- 技术升级困难

**微服务架构模式**
- 快速迭代 —— 每个服务都是独立且微小的，任何开发者都能够快速理解，快速上手
- 持续交付 —— 每个服务都是独立部署的，基于CI、CD和容器技术可以实现代码提交、编译、打包、发布的自动化部署
- 高可靠性 —— 个别服务的漏洞或错误不会影响整个应用
- 高并发 —— 支持水平扩展，哪个服务负载高就扩展哪个服务，扩展更灵活和更高效
- 技术升级灵活 —— 每个独立的服务可以自由的选择合适的技术替代老的方案 

**不可否认的微服务缺点**
- 引入了分布式系统的复杂性
- 独立数据库，事务的实现更具挑战性
- 测试微服务变得复杂
- 部署变得非常复杂，需要引入持续集成的技术手段

**总结**：系统到了一定的复杂度，使用传统的单体架构已经不能满足需求了，必须将单体架构上的功能拆分成职责和功能单一的微服务才能更好的跟上业务的发展。因此，**由微服务构建的系统往往是一个复杂的分布式系统**。

### 微服务典型架构模式
- 链式架构  
![链式架构](https://raw.githubusercontent.com/wiki/apm70plus/performance-optimization/uploads/4b503ba2d39da214f6a7ec67cfb7e32a/链式架构.png)

- 聚合器架构  
![聚合器架构](https://raw.githubusercontent.com/wiki/apm70plus/performance-optimization/uploads/e5a73cdee03cbd2c3d4b49105a776f4e/聚合器架构.png)

- 消息架构  
![事件驱动架构](https://raw.githubusercontent.com/wiki/apm70plus/performance-optimization/uploads/ec4fce1d2e9fab53ea7cece6d39173bc/事件驱动架构.png)

- 电商平台多层架构  
![混合型架构](https://raw.githubusercontent.com/wiki/apm70plus/performance-optimization/uploads/deac24b64a1ca096e0a08ffd036c016f/混合型架构.png)

### 微服务的全家桶 —— Spring Cloud

**SpringCloud典型的微服务架构**

![microservices](https://raw.githubusercontent.com/wiki/apm70plus/performance-optimization/uploads/724d7883bbca5c0413862f0154891783/microservices.png)

**基于SpringCloud对一个复杂系统可能的分解如下**

![cloud-microservice-1](https://raw.githubusercontent.com/wiki/apm70plus/performance-optimization/uploads/d0de95f2a18f42645a7df208a9e4b154/cloud-microservice-1.png)

**Spring Cloud核心成员**

- Netflix Eureka
- Netflix Hystrix
- Netflix Ribbon
- Netflix OpenFeign
- Netflix Zuul
- Spring Cloud Config
- Spring Cloud Stream
- Spring Cloud BUS
- Spring Cloud Sleuth
- Spring Cloud Task

详细参考[官方文档](https://spring.io/projects/spring-cloud)

### Spring Cloud Demo演示

### Q&A