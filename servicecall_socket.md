# ServiceCall的Socket通信协议

## 服务接口的地址形式

地址的Type为socket

地址的API为具体的一个格式符号，格式如下
[SOCKET类型]:[主机地址]:[端口]:[服务名称]:[方法名称]

* SOCKET类型 —— tcp, tcp4, tcp6, udp, udp4, udp6, unix
* 主机地址 —— 形式可以为IP，域名或unix路径
* 端口 —— unix类型，可以不设置
* 在实际的使用过程中，可以采用占位符（$SNAME$, $MNAME$）定义通用的服务接口API

例如： tcp:127.0.0.1:8080:test:hello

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
