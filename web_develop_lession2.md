## 前文回顾

### 接口开发

```java
@RestController
public class HelloController {
    @PostMapping("/v1/zoos")
    public RestResponse<Zoo> createZoo(@RequestBody Zoo zoo) {
    	...
        return RestResponse.success(Zoo);
    }

    @GetMapping("/v1/zoos/{id}")
    public RestResponse<Zoo> getZoo(@PathVariable Long id) {
    	...
        return RestResponse.success(zoo);
    }
}
```

### 路由与参数绑定
常用注解：  

- @RestController
- @RequestMapping
- @GetMapping,@PostMapping,@PutMapping,@DeleteMapping
- @PathVariable @RequestParam @RequestBody

## 参数校验
Spring boot 采用JAVA通用的Validate框架进行参数校验，可以满足绝大部分的校验场景，特殊的场景还可以自定义自己的校验逻辑。常用校验注解：

- @NotNull, @NotBlank, @NotEmpty
- @Min, @Max, @DecimalMin, @DecimalMax, @Size
- @Email
- @Pattern

```java
public class Zoo {
    @NotNull
    private Long id;
    @NotBlank
    @Size(min=6, max=20)
    private String name;
}
```

```java
    @PostMapping("/v1/zoos")
    public RestResponse<Zoo> createZoo(@RequestBody @Valid Zoo zoo) {
    	...
        return RestResponse.success(Zoo);
    }
```

## 拦截器与过滤器
过滤器和拦截器在功能方面很类似，但是在实现技术方面却区别很大。  

主要区别： 

- Filter是依赖于Servlet容器，属于Servlet规范的一部分，而拦截器则是独立存在的，可以在任何情况下使用
- Filter的执行由Servlet容器回调完成，而拦截器通常通过动态代理的方式来执行
- Filter的生命周期由Servlet容器管理，而拦截器则可以通过IoC容器来管理，因此可以通过注入等方式来获取其他Bean的实例，因此使用会更方便

定义Filter非常简单，两个步骤：  
1. 实现Filter接口
2. 注册Filter

```java
public class LogCostFilter implements Filter {
    @Override
    public void init(FilterConfig filterConfig) throws ServletException {
 
    }
 
    @Override
    public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain filterChain) throws IOException, ServletException {
        long start = System.currentTimeMillis();
        filterChain.doFilter(servletRequest,servletResponse);
        System.out.println("Execute cost="+(System.currentTimeMillis()-start));
    }
 
    @Override
    public void destroy() {
 
    }
}
```

```java
@Configuration
public class FilterConfig {
 
    @Bean
    public FilterRegistrationBean registFilter() {
        FilterRegistrationBean registration = new FilterRegistrationBean();
        registration.setFilter(new LogCostFilter());
        registration.addUrlPatterns("/*");
        registration.setName("LogCostFilter");
        registration.setOrder(1);
        return registration;
    }
}
```

拦截器的配置也是两步:  
1. 实现拦截器
2. 注册拦截器

```java
public class LogCostInterceptor implements HandlerInterceptor {
    long start = System.currentTimeMillis();
    @Override
    public boolean preHandle(HttpServletRequest httpServletRequest, HttpServletResponse httpServletResponse, Object o) throws Exception {
        start = System.currentTimeMillis();
        return true;
    }
 
    @Override
    public void postHandle(HttpServletRequest httpServletRequest, HttpServletResponse httpServletResponse, Object o, ModelAndView modelAndView) throws Exception {
        System.out.println("Interceptor cost="+(System.currentTimeMillis()-start));
    }
 
    @Override
    public void afterCompletion(HttpServletRequest httpServletRequest, HttpServletResponse httpServletResponse, Object o, Exception e) throws Exception {
    }
}
```

```java
@Configuration
public class InterceptorConfig extends WebMvcConfigurerAdapter {
 
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new LogCostInterceptor()).addPathPatterns("/**");
        super.addInterceptors(registry);
    }
}
```

## 属性配置
开发的过程中，我经常需要自定义一些配置, 在application.properties中：  

```
com.demo.title=helloworld
```

如何获取配置的值， 两种方式：    

```
    @Value("$(com.demo.title)")
    private String title;
```
```
@ConfigurationProperties(prefix="com.demo")
public class MyProperties {
    private String title;
}
```

## 日志输出
配置输出的地址和输出级别  

