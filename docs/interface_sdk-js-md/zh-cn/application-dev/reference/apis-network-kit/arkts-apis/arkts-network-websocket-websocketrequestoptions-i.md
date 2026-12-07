# WebSocketRequestOptions

```TypeScript
export interface WebSocketRequestOptions
```

建立WebSocket连接时，可选参数的类型和说明。

**起始版本：** 6

<!--Device-webSocket-export interface WebSocketRequestOptions--><!--Device-webSocket-export interface WebSocketRequestOptions-End-->

**系统能力：** SystemCapability.Communication.NetStack

## 导入模块

```TypeScript
import { webSocket } from '@kit.NetworkKit';
```

## caPath

```TypeScript
caPath?: string
```

如果设置了此参数，系统将使用用户指定路径的CA证书，(开发者需保证该路径下CA证书的可访问性)，否则将使用系统预设CA证书，系统预设CA证书位置：/etc/ssl/certs/cacert.pem。证书路径为沙箱映射路径（开发者可通过UIAbilityContext提供的能力获取应用沙箱路径）。目前仅支持格式为pem的文本证书。

**类型：** string

**起始版本：** 11

<!--Device-WebSocketRequestOptions-caPath?: string--><!--Device-WebSocketRequestOptions-caPath?: string-End-->

**系统能力：** SystemCapability.Communication.NetStack

## clientCert

```TypeScript
clientCert?: ClientCert
```

支持传输客户端证书。

**类型：** [ClientCert](arkts-network-websocket-clientcert-i.md)

**起始版本：** 11

<!--Device-WebSocketRequestOptions-clientCert?: ClientCert--><!--Device-WebSocketRequestOptions-clientCert?: ClientCert-End-->

**系统能力：** SystemCapability.Communication.NetStack

## header

```TypeScript
header?: Object
```

建立WebSocket连接可选参数，代表建立连接时携带的HTTP头信息。参数内容自定义，也可以不指定。

**类型：** Object

**起始版本：** 6

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-WebSocketRequestOptions-header?: Object--><!--Device-WebSocketRequestOptions-header?: Object-End-->

**系统能力：** SystemCapability.Communication.NetStack

## minSupportTlsProtocol

```TypeScript
minSupportTlsProtocol?: TlsProtocol
```

自定义支持的最低TLS协议版本。例如：设置该参数为TLS_V_1_1，则客户端可支持TLS协议版本有TLS1.1、TLS1.2、TLS1.3。

**类型：** [TlsProtocol](arkts-network-websocket-tlsprotocol-e.md)

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebSocketRequestOptions-minSupportTlsProtocol?: TlsProtocol--><!--Device-WebSocketRequestOptions-minSupportTlsProtocol?: TlsProtocol-End-->

**系统能力：** SystemCapability.Communication.NetStack

## pingInterval

```TypeScript
pingInterval?: number
```

自定义[心跳检测](../../../network/websocket-connection.md#场景介绍)时间，默认为30s。每pingInterval周期会发起心跳检测，设置为0则表示关闭心跳检测。最大值：30000 s，最小值：0s。

**类型：** number

**起始版本：** 21

<!--Device-WebSocketRequestOptions-pingInterval?: int--><!--Device-WebSocketRequestOptions-pingInterval?: int-End-->

**系统能力：** SystemCapability.Communication.NetStack

## pongTimeout

```TypeScript
pongTimeout?: number
```

自定义发起心跳检测后，超时断开时间，默认为30s。发起心跳检测后若pongTimeout时间未响应则断开连接。最大值：30000s，最小值：0s。pongTimeout须小于等于pingInterval。

**类型：** number

**起始版本：** 21

<!--Device-WebSocketRequestOptions-pongTimeout?: int--><!--Device-WebSocketRequestOptions-pongTimeout?: int-End-->

**系统能力：** SystemCapability.Communication.NetStack

## protocol

```TypeScript
protocol?: string
```

自定义Sec-WebSocket-Protocol字段，默认为""。

**类型：** string

**起始版本：** 12

<!--Device-WebSocketRequestOptions-protocol?: string--><!--Device-WebSocketRequestOptions-protocol?: string-End-->

**系统能力：** SystemCapability.Communication.NetStack

## proxy

```TypeScript
proxy?: ProxyConfiguration
```

通信过程中的代理信息，默认使用系统网络代理。

**类型：** [ProxyConfiguration](arkts-network-websocket-proxyconfiguration-t.md)

**起始版本：** 12

<!--Device-WebSocketRequestOptions-proxy?: ProxyConfiguration--><!--Device-WebSocketRequestOptions-proxy?: ProxyConfiguration-End-->

**系统能力：** SystemCapability.Communication.NetStack

## serverName

```TypeScript
serverName?: string
```

WSS（通过TLS加密的WebSocket连接）建连场景下，TLS握手时的SNI（Server Name Indication）服务名称，仅支持域名，用于IP直连场景下显式指定SNI，供服务端选择相应的证书。<br>- 设置后，TLS握手使用该参数作为SNI，握手请求Host头的主机名也使用该域名。Host头沿用原有端口规则。header中自定义的Host头将被删除，其他请求头保留。<br>- 未设置时，SNI与Host头均使用[url](arkts-network-websocket-websocket-i.md#connect-3)中的主机名（即域名或IP的部分，不含端口）。<br>- 本参数在调用[WebSocket.connect()] [connect](arkts-network-websocket-websocket-i.md#connect-3)时读取并生效。连接建立后修改该参数不影响当前连接。若要使修改生效，需关闭当前连接后重新调用WebSocket.connect()。<br>- 仅对加密的WSS连接生效，明文WebSocket连接忽略该参数。<br>- 取值非法（如IP地址、非法域名、超过127字节）时忽略该参数，按未设置处理。最大长度为127字节。默认值为undefined。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebSocketRequestOptions-serverName?: string--><!--Device-WebSocketRequestOptions-serverName?: string-End-->

**系统能力：** SystemCapability.Communication.NetStack

## skipServerCertVerification

```TypeScript
skipServerCertVerification?: boolean
```

是否跳过服务器证书验证。true表示跳过服务器证书验证，false表示不跳过服务器证书验证。默认为false。

**类型：** boolean

**起始版本：** 20

<!--Device-WebSocketRequestOptions-skipServerCertVerification?: boolean--><!--Device-WebSocketRequestOptions-skipServerCertVerification?: boolean-End-->

**系统能力：** SystemCapability.Communication.NetStack

## supportOriginPort

```TypeScript
supportOriginPort?: boolean
```

Origin是WebSocket握手请求中的HTTP请求头字段，用于标识请求来源，服务端可据此进行来源校验。该参数用于控制Origin字段是否携带自定义端口号。默认值为false。设置为true时：  
- 调用[connect](arkts-network-websocket-websocket-i.md#connect-1)接口后，若其第一个参数url中指定的协议为ws，且显式指定的端口号不是80，则Origin字段中会携带对应的端口；其他情况不携带端口号。  
- 调用[connect](arkts-network-websocket-websocket-i.md#connect-1)接口后，若其第一个参数url中指定的协议为wss，且显式指定的端口号不是443，则Origin字段中会携带对应的端口号；其他情况不携带端口号。  
设置为false时，Origin字段不会携带端口号。

**类型：** boolean

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebSocketRequestOptions-supportOriginPort?: boolean--><!--Device-WebSocketRequestOptions-supportOriginPort?: boolean-End-->

**系统能力：** SystemCapability.Communication.NetStack
