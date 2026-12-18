# ConnectionExtraInfo

```TypeScript
export interface ConnectionExtraInfo
```

Defines the detailed information about the HTTP request interaction.

**Since:** 24

<!--Device-http-export interface ConnectionExtraInfo--><!--Device-http-export interface ConnectionExtraInfo-End-->

**System capability:** SystemCapability.Communication.NetStack

## Modules to Import

```TypeScript
import { http } from '@kit.NetworkKit';
```

## cipherSuite

```TypeScript
cipherSuite?: CipherSuite
```

Cipher suite used in the request. It is returned only when the TLS protocol is used.

**Type:** [CipherSuite](arkts-network-http-ciphersuite-t.md)

**Since:** 24

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionExtraInfo-cipherSuite?: CipherSuite--><!--Device-ConnectionExtraInfo-cipherSuite?: CipherSuite-End-->

**System capability:** SystemCapability.Communication.NetStack

## isCacheHit

```TypeScript
isCacheHit: boolean
```

Whether the local cache is hit in the request process. **true**: yes; **false**: no.

**Type:** boolean

**Since:** 24

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionExtraInfo-isCacheHit: boolean--><!--Device-ConnectionExtraInfo-isCacheHit: boolean-End-->

**System capability:** SystemCapability.Communication.NetStack

## isProxyConnection

```TypeScript
isProxyConnection: boolean
```

Whether to use a proxy in the request process. **true**: yes; **false**: no.

**Type:** boolean

**Since:** 24

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionExtraInfo-isProxyConnection: boolean--><!--Device-ConnectionExtraInfo-isProxyConnection: boolean-End-->

**System capability:** SystemCapability.Communication.NetStack

## isReusedConnection

```TypeScript
isReusedConnection: boolean
```

Whether to reuse the connection in the request process. **true**: yes; **false**: no.

**Type:** boolean

**Since:** 24

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionExtraInfo-isReusedConnection: boolean--><!--Device-ConnectionExtraInfo-isReusedConnection: boolean-End-->

**System capability:** SystemCapability.Communication.NetStack

## localAddress

```TypeScript
localAddress: string
```

IP address of the client in the request process.

**Type:** string

**Since:** 24

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionExtraInfo-localAddress: string--><!--Device-ConnectionExtraInfo-localAddress: string-End-->

**System capability:** SystemCapability.Communication.NetStack

## localPort

```TypeScript
localPort: number
```

Port number of the client in the request process. The value ranges from 1 to 65535.

**Type:** number

**Since:** 24

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionExtraInfo-localPort: int--><!--Device-ConnectionExtraInfo-localPort: int-End-->

**System capability:** SystemCapability.Communication.NetStack

## networkProtocolName

```TypeScript
networkProtocolName: string
```

HTTP version used in the [request](arkts-network-http-httprequest-i.md#request-1), for example,'HTTP/1.0', 'HTTP/1.1', 'HTTP/2', 'HTTP/2 over TLS', 'HTTP/3', or 'Unknown/Non-HTTP'.

**Type:** string

**Since:** 24

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionExtraInfo-networkProtocolName: string--><!--Device-ConnectionExtraInfo-networkProtocolName: string-End-->

**System capability:** SystemCapability.Communication.NetStack

## receivedTotalBytes

```TypeScript
receivedTotalBytes?: number
```

Total number of bytes actually received during the HTTP request, including the status line, response headers, and response body. This field counts only the current request. All redirect hops are counted as a single request. The data of other requests on a reused connection is not included. The response body is counted as actually transmitted. When compression is used, the compressed bytes are counted instead of the decompressed response body size. When chunked transfer is used, the response body bytes after removing the chunked encoding overhead are counted. In redirection scenarios, the value is the sum of the response header bytes of all hops plus the response body bytes of the last hop. The value is 0 when no actual network transmission occurs (for example, a cache hit or an interceptor short-circuits the request), or when the value cannot be obtained.

The value range is [0, 9223372036854775807]. The unit is byte.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionExtraInfo-receivedTotalBytes?: long--><!--Device-ConnectionExtraInfo-receivedTotalBytes?: long-End-->

**System capability:** SystemCapability.Communication.NetStack

## redirectCount

```TypeScript
redirectCount: number
```

Number of redirections in the request process.

**Type:** number

**Since:** 24

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionExtraInfo-redirectCount: int--><!--Device-ConnectionExtraInfo-redirectCount: int-End-->

**System capability:** SystemCapability.Communication.NetStack

## remoteAddress

```TypeScript
remoteAddress: string
```

IP address of the server in the request process.

**Type:** string

**Since:** 24

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionExtraInfo-remoteAddress: string--><!--Device-ConnectionExtraInfo-remoteAddress: string-End-->

**System capability:** SystemCapability.Communication.NetStack

## remotePort

```TypeScript
remotePort: number
```

Port number of the server in the request process. The value ranges from 1 to 65535.

**Type:** number

**Since:** 24

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionExtraInfo-remotePort: int--><!--Device-ConnectionExtraInfo-remotePort: int-End-->

**System capability:** SystemCapability.Communication.NetStack

## sentTotalBytes

```TypeScript
sentTotalBytes?: number
```

Total number of bytes actually sent during the HTTP request, including the request line, request headers, and request body. This field counts only the current request. All redirect hops are counted as a single request. The data of other requests on a reused connection is not included. In redirection scenarios, the value is the sum of bytes sent for all hops. The value is 0 when no actual network transmission occurs (for example, a cache hit or an interceptor short-circuits the request), or when the value cannot be obtained.

The value range is [0, 9223372036854775807]. The unit is byte.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionExtraInfo-sentTotalBytes?: long--><!--Device-ConnectionExtraInfo-sentTotalBytes?: long-End-->

**System capability:** SystemCapability.Communication.NetStack

## tlsVersion

```TypeScript
tlsVersion?: TlsVersion
```

TLS version used in the request. It is returned only when the TLS protocol is used.

**Type:** [TlsVersion](arkts-network-http-tlsversion-e.md)

**Since:** 24

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionExtraInfo-tlsVersion?: TlsVersion--><!--Device-ConnectionExtraInfo-tlsVersion?: TlsVersion-End-->

**System capability:** SystemCapability.Communication.NetStack
