# TLSConnectOptions

```TypeScript
export interface TLSConnectOptions
```

Defines TLS connection options.

**Since:** 9

<!--Device-socket-export interface TLSConnectOptions--><!--Device-socket-export interface TLSConnectOptions-End-->

**System capability:** SystemCapability.Communication.NetStack

## Modules to Import

```TypeScript
import { socket } from '@kit.NetworkKit';
```

## address

```TypeScript
address: NetAddress
```

Gateway address.

**Type:** [NetAddress](arkts-network-socket-netaddress-t.md)

**Since:** 9

<!--Device-TLSConnectOptions-address: NetAddress--><!--Device-TLSConnectOptions-address: NetAddress-End-->

**System capability:** SystemCapability.Communication.NetStack

## ALPNProtocols

```TypeScript
ALPNProtocols?: Array<string>
```

ALPN protocol. The value range is ["spdy/1", "http/1.1"]. The default value is **[]**.

**Type:** Array&lt;string&gt;

**Since:** 9

<!--Device-TLSConnectOptions-ALPNProtocols?: Array<string>--><!--Device-TLSConnectOptions-ALPNProtocols?: Array<string>-End-->

**System capability:** SystemCapability.Communication.NetStack

## proxy

```TypeScript
proxy?: ProxyOptions
```

Proxy option. By default, no proxy is used.

**Type:** [ProxyOptions](arkts-network-socket-proxyoptions-i.md)

**Since:** 18

<!--Device-TLSConnectOptions-proxy?: ProxyOptions--><!--Device-TLSConnectOptions-proxy?: ProxyOptions-End-->

**System capability:** SystemCapability.Communication.NetStack

## secureOptions

```TypeScript
secureOptions: TLSSecureOptions
```

TLS security options.

**Type:** [TLSSecureOptions](arkts-network-socket-tlssecureoptions-i.md)

**Since:** 9

<!--Device-TLSConnectOptions-secureOptions: TLSSecureOptions--><!--Device-TLSConnectOptions-secureOptions: TLSSecureOptions-End-->

**System capability:** SystemCapability.Communication.NetStack

## serverName

```TypeScript
serverName?: string
```

The domain name to send as Server Name Indication (SNI) during the TLS handshake. Set this parameter when connecting directly to an IP address so the server can select the appropriate certificate. <br>- If set, the client sends this domain name to the server as SNI. The system also uses the domain name to look up the trusted CA configuration for verifying the server certificate. <br>- If unset, the client sends the domain name in `address` as SNI. If `address` is an IP address, the client omits SNI. <br>- Setting this parameter leaves hostname verification and the connection destination unaffected. <br>- This parameter is read and applied when you call [TLSSocket.connect()] [connect](arkts-network-socket-tlssocket-i.md#connect-2). Changes after the connection is established have no effect on that connection. To apply a change, close the current connection and call TLSSocket.connect() again. <br>- An invalid value, such as an IP address, an invalid domain name, or a value longer than 253 bytes, is treated as unset. The maximum length is 253 bytes. The default value is `undefined`.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-TLSConnectOptions-serverName?: string--><!--Device-TLSConnectOptions-serverName?: string-End-->

**System capability:** SystemCapability.Communication.NetStack

## skipRemoteValidation

```TypeScript
skipRemoteValidation?: boolean
```

Whether to skip certificate authentication on the server. The default value is **false**. The value **true** means to skip certificate authentication on the server, and the value **false** means the opposite.

**Type:** boolean

**Since:** 12

<!--Device-TLSConnectOptions-skipRemoteValidation?: boolean--><!--Device-TLSConnectOptions-skipRemoteValidation?: boolean-End-->

**System capability:** SystemCapability.Communication.NetStack

## sslServerHostnameVerification

```TypeScript
sslServerHostnameVerification?: boolean
```

Whether to verify the SSL server hostname. <br>If `true`, the client verifies that the server certificate matches the expected hostname or IP address. The client uses the domain name in `serverName` if it is valid. If `serverName` is unset or invalid, the client uses the domain name or IP address in `address`. <br>If `false`, the client skips hostname verification. <br>The default value is `false`.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-TLSConnectOptions-sslServerHostnameVerification?: boolean--><!--Device-TLSConnectOptions-sslServerHostnameVerification?: boolean-End-->

**System capability:** SystemCapability.Communication.NetStack

## timeout

```TypeScript
timeout?: number
```

Connection timeout interval, in milliseconds. The default value is **0**. The input value must be an integer ranging from 0 to 4294967295. The TLS socket connection fails after the timeout interval.

**Type:** number

**Since:** 22

<!--Device-TLSConnectOptions-timeout?: int--><!--Device-TLSConnectOptions-timeout?: int-End-->

**System capability:** SystemCapability.Communication.NetStack