```
logging.path=/user/local/log
logging.level.com.favorites=DEBUG
logging.level.org.springframework.web=INFO
logging.level.org.hibernate=ERROR
```

## 数据库操作
这里重点讲述 Mysql、spring data jpa 的使用，其中 Mysql 就不用说了大家很熟悉。Jpa 是利用 Hibernate 生成各种自动化的增删改查操作。

### 1. 添加依赖

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<!-- 测试环境或生产环境采用mysql --> 
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
</dependency>
<!-- 开发环境建议采用H2 --> 
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
</dependency>
```

### 2. 添加配置

开发环境通常采用内存数据库H2  

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:core_db;MVCC=TRUE;LOCK_TIMEOUT=10000
    driver-class-name: org.h2.Driver
    username: sa
    password: 
    test-while-idle: true
    max-wait-millis: 30000
    validation-query: 'SELECT 1'
    time-between-eviction-runs-millis: 20000
    min-evictable-idle-time-millis: 28700
  jpa:
    database-platform: org.hibernate.dialect.H2Dialect
    hibernate.ddl-auto: create-drop
    hibernate.show-sql: true
```

测试或生产环境通常采用mysql数据库  

```yaml
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3306/demo_db?createDatabaseIfNotExist=true&useUnicode=true&characterEncoding=utf-8&autoReconnect=true
    driver-class-name: com.mysql.jdbc.Driver
    username: test
    password: test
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

hibernate.ddl-auto有四个值：

- create
每次加载 hibernate 时都会删除上一次的生成的表，然后根据你的 model 类再重新来生成新表，哪怕两次没有任何改变也要这样执行，这就是导致数据库表数据丢失的一个重要原因。
- create-drop
每次加载 hibernate 时根据 model 类生成表，但是 sessionFactory 一关闭,表就自动删除。
- update
最常用的属性，第一次加载 hibernate 时根据 model 类会自动建立起表的结构（前提是先建立好数据库），以后加载 hibernate 时根据 model 类自动更新表结构，即使表结构改变了但表中的行仍然存在不会删除以前的行。要注意的是当部署到服务器后，表结构是不会被马上建立起来的，是要等应用第一次运行起来后才会。
- validate
每次加载 hibernate 时，验证创建数据库表结构，只会和数据库中的表进行比较，不会创建新表，但是会插入新值。

### 3. 定义实体类和Repository

```java
@Entity
public class User implements Serializable {

	private static final long serialVersionUID = 1L;
	@Id
	@GeneratedValue
	private Long id;
	@Column(nullable = false, unique = true)
	private String userName;
	@Column(nullable = false)
	private String passWord;
	@Column(nullable = false, unique = true)
	private String email;
	@Column(nullable = true, unique = true)
	private String nickName;
	@Column(nullable = false)
	private String regTime;

