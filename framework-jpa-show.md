# 通用的持久层开发框架 JPA + QueryDSL

## 应用场景描述

- 适用于传统的增删改查，复杂查询少的项目。
- 对开发人员写SQL语句能力要求低。
- 中小型项目的快速开发。

## 功能描述  

- 集成JPA 和 QueryDSL 框架，既能享受到JPA的便捷，又能通过QueryDSL提供灵活的动态查询能力
- 集成RSQL（RESTful Service Query Language）打通从前端到后端的动态数据查询。
- JPA自动建库建表，开发阶段对表的修改能自动更新到数据库，用户无感知。

## 快速使用

- 添加Mave工程的依赖到pom.xml，数据库驱动包，以下为mysql驱动实例：  
``` xml

	<dependencies>
		<dependency>
			<groupId>com.neusoft.tq.framework</groupId>
			<artifactId>framework-jpa</artifactId>
		</dependency>
		<dependency>
			<groupId>mysql</groupId>
			<artifactId>mysql-connector-java</artifactId>
		</dependency>
	</dependencies>
```

- 配置数据源  
  - 开发阶段建议采用内存数据库H2，无需本地安装任何数据库，且每次服务重启数据库清空，保证干净的表结构。
  - 服务上线或测试阶段，改为传统数据库，比如Mysql

H2数据库参数配置参考：  
```yaml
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

Mysql数据库配置参考：  
```yaml
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1/demo_db?createDatabaseIfNotExist=true&useUnicode=true&characterEncoding=utf-8&autoReconnect=true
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
    hibernate.ddl-auto: update
    hibernate.show-sql: false
```

至此所有配置已经完成，可以进行JPA的开发了。JPA开发请参考IBM的一篇文章[使用Spring Data JPA 简化JPA开发](https://www.ibm.com/developerworks/cn/opensource/os-cn-spring-jpa/index.html)

## 以下简要介绍JPA的查询方式

- Spring Data JPA 可以访问 JPA 命名查询语句。开发者只需要在定义命名查询语句时，为其指定一个符合给定格式的名字，Spring Data JPA 便会在创建代理对象时，使用该命名查询语句来实现其功能。
- 开发者还可以直接在声明的方法上面使用 @Query 注解，并提供一个查询语句作为参数，Spring Data JPA 在创建代理对象时，便以提供的查询语句来实现其功能。

### 命名查询  
常用查询关键字：And,Or,Between, LessThan, GreaterThan, Like,OrderBy,Asc,Desc ...   

| Keyword        | Sample   |  JPQL snippet  |
| --------   | -----  | ----  |
|And          | findByLastnameAndFirstname |  where x.lastname = ?1 and x.firstname = ?2
|Or             | findByLastnameOrFirstname    |where x.lastname = ?1 or x.firstname = ?2
|Is,Equals | findByFirstname,findByFirstnameIs,findByFirstnameEquals | where x.firstname = 1? 
|Between  | findByStartDateBetween | where x.startDate between 1? and ?2 
|LessThan | findByAgeLessThan           | where x.age < ?1 
|LessThanEqual | findByAgeLessThanEqual | where x.age ⇐ ?1
|GreaterThan | findByAgeGreaterThan | where x.age > ?1
|GreaterThanEqual | findByAgeGreaterThanEqual | where x.age >= ?1
|After | findByStartDateAfter | where x.startDate > ?1
|Before | findByStartDateBefore | where x.startDate < ?1
|IsNull  | findByAgeIsNull | where x.age is null
|IsNotNull,NotNull | findByAge(Is)NotNull |  where x.age not null
|Like | findByFirstnameLike | where x.firstname like ?1
| NotLike | findByFirstnameNotLike | where x.firstname not like ?1
| StartingWith | findByFirstnameStartingWith | where x.firstname like ?1 (parameter bound with appended %)
| EndingWith | findByFirstnameEndingWith | where x.firstname like ?1 (parameter bound with prepended %)
| Containing | findByFirstnameContaining | where x.firstname like ?1 (parameter bound wrapped in %)
| OrderBy | findByAgeOrderByLastnameDesc | where x.age = ?1 order by x.lastname desc
| Not | findByLastnameNot | where x.lastname <> ?1
| In | findByAgeIn(Collection<Age> ages) | where x.age in ?1
| NotIn | findByAgeNotIn(Collection<Age> age) | where x.age not in ?1
| True | findByActiveTrue() | where x.active = true
| False | findByActiveFalse() | where x.active = false
| IgnoreCase | findByFirstnameIgnoreCase | where UPPER(x.firstame) = UPPER(?1) 


**常用查询举例**  

```java
List<User> EmailAddressAndLastname(EmailAddress emailAddress, String lastname);

// Enables the distinct flag for the query
List<Person> findDistinctPeopleByLastnameOrFirstname(String lastname, String firstname);

 // Enabling ignoring case for an individual property
List<Person> findByLastnameIgnoreCase(String lastname);
 // Enabling ignoring case for all suitable properties
List<Person> findByLastnameAndFirstnameAllIgnoreCase(String lastname, String firstname);

 // Enabling static ORDER BY for a query
 List<Person> findByLastnameOrderByFirstnameAsc(String lastname);
 List<Person> findByLastnameOrderByFirstnameDesc(String lastname);
  
// Enabling dynamic order for a query
List<User> findByLastname(String lastname, Sort sort);

// 分页（包含排序）
Page<User> findByLastname(String lastname, Pageable pageable);
```

关联对象的属性作为查询条件
```java
Person 中的 Address中有ZipCode，按ZipCode查询
List<Person> findByAddressZipCode(ZipCode zipCode);
// 如果大小写无法区分（比如Person还存在“addressZip”的属性），可以用 "_" 的写法
List<Person> findByAddress_ZipCode(ZipCode zipCode);

```

限制查询条数关键字  first  或  top
```java
User findFirstByOrderByLastnameAsc();
User findTopByOrderByAgeDesc();
List<User> findFirst10ByLastname(String lastname, Sort sort);
```

Count 聚合查询
```java
Long countByLastname(String lastname);
```

删除  delete、remove
```java
Long deleteByLastname(String lastname);
List<User> removeByLastname(String lastname);
```

### @Query 使用方式举例
```java
@Query("select u from User u where u.emailAddress = ?1")
User findByEmailAddress(String emailAddress);

@Query("select u from User u where u.firstname like %?1")
List<User> findByFirstnameEndsWith(String firstname);

@Query("select u from User u where u.firstname like %?1")
Page<User> findByFirstnameEndsWith(String firstname, Pageable pageable);
```

@Query 使用 SpEL 表达式 【entityName】 代替实际的Entity名，优点是Entity改名也不影响

```java
@Query("select u from #{#entityName} u where u.lastname = ?1")
List<User> findByLastname(String lastname);
```

@Query 自定义结果集

```java
@Query("SELECT NEW mypackage.EmployeeDetail(COUNT(e), e.name, e.salary) FROM Employee e GROUP BY e.name, e.salary")
List<EmployeeDetail> findByLastname(String lastname);
```

### JPA动态查询参考QueryDSL官方文档
http://www.querydsl.com/static/querydsl/latest/reference/html/ch02.html#jpa_integration
