# ConnectionExtraInfo

```TypeScript
export interface ConnectionExtraInfo
```

HTTP请求交互的详细信息。

**起始版本：** 24

<!--Device-http-export interface ConnectionExtraInfo--><!--Device-http-export interface ConnectionExtraInfo-End-->

**系统能力：** SystemCapability.Communication.NetStack

## 导入模块

```TypeScript
import { http } from '@kit.NetworkKit';
```

## cipherSuite

```TypeScript
cipherSuite?: CipherSuite
```

request请求过程中的加密套件。只有当使用TLS协议时返回相应的加密套件。

**类型：** [CipherSuite](arkts-network-http-ciphersuite-t.md)

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectionExtraInfo-cipherSuite?: CipherSuite--><!--Device-ConnectionExtraInfo-cipherSuite?: CipherSuite-End-->

**系统能力：** SystemCapability.Communication.NetStack

## isCacheHit

```TypeScript
isCacheHit: boolean
```

request请求过程中是否命中本地缓存。true表示命中本地缓存，false表示未命中本地缓存。

**类型：** boolean

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectionExtraInfo-isCacheHit: boolean--><!--Device-ConnectionExtraInfo-isCacheHit: boolean-End-->

**系统能力：** SystemCapability.Communication.NetStack

## isProxyConnection

```TypeScript
isProxyConnection: boolean
```

request请求过程中是否使用代理。true表示使用代理，false表示未使用代理。

**类型：** boolean

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectionExtraInfo-isProxyConnection: boolean--><!--Device-ConnectionExtraInfo-isProxyConnection: boolean-End-->

**系统能力：** SystemCapability.Communication.NetStack

## isReusedConnection

```TypeScript
isReusedConnection: boolean
```

request请求过程中是否复用连接。true表示新建连接，false表示复用连接。

**类型：** boolean

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectionExtraInfo-isReusedConnection: boolean--><!--Device-ConnectionExtraInfo-isReusedConnection: boolean-End-->

**系统能力：** SystemCapability.Communication.NetStack

## localAddress

```TypeScript
localAddress: string
```

request请求过程中的客户端IP地址。

**类型：** string

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectionExtraInfo-localAddress: string--><!--Device-ConnectionExtraInfo-localAddress: string-End-->

**系统能力：** SystemCapability.Communication.NetStack

## localPort

```TypeScript
localPort: number
```

request请求过程中的客户端端口，取值范围[1, 65535]。

**类型：** number

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectionExtraInfo-localPort: int--><!--Device-ConnectionExtraInfo-localPort: int-End-->

**系统能力：** SystemCapability.Communication.NetStack

## networkProtocolName

```TypeScript
networkProtocolName: string
```

[request](arkts-network-http-httprequest-i.md#request-1)请求过程中的HTTP协议版本，如'HTTP/1.0'，'HTTP/1.1'，'HTTP/2'，'HTTP/2 over TLS'，'HTTP/3'，'Unknown/Non-HTTP'等。

**类型：** string

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectionExtraInfo-networkProtocolName: string--><!--Device-ConnectionExtraInfo-networkProtocolName: string-End-->

**系统能力：** SystemCapability.Communication.NetStack

## receivedTotalBytes

```TypeScript
receivedTotalBytes?: number
```

request请求过程中实际接收的总字节数，包括状态行、响应头和响应体。仅统计本次请求（重定向各跳合并计算为一次请求），不包含连接复用期间其他请求的数据量。其中响应体按实际传输字节统计：压缩传输时为压缩后的字节数，不按解压后的响应体大小统计；分块传输时为去除分块编码开销后的响应体字节数。在重定向场景下为各跳响应头字节数之和加最后一跳响应体字节数。当未发生实际网络传输（如缓存命中、拦截器短路）或无法获取时，返回0。

取值范围：[0, 9223372036854775807]，单位为Byte。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectionExtraInfo-receivedTotalBytes?: long--><!--Device-ConnectionExtraInfo-receivedTotalBytes?: long-End-->

**系统能力：** SystemCapability.Communication.NetStack

## redirectCount

```TypeScript
redirectCount: number
```

request请求过程中的重定向次数。

**类型：** number

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectionExtraInfo-redirectCount: int--><!--Device-ConnectionExtraInfo-redirectCount: int-End-->

**系统能力：** SystemCapability.Communication.NetStack

## remoteAddress

```TypeScript
remoteAddress: string
```

request请求过程中的服务端IP地址。

**类型：** string

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectionExtraInfo-remoteAddress: string--><!--Device-ConnectionExtraInfo-remoteAddress: string-End-->

**系统能力：** SystemCapability.Communication.NetStack

## remotePort

```TypeScript
remotePort: number
```

request请求过程中的服务端端口，取值范围[1, 65535]。

**类型：** number

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectionExtraInfo-remotePort: int--><!--Device-ConnectionExtraInfo-remotePort: int-End-->

**系统能力：** SystemCapability.Communication.NetStack

## sentTotalBytes

```TypeScript
sentTotalBytes?: number
```

request请求过程中实际发送的总字节数，包括请求行、请求头和请求体。仅统计本次请求（重定向各跳合并计算为一次请求），不包含连接复用期间其他请求的数据量。在重定向场景下为各跳请求字节数之和。当未发生实际网络传输（如缓存命中、拦截器短路）或无法获取时，返回0。

取值范围：[0, 9223372036854775807]，单位为Byte。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectionExtraInfo-sentTotalBytes?: long--><!--Device-ConnectionExtraInfo-sentTotalBytes?: long-End-->

**系统能力：** SystemCapability.Communication.NetStack

## tlsVersion

```TypeScript
tlsVersion?: TlsVersion
```

request请求过程中的TLS协议版本。只有当使用TLS协议时返回相应的TLS版本。

**类型：** [TlsVersion](arkts-network-http-tlsversion-e.md)

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectionExtraInfo-tlsVersion?: TlsVersion--><!--Device-ConnectionExtraInfo-tlsVersion?: TlsVersion-End-->

**系统能力：** SystemCapability.Communication.NetStack