	//省略getter settet方法、构造方法
}
```

```java
public interface UserRepository extends JpaRepository<User, Long> {
    User findByUserName(String userName);
    User findByUserNameOrEmail(String username, String email);
}
```

## Spring Boot Jpa
Jpa (Java Persistence API) 是 Sun 官方提出的 Java 持久化规范。它为 Java 开发人员提供了一种对象/关联映射工具来管理 Java 应用中的关系数据。它的出现主要是为了简化现有的持久化开发工作和整合 ORM 技术，结束现在 Hibernate，TopLink，JDO 等 ORM 框架各自为营的局面。

值得注意的是，Jpa是在充分吸收了现有 Hibernate，TopLink，JDO 等 ORM 框架的基础上发展而来的，具有易于使用，伸缩性强等优点。从目前的开发社区的反应上看，Jpa 受到了极大的支持和赞扬，其中就包括了 Spring 与 EJB3. 0的开发团队。

### 基本查询
基本查询也分为两种，一种是 Spring Data 默认已经实现，一种是根据查询的方法来自动解析成 SQL。

**默认实现:**  
默认预先生成了一些基本的CURD的方法，通过继承基类来实现。常用基类包括：  
- Repository
- CrudRepository
- PagingAndSortingRepository
- JpaRepository

默认方法举例：  

```java
public interface UserRepository extends JpaRepository<User, Long> {
}
```

```java
@Test
public void testBaseQuery() throws Exception {
    User user=new User();
    userRepository.findAll();
    userRepository.findOne(1l);
    userRepository.save(user);
    userRepository.delete(user);
    userRepository.count();
    userRepository.exists(1l);
    // ...
}
```

**自定义简单查询:**  
自定义的简单查询就是根据方法名来自动生成 SQL，主要的语法是`findXXBy`

```java
User findByUserName(String userName);
```

也使用一些加一些关键字`And`、`Or`
```java
User findByUserNameOrEmail(String username, String email);
```

修改、删除、统计也是类似语法
```java
Long deleteById(Long id);
Long countByUserName(String userName)
```

常用查询关键字：`And`,`Or`,`Between`, `LessThan`, `GreaterThan`,`Like`,`OrderBy`,`Asc`,`Desc` ...   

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

### 复杂查询
在实际的开发中我们需要用到分页、筛选、连表等查询的时候就需要特殊的方法或者自定义 SQL。

**分页查询**  
分页查询在实际使用中非常普遍了，Spring Boot Jpa 已经帮我们实现了分页的功能，在查询的方法中，需要传入参数`Pageable` ,当查询中有多个参数的时候`Pageable`建议做为最后一个参数传入

```java
Page<User> findALL(Pageable pageable);
Page<User> findByUserName(String userName,Pageable pageable);
```

`Pageable` 是 Spring 封装的分页实现类，使用的时候需要传入页数、每页条数和排序规则

```java
@Test
public void testPageQuery() throws Exception {
    int page=1,size=10;
    Sort sort = new Sort(Direction.DESC, "id");
    Pageable pageable = new PageRequest(page, size, sort);
    userRepository.findALL(pageable);
    userRepository.findByUserName("testName", pageable);
}
```

**限制查询**  
有时候我们只需要查询前N个元素，或者支取前一个实体:

```java
User findFirstByOrderByLastnameAsc();
User findTopByOrderByAgeDesc();
Page<User> queryFirst10ByLastname(String lastname, Pageable pageable);
List<User> findFirst10ByLastname(String lastname, Sort sort);
List<User> findTop10ByLastname(String lastname, Pageable pageable);
```

**自定义SQL查询**  
大部分的 SQL 都可以根据方法名定义的方式来实现，但是由于某些原因我们想使用自定义的 SQL 来查询. 在 SQL 的查询方法上面使用`@Query`注解，如涉及到删除和修改在需要加上`@Modifying`

```java
@Modifying
@Query("update User u set u.userName = ?1 where u.id = ?2")
int modifyByIdAndUserId(String  userName, Long id);
    
@Transactional
@Modifying
@Query("delete from User where id = ?1")
void deleteByUserId(Long id);

@Query("select u from User u where u.emailAddress = ?1")
User findByEmailAddress(String emailAddress);
```

**自定义SQL native查询**  
上面的自定义查询，依然是基于model定义来写SQL，如果有些多对多关系表必须显示查询，就得采用本地SQL方式。写法跟纯SQL语句没有任何区别。

```java
@Query("select * from user u where u.email_address = ?1", nativeQuery = true)
User findByEmailAddress(String emailAddress);

// 带分页的查询
@Query(value = "select * from user u where u.email_address = ?1",
       countQuery = "select count(*) from user u where u.email_address = ?1", nativeQuery = true)
User findByEmailAddress(String emailAddress, Pageable page);
```

**多表查询**  
多表查询 Spring Boot Jpa 中有两种实现方式，第一种是利用 Hibernate 的级联查询来实现，第二种是创建一个结果集的接口来接收连表查询后的结果，这里主要介绍第二种方式。

首先需要定义一个结果集的接口类  
```java
public interface HotelSummary {

    City getCity();

    String getName();

    Double getAverageRating();

    default Integer getAverageRatingRounded() {
        return getAverageRating() == null ? null : (int) Math.round(getAverageRating());
    }

}
```

查询的方法返回类型设置为新创建的接口  
```java
@Query("select h.city as city, h.name as name, avg(r.rating) as averageRating "
        - "from Hotel h left outer join h.reviews r where h.city = ?1 group by h")
Page<HotelSummary> findByCity(City city, Pageable pageable);

@Query("select h.name as name, avg(r.rating) as averageRating "
        - "from Hotel h left outer join h.reviews r  group by h")
Page<HotelSummary> findByCity(Pageable pageable);
```

### 动态查询 QueryDSL下节课继续。。。

## 参考文档
[Spring Data JPA 官方文档](https://docs.spring.io/spring-data/jpa/docs/2.1.8.RELEASE/reference/html)


