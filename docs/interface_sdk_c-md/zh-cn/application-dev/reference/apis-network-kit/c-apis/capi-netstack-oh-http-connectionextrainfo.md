# OH_Http_ConnectionExtraInfo

```c
typedef struct OH_Http_ConnectionExtraInfo {...} OH_Http_ConnectionExtraInfo
```

## 概述

定义HTTP响应的扩展连接信息，包括网络协议、TLS版本、加密套件、IP地址和端口、连接复用、代理及重定向等信息。 <br>可通过[OH_Http_GetResponseConnectionExtraInfo()](capi-http-interceptor-h.md#oh_http_getresponseconnectionextrainfo)接口在拦截器处理函数回调中获取。发生重定向时，上述连接信息为最终一跳连接的信息。

<!--Device-struct OH_Http_ConnectionExtraInfo {...}--><!--Device-struct OH_Http_ConnectionExtraInfo {...}-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 26.1.0

**相关模块：** [netstack](capi-network-kit-netstack.md)

**所在头文件：** [http_interceptor_type.h](capi-http-interceptor-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| char networkProtocolName[32] | 网络协议名称，例如HTTP/1.1、HTTP/2、HTTP/3或Unknown/Non-HTTP。<br>**起始版本：** 26.1.0<br><!--Device-char networkProtocolName[32]--><!--Device-char networkProtocolName[32]-End--> |
| int32_t tlsVersion | TLS版本，详情请参考[OH_Http_TlsVersion](capi-http-interceptor-type-h.md#oh_http_tlsversion)枚举定义。明文HTTP连接时为[OH_HTTP_TLS_VERSION_DEFAULT](capi-http-interceptor-type-h.md#oh_http_tlsversion)。<br>**起始版本：** 26.1.0<br><!--Device-int32_t tlsVersion--><!--Device-int32_t tlsVersion-End--> |
| char cipherSuite[64] | 协商的加密套件的IANA标准名称，例如“TLS_AES_128_GCM_SHA256”。明文HTTP连接时为空字符串。<br>**起始版本：** 26.1.0<br><!--Device-char cipherSuite[64]--><!--Device-char cipherSuite[64]-End--> |
| char localAddress[48] | 本地IP地址，无法连接时为空字符串。<br>**起始版本：** 26.1.0<br><!--Device-char localAddress[48]--><!--Device-char localAddress[48]-End--> |
| char remoteAddress[48] | 远端IP地址，无法连接时为空字符串。使用代理连接时，该字段返回代理服务器的IP地址，可结合 isProxyConnection 判断。<br>**起始版本：** 26.1.0<br><!--Device-char remoteAddress[48]--><!--Device-char remoteAddress[48]-End--> |
| int32_t localPort | 本地端口，无法连接时为-1。<br>**起始版本：** 26.1.0<br><!--Device-int32_t localPort--><!--Device-int32_t localPort-End--> |
| int32_t remotePort | 远端端口，无法连接时为-1。<br>**起始版本：** 26.1.0<br><!--Device-int32_t remotePort--><!--Device-int32_t remotePort-End--> |
| int32_t isReusedConnection | 连接是否复用。1表示复用，0表示未复用。<br>**起始版本：** 26.1.0<br><!--Device-int32_t isReusedConnection--><!--Device-int32_t isReusedConnection-End--> |
| int32_t isProxyConnection | 是否使用代理连接。1表示使用代理，0表示未使用代理。<br>**起始版本：** 26.1.0<br><!--Device-int32_t isProxyConnection--><!--Device-int32_t isProxyConnection-End--> |
| int32_t isCacheHit | 响应是否命中缓存。1表示命中缓存，0表示未命中缓存。由于缓存命中的响应不会被拦截，当前该字段固定为0。<br>**起始版本：** 26.1.0<br><!--Device-int32_t isCacheHit--><!--Device-int32_t isCacheHit-End--> |
| int32_t redirectCount | 请求的重定向次数。<br>**起始版本：** 26.1.0<br><!--Device-int32_t redirectCount--><!--Device-int32_t redirectCount-End--> |


