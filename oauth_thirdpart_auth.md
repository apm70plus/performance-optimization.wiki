## 技术方案
平台基于OAuth2.0标准授权流程，让平台用户使用平台身份安全登录第三方应用。用户登录第三方应用后，第三方可以获取到用户的接口调用凭证（access_token），通过access_token可以调用平台用户授权内的接口，获取用户开放的信息。

## 前期准备

**客户端依赖** 

- 目前移动应用上的平台登录只提供原生登录方式，需要用户安装平台客户端。
- 若用户手机未安装平台客户端时，需引导用户下载安装平台客户端。

**第三方应用接入平台**  

第三方应用需要在平台注册应用，获得相应的AppID和AppSecret，且通过审核后，可开始接入流程。
注册信息包括：
- 应用名称
- 应用图标
- App包名  

注册通过后，AppId和AppSecret是第三方服务的身份凭证，第三方需要妥善保管，不要泄漏。通过AppId和AppSecret可以获取AccessToken用来访问平台对第三方开放的接口。

## 遗留问题

1. 用户授权的第三方可访问接口，尚未整理  
2. APP之间拉起的方式，具体传参，需要协调，落实

## 平台授权登录流程

- 平台 OAuth2.0授权登录目前支持authorization_code模式，适用于拥有server端的应用授权。
- 登录方式包含两个场景： 
  - 平台应用通过连接方式调起第三方应用，并授权登录
  - 第三方应用主动发起平台应用授权登录  

两种场景整体流程几乎一致，只是流程的发起方不同，具体区别可通过流程时序图了解。

### 场景一，平台应用通过连接方式调起第三方应用，并授权登录  

授权登录时序图：

![oauth-authorization-1](https://raw.githubusercontent.com/wiki/apm70plus/performance-optimization/uploads/116f665baec61b09c9f8989ba5372e25/oauth-authorization-1.png)

**步骤详解**
- 第一步，平台用户点击第三方应用连接，平台客户端（先检查第三方客户端是否已安装，未安装先引导用户安装）携带第三方app信息访问平台服务端，申请OAuth2.0授权

- 第二步，判断用户短期内是否已授权？
  - 若用户从未授权过或已超出授权有效期（30天），则需要用户授权。服务端返回第三方应用权限信息，平台客户端弹出用户授权页面，用户确认授权，客户端携带appid和授权范围到服务端再次申请OAuth2.0授权。 （服务端会记录用户授权，有效期30天）
  - 若用户已授权过，且在授权有效期内，跳过用户授权交互过程，直接返回授权临时票据code

- 第三步，服务端返回授权临时票据code，平台客户端携带授权临时票据code拉起第三方应用APP（拉起方式要和APP开发人员协定）

- 第四步，第三方应用APP携带票据code，调用第三方Server接口进行平台授权认证

- 第五步，第三方Server携带code、appid、appsecret获取access_token  
 
```
https://api.ekyc.com/ts/oauth2/access_token?appid=APPID&secret=SECRET&code=CODE&grant_type=authorization_code
```

**参数说明**
  
| 参数 | 是否必须 | 说明 |
| ------ | ------ |------ |
| appid | 是 | 应用唯一标识 |
| secret | 是 | 应用密钥AppSecret |
| code | 是 | 授权临时票据code |
| grant_type | 是 | 授权类型authorization_code |

**返回说明**  
正确返回结果：  
```
{ 
  "data": {
    "access_token":"ACCESS_TOKEN",
    "expires":7200,
    "refresh_token":"REFRESH_TOKEN",
    "userid":"USERID",
    "scope":"SCOPE"
  }
}
```

| 参数 | 说明 |
| ------ | ------ |
| access_token | 接口调用凭证 |
| expires | access_token接口调用凭证超时时间，单位（秒） |
| refresh_token | 用户刷新access_token |
| userid | 用户唯一标识 |
| scope | 用户授权的作用域 |

错误返回样例：  

```
{
  "error": {
    "code":"401",
    "message":"invalid client"
  }
}
```

**刷新access_token有效期**

access_token是调用授权关系接口的调用凭证，由于access_token有效期（目前为2个小时）较短，当access_token超时后，可以使用refresh_token进行刷新，refresh_token拥有较长的有效期（30天），当refresh_token失效的后，需要用户重新授权。

请求以下链接进行refresh_token  
```
https://api.ekyc.com/ts/oauth2/refresh_token?appid=APPID&grant_type=refresh_token&refresh_token=REFRESH_TOKEN
```

**参数说明**

| 参数 | 是否必须 | 说明 |
| ------ | ------ |------ |
| appid | 是 | 应用唯一标识 |
| grant_type | 是 | 固定字符串“refresh_token” |
| refresh_token | 是 | 通过access_token获取到的refresh_token参数 |

**返回说明**  
正确返回结果：  
```
{ 
  "data": {
    "access_token":"ACCESS_TOKEN",
    "expires":7200,
    "refresh_token":"REFRESH_TOKEN",
    "scope":"SCOPE"
  }
}
```

错误返回样例：  

```
{
  "error": {
    "code":"401",
    "message":"invalid refresh_token"
  }
}
```

**第六步，通过参数userid加上access_token调用接口，获取用户基本信息**  
获取access_token后，进行接口调用，有以下前提：  

access_token有效且未超时；  
已授权给第三方应用帐号相应接口作用域（scope）。  
对于接口作用域（scope），能调用的接口有以下：  

| 授权作用域（scope） | 接口 | 接口说明 |
| ------ | ------ |------ |
| tapi_base | /ts/oauth2/access_token |通过appid，appsecrete，授权code 换取access_token、refresh_token和已授权scope |
| 无 | /ts/oauth2/refresh_token |刷新或续期access_token | 
| 无 | /ts/auth |检查access_token有效性 | 
| tsapi_userinfo | /t/userinfo |获取用户个人信息 | 
| tsapi_super | api待整理... |获取用户所有信息 |

请求以下链接获取用户的个人信息 
```
https://api.ekyc.com/ts/userinfo?access_token=ACCESS_TOKEN&userid=USERID
```

**参数说明**

| 参数 | 是否必须 | 说明 |
| ------ | ------ |------ |
| access_token | 是 | 调用凭证 |
| userid | 是 | 用户唯一标识 |

**返回说明**  
正确返回结果：  
```
{ 
  "data": {
    "userId":"USER_ID",
    "mobile":"MOBILE"
    "name":"NAME",
    "sex":"SEX"
  }
}
```

错误返回样例：  

```
{
  "error": {
    "code":"401",
    "message":"invalid code"
  }
}
```

----

### 场景二，第三方应用主动发起平台应用授权登录 

该场景流程与第一种场景的整体流程类似，只是流程的发起方不同。

授权登录时序图：  

![oauth-authorization-2](https://raw.githubusercontent.com/wiki/apm70plus/performance-optimization/uploads/116f665baec61b09c9f8989ba5372e25/oauth-authorization-2.png)

**步骤详解**  

- 第一步：平台用户打开第三方应用，选择平台登录方式。 第三方应用拉起平台客户端，带appid信息申请授权登录  

- 第二步：若平台客户端尚未登录或注册的，先注册登录，本地已登录的，直接跳过第二步

- 第三步：平台客户端携带第三方appid信息访问平台服务端，申请OAuth2.0授权

后面流程与场景一完全相同，参考场景一