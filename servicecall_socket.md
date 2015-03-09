# ServiceCall的Socket通信协议

## 服务接口的地址形式

地址的Type为http

地址的API为具体的一个URL（字符串）

在实际的使用过程中，可以采用占位符（$SNAME$, $MNAME$）定义通用的服务接口URL

如：采用 http://api.myhost.com/$SNAME$/$MNAME$.php 调用test服务的hello方法接口，实际访问的URL为  http://api.myhost.com/test/hello.php

## 数据类型处理

二进制数据需要转换为HEX类型的字符串

## 请求协议

使用HTTP 1.1 协议进行传输，并兼容HTTP协议的其它版本，使用POST方式请求。如果请求数据和上下文数据比较小的时候，也可以采用GET方法请求。

请求数据通过名为q的参数进行传递，采用JSON格式进行编码

上下文数据通过名为c的参数进行传递，采用JSON格式进行编码

content-type采用application/x-www-form-urlencoded编码

## 响应协议

应答使用标准的http协议返回，支持gzip压缩

应答数据采用JSON格式进行编码，编码后通过http body方式返回

## 回调请求协议

和上述协议一致

## 具体案例
