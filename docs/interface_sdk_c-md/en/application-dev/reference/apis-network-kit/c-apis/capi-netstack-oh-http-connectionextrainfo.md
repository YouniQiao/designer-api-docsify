# OH_Http_ConnectionExtraInfo

```c
typedef struct OH_Http_ConnectionExtraInfo {...} OH_Http_ConnectionExtraInfo
```

## Overview

Defines the extra connection information of an HTTP response, same fields as the connectionExtraInfo of @ohos.net.http HttpResponse.

<!--Device-struct OH_Http_ConnectionExtraInfo {...}--><!--Device-struct OH_Http_ConnectionExtraInfo {...}-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 26.1.0

**Related module**: [netstack](capi-network-kit-netstack.md)

**Header file**: [http_interceptor_type.h](capi-http-interceptor-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| char networkProtocolName[32] | Network protocol name of the connection, such as "HTTP/1.1", "HTTP/2" or "HTTP/3". Empty string if unknown.<br>**Since**: 26.1.0<br><!--Device-char networkProtocolName[32]--><!--Device-char networkProtocolName[32]-End--> |
| int32_t tlsVersion | TLS version of the connection, see Http_TlsVersion.<br>**Since**: 26.1.0<br><!--Device-int32_t tlsVersion--><!--Device-int32_t tlsVersion-End--> |
| char cipherSuite[64] | IANA standard name of the negotiated cipher suite, such as "TLS_AES_256_GCM_SHA384". Empty string if unknown or the connection is not protected by TLS.<br>**Since**: 26.1.0<br><!--Device-char cipherSuite[64]--><!--Device-char cipherSuite[64]-End--> |
| char localAddress[48] | Local IP address of the connection. Empty string if unknown.<br>**Since**: 26.1.0<br><!--Device-char localAddress[48]--><!--Device-char localAddress[48]-End--> |
| char remoteAddress[48] | Remote IP address of the connection. Empty string if unknown.<br>**Since**: 26.1.0<br><!--Device-char remoteAddress[48]--><!--Device-char remoteAddress[48]-End--> |
| int32_t localPort | Local port of the connection, -1 if unknown.<br>**Since**: 26.1.0<br><!--Device-int32_t localPort--><!--Device-int32_t localPort-End--> |
| int32_t remotePort | Remote port of the connection, -1 if unknown.<br>**Since**: 26.1.0<br><!--Device-int32_t remotePort--><!--Device-int32_t remotePort-End--> |
| int32_t isReusedConnection | Whether the connection is reused, 1 for true and 0 for false.<br>**Since**: 26.1.0<br><!--Device-int32_t isReusedConnection--><!--Device-int32_t isReusedConnection-End--> |
| int32_t isProxyConnection | Whether a proxy is used for the connection, 1 for true and 0 for false.<br>**Since**: 26.1.0<br><!--Device-int32_t isProxyConnection--><!--Device-int32_t isProxyConnection-End--> |
| int32_t isCacheHit | Whether the response is hit from cache, 1 for true and 0 for false.<br>**Since**: 26.1.0<br><!--Device-int32_t isCacheHit--><!--Device-int32_t isCacheHit-End--> |
| int32_t redirectCount | The redirect count of the request.<br>**Since**: 26.1.0<br><!--Device-int32_t redirectCount--><!--Device-int32_t redirectCount-End--> |


