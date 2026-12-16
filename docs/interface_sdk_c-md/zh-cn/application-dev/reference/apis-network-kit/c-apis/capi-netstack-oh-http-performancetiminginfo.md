# OH_Http_PerformanceTimingInfo

```c
typedef struct OH_Http_PerformanceTimingInfo {...} OH_Http_PerformanceTimingInfo
```

## 概述

定义HTTP响应各阶段的性能时间信息，时间单位为毫秒（ms）。可通过[OH_Http_GetResponsePerformanceTimingInfo()](capi-http-interceptor-h.md#oh_http_getresponseperformancetiminginfo)接口在拦截器处理函数回调中获取。 <br>取值范围：所有成员变量的类型均为double，时间单位为毫秒（ms），取值范围为大于等于0的实数，实际取值取决于请求耗时。

<!--Device-struct OH_Http_PerformanceTimingInfo {...}--><!--Device-struct OH_Http_PerformanceTimingInfo {...}-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 26.1.0

**相关模块：** [netstack](capi-network-kit-netstack.md)

**所在头文件：** [http_interceptor_type.h](capi-http-interceptor-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| double dnsTiming | 从request请求开始到DNS解析完成的耗时。<br>**起始版本：** 26.1.0<br><!--Device-double dnsTiming--><!--Device-double dnsTiming-End--> |
| double tcpTiming | 从request请求开始到TCP连接完成的耗时。<br>**起始版本：** 26.1.0<br><!--Device-double tcpTiming--><!--Device-double tcpTiming-End--> |
| double tlsTiming | 从request请求开始到TLS握手完成的耗时。<br>**起始版本：** 26.1.0<br><!--Device-double tlsTiming--><!--Device-double tlsTiming-End--> |
| double firstSendTiming | 从request请求开始到即将开始传输数据的耗时。<br>**起始版本：** 26.1.0<br><!--Device-double firstSendTiming--><!--Device-double firstSendTiming-End--> |
| double firstReceiveTiming | 从request请求开始到接收到第一个字节的耗时。<br>**起始版本：** 26.1.0<br><!--Device-double firstReceiveTiming--><!--Device-double firstReceiveTiming-End--> |
| double totalFinishTiming | 从request请求开始到HTTP传输完成的耗时。<br>**起始版本：** 26.1.0<br><!--Device-double totalFinishTiming--><!--Device-double totalFinishTiming-End--> |
| double redirectTiming | 从request请求开始到所有重定向步骤完成的耗时。<br>**起始版本：** 26.1.0<br><!--Device-double redirectTiming--><!--Device-double redirectTiming-End--> |
| double responseHeaderTiming | 从request函数请求开始到响应头接收完成的耗时，由Network Kit在回调时自行计时；未在请求发起时启用响应拦截器时为0。<br>**起始版本：** 26.1.0<br><!--Device-double responseHeaderTiming--><!--Device-double responseHeaderTiming-End--> |
| double responseBodyTiming | 从request函数请求开始到响应体接收完成的耗时，由Network Kit在回调时自行计时；未在请求发起时启用响应拦截器时为0。<br>**起始版本：** 26.1.0<br><!--Device-double responseBodyTiming--><!--Device-double responseBodyTiming-End--> |
| double totalTiming | 从request函数请求开始到拦截器获取响应快照时的时间点的耗时，由Network Kit在回调时自行计时；未在请求发起时启用响应拦截器时为0。<br>**起始版本：** 26.1.0<br><!--Device-double totalTiming--><!--Device-double totalTiming-End--> |


