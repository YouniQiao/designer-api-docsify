# TLSConnectOptions

```TypeScript
export interface TLSConnectOptions
```

TLS连接的操作。

**起始版本：** 9

<!--Device-socket-export interface TLSConnectOptions--><!--Device-socket-export interface TLSConnectOptions-End-->

**系统能力：** SystemCapability.Communication.NetStack

## 导入模块

```TypeScript
import { socket } from '@kit.NetworkKit';
```

## address

```TypeScript
address: NetAddress
```

网关地址。

**类型：** [NetAddress](arkts-network-socket-netaddress-t.md)

**起始版本：** 9

<!--Device-TLSConnectOptions-address: NetAddress--><!--Device-TLSConnectOptions-address: NetAddress-End-->

**系统能力：** SystemCapability.Communication.NetStack

## ALPNProtocols

```TypeScript
ALPNProtocols?: Array<string>
```

ALPN协议，支持["spdy/1", "http/1.1"]，默认为[]。

**类型：** Array&lt;string&gt;

**起始版本：** 9

<!--Device-TLSConnectOptions-ALPNProtocols?: Array<string>--><!--Device-TLSConnectOptions-ALPNProtocols?: Array<string>-End-->

**系统能力：** SystemCapability.Communication.NetStack

## proxy

```TypeScript
proxy?: ProxyOptions
```

使用的代理信息，默认不使用代理。

**类型：** [ProxyOptions](arkts-network-socket-proxyoptions-i.md)

**起始版本：** 18

<!--Device-TLSConnectOptions-proxy?: ProxyOptions--><!--Device-TLSConnectOptions-proxy?: ProxyOptions-End-->

**系统能力：** SystemCapability.Communication.NetStack

## secureOptions

```TypeScript
secureOptions: TLSSecureOptions
```

TLS安全相关操作。

**类型：** [TLSSecureOptions](arkts-network-socket-tlssecureoptions-i.md)

**起始版本：** 9

<!--Device-TLSConnectOptions-secureOptions: TLSSecureOptions--><!--Device-TLSConnectOptions-secureOptions: TLSSecureOptions-End-->

**系统能力：** SystemCapability.Communication.NetStack

## serverName

```TypeScript
serverName?: string
```

TLS握手时的SNI（Server Name Indication）服务名称，仅支持域名，用于IP直连场景下显式指定SNI，供服务端选择相应的证书。<br>- 设置后，TLS握手使用本参数作为SNI发送给服务端，系统也会按该域名查找用于验证服务端证书的可信CA配置。<br>- 未设置时，address为域名则使用该域名作为SNI，address为IP地址则不携带SNI。<br>- 本参数不会开启主机名校验，也不改变实际连接的目标地址。<br>- 本参数在调用[TLSSocket.connect()](arkts-network-socket-tlssocket-i.md#connect-2)时读取并生效。连接建立后修改该参数不会影响当前连接。若要使修改生效，需关闭当前连接后重新调用TLSSocket.connect()。<br>- 取值非法（如IP地址、非法域名、超过253字节）时忽略该参数，按未设置处理。最大长度为253字节。默认值为undefined。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-TLSConnectOptions-serverName?: string--><!--Device-TLSConnectOptions-serverName?: string-End-->

**系统能力：** SystemCapability.Communication.NetStack

## skipRemoteValidation

```TypeScript
skipRemoteValidation?: boolean
```

是否跳过对服务端进行证书认证，默认为false。true：跳过对服务端进行证书认证；false：不跳过对服务端进行证书认证。

**类型：** boolean

**起始版本：** 12

<!--Device-TLSConnectOptions-skipRemoteValidation?: boolean--><!--Device-TLSConnectOptions-skipRemoteValidation?: boolean-End-->

**系统能力：** SystemCapability.Communication.NetStack

## sslServerHostnameVerification

```TypeScript
sslServerHostnameVerification?: boolean
```

是否校验SSL服务端主机名。<br>设置为true时，客户端会校验服务端证书中的主机名与实际访问的主机名是否一致。校验依据：serverName参数有效时，以该域名进行校验；未设置或无效时，以address参数中的域名或IP地址进行校验。<br>设置为false时将完全忽略主机名校验。<br>默认值为false。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-TLSConnectOptions-sslServerHostnameVerification?: boolean--><!--Device-TLSConnectOptions-sslServerHostnameVerification?: boolean-End-->

**系统能力：** SystemCapability.Communication.NetStack

## timeout

```TypeScript
timeout?: number
```

连接超时时间，单位：ms，默认为0。传入值需为0-4294967295范围内的整数。TLSSocket连接在超时后会失败。

**类型：** number

**起始版本：** 22

<!--Device-TLSConnectOptions-timeout?: int--><!--Device-TLSConnectOptions-timeout?: int-End-->

**系统能力：** SystemCapability.Communication.NetStack
