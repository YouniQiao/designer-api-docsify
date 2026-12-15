# net_ssl_c_type.h

## 概述

定义SSL/TLS证书链校验模块的C接口需要的数据结构。

**库：** libnet_ssl.so

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 11

**相关模块：** [netstack](capi-network-kit-netstack.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [NetStack_CertBlob](capi-netstack-netstack-certblob.md) | - | 证书数据结构体。 |
| [NetStack_CertificatePinning](capi-netstack-netstack-certificatepinning.md) | NetStack_CertificatePinning | 定义证书锁定信息。 |
| [NetStack_Certificates](capi-netstack-netstack-certificates.md) | NetStack_Certificates | 定义证书信息。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [NetStack_CertType](#netstack_certtype) | - | 证书类型枚举。 |
| [NetStack_CertificatePinningKind](#netstack_certificatepinningkind) | NetStack_CertificatePinningKind | 定义证书锁定类型枚举。 |
| [NetStack_HashAlgorithm](#netstack_hashalgorithm) | NetStack_HashAlgorithm | 定义哈希算法。 |

## 枚举类型说明

### NetStack_CertType

```c
enum NetStack_CertType
```

**描述：**

证书类型枚举。

<!--Device-enum NetStack_CertType--><!--Device-enum NetStack_CertType-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| NETSTACK_CERT_TYPE_PEM = 0 | PEM证书类型。<br><!--Device-NETSTACK_CERT_TYPE_PEM = 0--><!--Device-NETSTACK_CERT_TYPE_PEM = 0-End--> |
| NETSTACK_CERT_TYPE_DER = 1 | DER证书类型。<br><!--Device-NETSTACK_CERT_TYPE_DER = 1--><!--Device-NETSTACK_CERT_TYPE_DER = 1-End--> |
| NETSTACK_CERT_TYPE_INVALID | 错误证书类型。<br><!--Device-NETSTACK_CERT_TYPE_INVALID--><!--Device-NETSTACK_CERT_TYPE_INVALID-End--> |

### NetStack_CertificatePinningKind

```c
enum NetStack_CertificatePinningKind
```

**描述：**

定义证书锁定类型枚举。

<!--Device-enum NetStack_CertificatePinningKind--><!--Device-enum NetStack_CertificatePinningKind-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| PUBLIC_KEY | 公钥锁定类型。<br><!--Device-PUBLIC_KEY--><!--Device-PUBLIC_KEY-End--> |

### NetStack_HashAlgorithm

```c
enum NetStack_HashAlgorithm
```

**描述：**

定义哈希算法。

<!--Device-enum NetStack_HashAlgorithm--><!--Device-enum NetStack_HashAlgorithm-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| SHA_256 | Sha256算法。<br><!--Device-SHA_256--><!--Device-SHA_256-End--> |


