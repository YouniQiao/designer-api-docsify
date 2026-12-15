# NetStack_CertificatePinning

```c
typedef struct NetStack_CertificatePinning {...} NetStack_CertificatePinning
```

## Overview

Defines certificate pinning information.

<!--Device-struct NetStack_CertificatePinning {...}--><!--Device-struct NetStack_CertificatePinning {...}-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 12

**Related module**: [netstack](capi-network-kit-netstack.md)

**Header file**: [net_ssl_c_type.h](capi-net-ssl-c-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| [NetStack_CertificatePinningKind](capi-net-ssl-c-type-h.md#netstack_certificatepinningkind) kind | Certificate lock type.<br><!--Device-NetStack_CertificatePinningKind kind--><!--Device-NetStack_CertificatePinningKind kind-End--> |
| [NetStack_HashAlgorithm](capi-net-ssl-c-type-h.md#netstack_hashalgorithm) hashAlgorithm | Hash algorithm.<br><!--Device-NetStack_HashAlgorithm hashAlgorithm--><!--Device-NetStack_HashAlgorithm hashAlgorithm-End--> |
| #pragma clang diagnostic push<br>#pragma clang diagnostic ignored "-Wc11-extensions"<br>#pragma GCC diagnostic push<br>#pragma GCC diagnostic ignored "-Wpedantic"<br>    /\*\* Hash value \*/<br>    union {<br>        char \*publicKeyHash;<br>    } | <!--Device-#pragma clang diagnostic push #pragma clang diagnostic ignored "-Wc11-extensions" #pragma GCC diagnostic push #pragma GCC diagnostic ignored "-Wpedantic" /** Hash value */ union { char *publicKeyHash; }--><!--Device-#pragma clang diagnostic push #pragma clang diagnostic ignored "-Wc11-extensions" #pragma GCC diagnostic push #pragma GCC diagnostic ignored "-Wpedantic" /** Hash value */ union { char *publicKeyHash; }-End--> |
| #pragma clang diagnostic pop<br>#pragma GCC diagnostic pop | <!--Device-#pragma clang diagnostic pop #pragma GCC diagnostic pop--><!--Device-#pragma clang diagnostic pop #pragma GCC diagnostic pop-End--> |


