# TLSSecureOptions

```TypeScript
export interface TLSSecureOptions
```

TLS security options. When **cert** (local certificate) and **key** (private key) are not empty, the two-way authentication mode is enabled. If **cert** or **key** is empty, one-way authentication is enabled.

These rules apply when `certAlias` is unset. If set, the system uses the client certificate and private key associated with the alias and ignores `cert`, `key`, and `password`. The client authenticates itself only when the server requests a client certificate.

**Since:** 9

<!--Device-socket-export interface TLSSecureOptions--><!--Device-socket-export interface TLSSecureOptions-End-->

**System capability:** SystemCapability.Communication.NetStack

## Modules to Import

```TypeScript
import { socket } from '@kit.NetworkKit';
```

## ca

```TypeScript
ca?: string | Array<string>
```

CA certificate of the server, which is used to authenticate the digital certificate of the server. The default value is the preset CA certificate<sup>12+</sup>. A maximum of 1000 certificates can be set.

**Type:** string &#124; Array&lt;string&gt;

**Since:** 9

<!--Device-TLSSecureOptions-ca?: string | Array<string>--><!--Device-TLSSecureOptions-ca?: string | Array<string>-End-->

**System capability:** SystemCapability.Communication.NetStack

## cert

```TypeScript
cert?: string | Array<string>
```

Digital certificate of the local client. Starting from API version 24, an array can be passed in, and up to 1000 certificates can be set.

**Type:** string &#124; Array&lt;string&gt;

**Since:** 9

<!--Device-TLSSecureOptions-cert?: string | Array<string>--><!--Device-TLSSecureOptions-cert?: string | Array<string>-End-->

**System capability:** SystemCapability.Communication.NetStack

## certAlias

```TypeScript
certAlias?: string
```

The certificate key alias. The default value is `undefined`. The alias must be 1 to 256 bytes long and can contain only ASCII characters from `0x20` to `0x7E`. Invalid values such as empty or space-only strings fail parameter validation. <br>- If set, the system obtains the application's client certificate through the [system certificate management module](../../apis-device-certificate-kit/arkts-apis/arkts-devicecertificate-security-certmanager.md) and uses its private key to sign during the TLS handshake. The private key is kept within the system. <br>- If `certAlias` is unset or `undefined`, the system uses the existing `cert`, `key`, and `password` settings. If `certAlias` is set, the system ignores those settings. If the specified alias cannot be found, the certificate is unavailable, or the application lacks permission to use the private key, the connection fails with an error without falling back to the existing settings. <br>- This property is supported only by [TLSSocket.connect()](arkts-network-socket-tlssocket-i.md#connect-2). Setting it for [TLSSocketServer.listen()](arkts-network-socket-tlssocketserver-i.md#listen-2) results in a parameter error. <br>- The alias identifies a certificate credential for the current application. It is case-sensitive and preserves leading and trailing spaces. <br>- This property applies regardless of the value of `isBidirectionalAuthentication`. The client looks up and loads the credential by alias when establishing the connection. Changes to this property or updates to the credential take effect on a new connection. To apply them, close the current connection and establish a new `TLSSocket` connection.

**Type:** string

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ACCESS_CERT_MANAGER](../../../security/AccessToken/permissions-for-all.md#ohospermissionaccess_cert_manager)

**Model restriction:** This API can be used only in the stage model.

<!--Device-TLSSecureOptions-certAlias?: string--><!--Device-TLSSecureOptions-certAlias?: string-End-->

**System capability:** SystemCapability.Communication.NetStack

## cipherSuite

```TypeScript
cipherSuite?: string
```

Cipher suite used during communication. The default value is **""**.

**Type:** string

**Since:** 9

<!--Device-TLSSecureOptions-cipherSuite?: string--><!--Device-TLSSecureOptions-cipherSuite?: string-End-->

**System capability:** SystemCapability.Communication.NetStack

## isBidirectionalAuthentication

```TypeScript
isBidirectionalAuthentication?: boolean
```

Two-way authentication. The default value is **false**. The value **true** means to enable two-way authentication, and the value **false** means the opposite.

**Type:** boolean

**Since:** 12

<!--Device-TLSSecureOptions-isBidirectionalAuthentication?: boolean--><!--Device-TLSSecureOptions-isBidirectionalAuthentication?: boolean-End-->

**System capability:** SystemCapability.Communication.NetStack

## key

```TypeScript
key?: string
```

Private key of the local digital certificate.

**Type:** string

**Since:** 9

<!--Device-TLSSecureOptions-key?: string--><!--Device-TLSSecureOptions-key?: string-End-->

**System capability:** SystemCapability.Communication.NetStack

## password

```TypeScript
password?: string
```

Password for reading the private key.

**Type:** string

**Since:** 9

<!--Device-TLSSecureOptions-password?: string--><!--Device-TLSSecureOptions-password?: string-End-->

**System capability:** SystemCapability.Communication.NetStack

## protocols

```TypeScript
protocols?: Protocol | Array<Protocol>
```

TLS protocol version. The default value is **TLSv1.2**.

**Type:** [Protocol](arkts-network-socket-protocol-e.md) &#124; Array&lt;[Protocol](arkts-network-socket-protocol-e.md)&gt;

**Since:** 9

<!--Device-TLSSecureOptions-protocols?: Protocol | Array<Protocol>--><!--Device-TLSSecureOptions-protocols?: Protocol | Array<Protocol>-End-->

**System capability:** SystemCapability.Communication.NetStack

## signatureAlgorithms

```TypeScript
signatureAlgorithms?: string
```

Signing algorithm used during communication. The default value is **""**.

**Type:** string

**Since:** 9

<!--Device-TLSSecureOptions-signatureAlgorithms?: string--><!--Device-TLSSecureOptions-signatureAlgorithms?: string-End-->

**System capability:** SystemCapability.Communication.NetStack

## useRemoteCipherPrefer

```TypeScript
useRemoteCipherPrefer?: boolean
```

Whether to use the remote cipher suite preferentially. The value **true** means to use the remote cipher suite preferentially, and the value **false** means the opposite.

**Type:** boolean

**Since:** 9

<!--Device-TLSSecureOptions-useRemoteCipherPrefer?: boolean--><!--Device-TLSSecureOptions-useRemoteCipherPrefer?: boolean-End-->

**System capability:** SystemCapability.Communication.NetStack
