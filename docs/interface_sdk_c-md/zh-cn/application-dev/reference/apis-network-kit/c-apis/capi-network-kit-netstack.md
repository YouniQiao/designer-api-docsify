# netstack

## 概述

提供HTTP客户端模块的C接口。

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 11

## 文件汇总

| 名称 | 描述 |
| -- | -- |
| [net_http_type.h](capi-net-http-type-h.md) | 定义HTTP请求模块的C接口需要的数据结构。 |
| [net_http.h](capi-net-http-h.md) | 定义HTTP请求模块的C接口。 |
| [net_websocket.h](capi-net-websocket-h.md) | 定义WebSocket客户端模块的接口。 |
| [net_websocket_type.h](capi-net-websocket-type-h.md) | 定义WebSocket客户端模块的C接口需要的数据结构。 |
| [http_interceptor_type.h](capi-http-interceptor-type-h.md) | 为HTTP全局拦截器模块提供C接口的数据结构定义，包含拦截器的请求/响应头信息、HTTP请求/响应数据包结构、拦截器配置信息以及相关的枚举类型和函数指针。 |
| [http_interceptor.h](capi-http-interceptor-h.md) | 定义HTTP全局拦截器模块的接口，分为只读拦截器与可修改拦截器两类。 通过全局只读拦截器，开发者可以监控应用内部通过所支持的系统网络组件发起的所有HTTP请求，实现日志记录功能。 通过全局可修改拦截器，开发者可以添加自定义逻辑，修改应用内部通过所支持的系统网络组件发起的HTTP请求的请求头、响应头和响应体。<br> - 只读拦截器自API版本24起支持，可修改拦截器自API版本26.0.0起支持。 - **只读拦截器限制**：请勿在只读拦截器中修改请求和响应内容或释放指针。即使修改内容，也不会对请求生效， 但可能影响后续只读拦截器读取数据包内容。此外，在只读拦截器中设置**OH_ABORT**不会生效。 - **支持的组件**： - 只读拦截器当前支持**\@ohos.net.http**、**net_http.h**、**rcp**和**\@ohos.request.cacheDownload**。 - 可修改拦截器当前支持**\@ohos.net.http**和**net_http.h**。<br> - **触发条件**： - 不拦截自动重定向的中间过程（仅暴露最终响应）。 - 不拦截缓存命中时的响应（因无实际的网络请求）。 |
| [net_ssl_c_type.h](capi-net-ssl-c-type-h.md) | 定义SSL/TLS证书链校验模块的C接口需要的数据结构。 |
| [net_ssl_c.h](capi-net-ssl-c-h.md) | 定义SSL/TLS证书链校验模块C接口数据结构。 |
