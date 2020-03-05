- 去初始化一个[demo工程](http://10.4.126.208:9090/webapp)  
![create-webapp](uploads/c12473b06b3cf1ecbcaac8da77ae0c36/create-webapp.jpg)
- 解压缩tar文件，Eclipse导入maven工程
- 添加一个controller   
```java
import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import com.neusoft.tq.framework.web.response.RestResponse;
import io.swagger.annotations.Api;

/**
 * Demo测试接口
 */
@RestController
@RequestMapping("/api/demo")
@Api(tags = {"Demo API" })
public class DemoController {

    @GetMapping(value = "/hello", produces=MediaType.APPLICATION_JSON_VALUE)
    public RestResponse<String> get() {
        return RestResponse.success("Hello, Spring world.");
    }

}
```  
- 运行服务，选择Application.java文件，右键执行 Run As -> Java Application
- 访问服务，测试api/demo/hello接口
```
1. 通过swagger动态文档方式访问， https://localhost:8443/swagger-ui.html
2. 直接浏览器访问， https://localhost:8443/api/demo/hello

```
  
**至此， 一个最简单的Web工程就搭建完成了，后续会陆续给该工程添加其它组件，逐步搭建一个功能完备的WEB工程。**