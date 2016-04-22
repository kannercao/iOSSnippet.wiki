## 概述

  北文中心综合业务平台认证授权服务提供了组织机构的管理、机构用户及其角色和权限的管理、交易会员的管理。这些功能都提供了接口给其它服务和第三方开发人员使用，从而提高了功能的扩展性。

1. [版本信息](#版本信息)
1. [通信模式](#通信模式)
1. [请求参数](#请求参数)
1. [返回错误](#返回错误)
1. [HTTP动词](#HTTP动词)
1. [登录认证](#登录认证)

#### 版本信息

  在其它操作前先获取接口的版本号，如果与开发者的不一致，建议暂停使用其它功能。
  
	GET /api/version

#### 通信模式
  
  一般是由客户端向服务请求，服务器处理后将结果返回给客户端。有些情况是客户端提交请求后，服务器需要异步进行处理，处理后的结果需要及时通知给客户端。我们使用了两种通信方式，如下：

	a. 同步请求使用 HTTP。
	b. 页面通知使用 WebSocket。

#### 请求参数
  
  GET 请求参数在URL中，如：

	GET /user/role_list?user_id=1000215

  POST、PATCH,、PUT、DELETE 请求参数都是JSON格式的字符串。例如：

  	POST /user/login, 其参数是：{"name":"felix","password":"xxxxxxxx"} 

  所有请求返回的参数都是 JSON 格式。

#### 返回错误

  这里有两种错误类型：

> * 发送了无效的 JSON 数据参数  
```  
  	HTTP/1.1 400 Bad Request  
    Content-Length: 35  
  
    {"message":"解析JSON错误"}  
```    
> * JSON中含有错误的数据类型或字段  
```  
    HTTP/1.1 422 Unprocessable Entity  
    Content-Length: 40  
  
    {"message":"JSON中有未知的字段或类型"}  
```  
  
#### HTTP动词  
  
  不同的操作将使用不同的HTTP动词。

  动作  | 描述
  ------|-------------------
  GET   |用于获取数据或资源。     
  POST  |用于创建或添加操作。     
  PUT   |用于替换数据或集合。     
  PATCH |用于修改局部属性或数据。 


#### 登录认证

  使用用户名密码进行登录验证，适用于终端应用对该接口的调用；

	POST /user/login  {"name":"felix","password":"xxxxxxxx"}

  使用TOKEN进行操作验证，适用于内部服务或授权的第三方服务对该接口的调用；

    GET /api/authority?access_token=ACCESS_TOKEN






