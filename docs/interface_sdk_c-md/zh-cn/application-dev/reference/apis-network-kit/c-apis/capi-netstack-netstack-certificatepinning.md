# NetStack_CertificatePinning

```c
typedef struct NetStack_CertificatePinning {...} NetStack_CertificatePinning
```

## 概述

定义证书锁定信息。

<!--Device-struct NetStack_CertificatePinning {...}--><!--Device-struct NetStack_CertificatePinning {...}-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 12

**相关模块：** [netstack](capi-network-kit-netstack.md)

**所在头文件：** [net_ssl_c_type.h](capi-net-ssl-c-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| [NetStack_CertificatePinningKind](capi-net-ssl-c-type-h.md#netstack_certificatepinningkind) kind | 证书锁定类型。<br><!--Device-NetStack_CertificatePinningKind kind--><!--Device-NetStack_CertificatePinningKind kind-End--> |
| [NetStack_HashAlgorithm](capi-net-ssl-c-type-h.md#netstack_hashalgorithm) hashAlgorithm | 哈希算法。<br><!--Device-NetStack_HashAlgorithm hashAlgorithm--><!--Device-NetStack_HashAlgorithm hashAlgorithm-End--> |
| #pragma clang diagnostic push<br>#pragma clang diagnostic ignored "-Wc11-extensions"<br>#pragma GCC diagnostic push<br>#pragma GCC diagnostic ignored "-Wpedantic"<br>    /\*\* 哈希值。 \*/<br>    union {<br>        char \*publicKeyHash;<br>    } | <!--Device-#pragma clang diagnostic push #pragma clang diagnostic ignored "-Wc11-extensions" #pragma GCC diagnostic push #pragma GCC diagnostic ignored "-Wpedantic" /** 哈希值。 */ union { char *publicKeyHash; }--><!--Device-#pragma clang diagnostic push #pragma clang diagnostic ignored "-Wc11-extensions" #pragma GCC diagnostic push #pragma GCC diagnostic ignored "-Wpedantic" /** 哈希值。 */ union { char *publicKeyHash; }-End--> |
| #pragma clang diagnostic pop<br>#pragma GCC diagnostic pop | <!--Device-#pragma clang diagnostic pop #pragma GCC diagnostic pop--><!--Device-#pragma clang diagnostic pop #pragma GCC diagnostic pop-End--> |


