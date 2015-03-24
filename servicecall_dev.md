# 基于ServiceCall开发和使用服务

## SDK说明

* [GoLang SDK](servicecall_go_sdk)
* [Java SDK](servicecall_java_sdk)

## 用例

### 基本使用场景

#### 场景：加法

##### 需求

返回2个整型(int)相加结果

##### 接口协议

参数: a:int , b:int  
响应: Data:int

##### 实现范例

* [GoLang](servicecall_add_go)
* [Java](servicecall_add_java)

### 事务场景

#### 场景：2步登录

##### 需求

客户端首先通过服务端获取登录令牌，然后根据用户名和令牌进行登录，最后登录成功的话获取用户编号

##### 接口协议

* 第一步：获取令牌
> 参数: 无  
> 响应: Key:string

* 第二步：登录
> 参数: User:string, Password:string  
> 响应: Done:bool, UID:int, Why:string

##### 实现范例

* [GoLang](servicecall_login_go)
* [Java](servicecall_login_java)

### 异步场景

##### 需求

服务端接收请求后，异步处理（睡眠一定时间）后再响应客户端

##### 接口协议

参数: sleep:int=3  
响应: Word:string

##### 实现范例

* [GoLang](servicecall_async_go)
* [Java](servicecall_async_java)

