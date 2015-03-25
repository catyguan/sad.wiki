# 基于ServiceCall开发和使用服务 - JAVA SDK

## SDK包说明

SDK采用Maven进行包管理

### 说明、版本及依赖

- bma.servicecall-core-1.0.0 -- 公用代码包。无其他包的依赖
- bma.servicecall-boot-1.0.0 -- 服务整合和启动的相关代码包  
 - 依赖core
 - 依赖spring-context
- bma.servicecall-httpclient-1.0.0 -- HTTP通信协议的客户端代码包  
 - 依赖core
 - 依赖jackson
 - 依赖httpcomponents-httpclient
- bma.servicecall-httpserver-1.0.0 -- HTTP通信协议的服务端代码包  
 - 依赖core
 - 依赖boot
 - 依赖jackson
 - 依赖netty
- bma.servicecall-sockclient-1.0.0 -- SOCKET通信协议的客户端代码包  
 - 依赖core
 - 依赖sockcore
- bma.servicecall-sockcore-1.0.0 -- SOCKET通信协议的编码代码包  
 - 依赖core
- bma.servicecall-sockserver-1.0.0 -- SOCKET通信协议的编码代码包  
 - 依赖core
 - 依赖boot
 - 依赖sockcore
 - 依赖netty

### 场景说明

傻瓜式：可以直接使用bma.servicecall-all-1.0.0

客户端：根据需要支持的不同通信协议，使用bma.servicecall-httpclient-1.0.0或bma.servicecall-sockclient-1.0.0

服务端：根据部署支持的不同通信协议，使用bma.servicecall-httpserver-1.0.0或bma.servicecall-sockserver-1.0.0

## 通用开发说明

### 调试信息

可采用以下初次化代码设置输出调试信息到JDK的Logger体系
````java
Debuger.init(new JDKLogger("test"));
````

如果需要采用其他的调试信息输出方法，只需要实现bma.servicecall.core.ServiceCallLogger接口即可

## 客户端开发说明

## 服务端开发说明

## 服务端部署说明
