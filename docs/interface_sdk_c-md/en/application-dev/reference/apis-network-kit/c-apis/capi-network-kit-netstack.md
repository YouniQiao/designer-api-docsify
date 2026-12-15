# netstack

## Overview

Provides C APIs for the HTTP request module.

**System capability**: SystemCapability.Communication.NetStack

**Since**: 11

## Files

| Name | Description |
| -- | -- |
| [net_http_type.h](capi-net-http-type-h.md) | Defines the data structures for the C APIs of the HTTP request module. |
| [net_http.h](capi-net-http-h.md) | Defines the APIs of the HTTP request module. |
| [net_websocket.h](capi-net-websocket-h.md) | Defines the APIs for the websocket client module. |
| [net_websocket_type.h](capi-net-websocket-type-h.md) | Defines the data structure for the C APIs of the WebSocket client module. |
| [http_interceptor_type.h](capi-http-interceptor-type-h.md) | Defines the data structures for the C APIs of the global HTTP interceptor module, including the interceptor request/response header information, HTTP request/response data packet structure, interceptor configuration information, and related enum types and function pointers. |
| [http_interceptor.h](capi-http-interceptor-h.md) | Defines the APIs of the HTTP global interceptor module, which includes read-only interceptors and writable interceptors. With global read-only interceptors, you can monitor all HTTP requests initiated by the application through supported system network components to implement the logging feature. With global writable interceptors, you can add custom logic to modify the request headers, response headers, and response bodies of HTTP requests initiated by the application through supported system network components.<br> - Read-only interceptors are supported since API version 24. Writable interceptors are supported since API version 26.0.0. - **Restrictions on read-only interceptors**: Do not modify the request and response content or release the pointer in a read-only interceptor. Even if you modify the content, the modification will not take effect on the request, but may affect the subsequent read-only interceptors' reading of the data packet content. In addition, setting **OH_ABORT** in a read-only interceptor will not take effect. - **Supported components**: - Read-only interceptors currently support **\@ohos.net.http**, **net_http.h**, **rcp**, and **\@ohos.request.cacheDownload**. - Writable interceptors currently support **\@ohos.net.http** and **net_http.h**.<br> - **Trigger conditions**: - The intermediate process of automatic redirection is not intercepted (only the final response is exposed). - The response when a cache hit occurs is not intercepted (because there is no actual network request). |
| [net_ssl_c_type.h](capi-net-ssl-c-type-h.md) | Defines the data structures for the C APIs of the SSL/TLS certificate chain verification module. |
| [net_ssl_c.h](capi-net-ssl-c-h.md) | Defines C APIs for the SSL/TLS certificate chain verification module. |
