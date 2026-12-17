# TLSSecureOptions

```TypeScript
export interface TLSSecureOptions
```

TLS安全相关操作。当本地证书cert和私钥key不为空时，开启双向验证模式。cert和key其中一项为空时，开启单向验证模式。

上述规则仅适用于未设置certAlias的情况。设置certAlias后，系统使用该证书密钥别名对应的客户端证书和私钥，忽略cert、key和password配置项。客户端仅在服务端请求客户端证书时进行身份验证。

**起始版本：** 9

<!--Device-socket-export interface TLSSecureOptions--><!--Device-socket-export interface TLSSecureOptions-End-->

**系统能力：** SystemCapability.Communication.NetStack

## 导入模块

```TypeScript
import { socket } from '@kit.NetworkKit';
```

## ca

```TypeScript
ca?: string | Array<string>
```

服务端的ca证书，用于认证校验服务端的数字证书。默认为系统预置CA证书<sup>12+</sup>。最多支持设置1000本证书。

**类型：** string &#124; Array&lt;string&gt;

**起始版本：** 9

<!--Device-TLSSecureOptions-ca?: string | Array<string>--><!--Device-TLSSecureOptions-ca?: string | Array<string>-End-->

**系统能力：** SystemCapability.Communication.NetStack

## cert

```TypeScript
cert?: string | Array<string>
```

本地客户端的数字证书。从API version 24开始支持传入数组，最多支持设置1000本证书。

**类型：** string &#124; Array&lt;string&gt;

**起始版本：** 9

<!--Device-TLSSecureOptions-cert?: string | Array<string>--><!--Device-TLSSecureOptions-cert?: string | Array<string>-End-->

**系统能力：** SystemCapability.Communication.NetStack

## certAlias

```TypeScript
certAlias?: string
```

证书密钥别名，默认值为undefined。长度为1～256字节，仅支持ASCII字符0x20～0x7E，传入空字符串、纯空格等非法值时会导致参数校验失败。<br>- 设置后，系统通过[系统证书管理模块](../../apis-device-certificate-kit/arkts-apis/arkts-devicecertificate-security-certmanager.md)获取当前应用的客户端证书，并使用其私钥完成TLS握手签名，私钥不导出给应用。<br>- 优先级高于cert、key和password：未设置（或为undefined）时沿用三者原有配置；设置后三者被忽略。此时若别名不存在、对应证书不可用或无对应私钥的使用权限，会连接失败并返回错误，但不会回退到三者原有配置。<br>- 仅用于[TLSSocket.connect()](arkts-network-socket-tlssocket-i.md#connect-2)，不支持[TLSSocketServer.listen()](arkts-network-socket-tlssocketserver-i.md#listen-2)，否则会抛参数错误。<br>- 别名对应当前应用的应用证书凭据，区分大小写，保留前后空格。<br>- isBidirectionalAuthentication的取值不影响本参数生效。客户端凭据在连接建立时按本参数查找加载，连接建立后修改本属性或更新凭据均不影响当次连接；如需生效，请关闭当前连接并创建新的TLSSocket连接。

**类型：** string

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ACCESS_CERT_MANAGER](../../../security/AccessToken/permissions-for-all.md#ohospermissionaccess_cert_manager)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-TLSSecureOptions-certAlias?: string--><!--Device-TLSSecureOptions-certAlias?: string-End-->

**系统能力：** SystemCapability.Communication.NetStack

## cipherSuite

```TypeScript
cipherSuite?: string
```

通信过程中的加密套件，默认为"" 。

**类型：** string

**起始版本：** 9

<!--Device-TLSSecureOptions-cipherSuite?: string--><!--Device-TLSSecureOptions-cipherSuite?: string-End-->

**系统能力：** SystemCapability.Communication.NetStack

## isBidirectionalAuthentication

```TypeScript
isBidirectionalAuthentication?: boolean
```

用于设置双向认证，默认为false。true：设置双向认证；false：不设置双向认证。

**类型：** boolean

**起始版本：** 12

<!--Device-TLSSecureOptions-isBidirectionalAuthentication?: boolean--><!--Device-TLSSecureOptions-isBidirectionalAuthentication?: boolean-End-->

**系统能力：** SystemCapability.Communication.NetStack

## key

```TypeScript
key?: string
```

本地数字证书的私钥。

**类型：** string

**起始版本：** 9

<!--Device-TLSSecureOptions-key?: string--><!--Device-TLSSecureOptions-key?: string-End-->

**系统能力：** SystemCapability.Communication.NetStack

## password

```TypeScript
password?: string
```

读取私钥的密码。

**类型：** string

**起始版本：** 9

<!--Device-TLSSecureOptions-password?: string--><!--Device-TLSSecureOptions-password?: string-End-->

**系统能力：** SystemCapability.Communication.NetStack

## protocols

```TypeScript
protocols?: Protocol | Array<Protocol>
```

TLS的协议版本，默认为"TLSv1.2"。

**类型：** [Protocol](arkts-network-socket-protocol-e.md) &#124; Array&lt;[Protocol](arkts-network-socket-protocol-e.md)&gt;

**起始版本：** 9

<!--Device-TLSSecureOptions-protocols?: Protocol | Array<Protocol>--><!--Device-TLSSecureOptions-protocols?: Protocol | Array<Protocol>-End-->

**系统能力：** SystemCapability.Communication.NetStack

## signatureAlgorithms

```TypeScript
signatureAlgorithms?: string
```

通信过程中的签名算法，默认为"" 。

**类型：** string

**起始版本：** 9

<!--Device-TLSSecureOptions-signatureAlgorithms?: string--><!--Device-TLSSecureOptions-signatureAlgorithms?: string-End-->

**系统能力：** SystemCapability.Communication.NetStack

## useRemoteCipherPrefer

```TypeScript
useRemoteCipherPrefer?: boolean
```

优先使用对等方的密码套件。true：优先使用对等方的密码套件；false：不优先使用对等方的密码套件。

**类型：** boolean

**起始版本：** 9

<!--Device-TLSSecureOptions-useRemoteCipherPrefer?: boolean--><!--Device-TLSSecureOptions-useRemoteCipherPrefer?: boolean-End-->

**系统能力：** SystemCapability.Communication.NetStack
