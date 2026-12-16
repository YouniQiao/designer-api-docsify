# net_ssl_c.h

## Overview

Defines C APIs for the SSL/TLS certificate chain verification module.

**Library**: libnet_ssl.so

**System capability**: SystemCapability.Communication.NetStack

**Since**: 11

**Related module**: [netstack](capi-network-kit-netstack.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [uint32_t OH_NetStack_CertVerification(const struct NetStack_CertBlob \*cert, const struct NetStack_CertBlob \*caCert)](#oh_netstack_certverification) | Provides certificate chain verification APIs for external systems. |
| [uint32_t OH_NetStack_CreateAndVerifySortedCertChain(const struct NetStack_CertBlob \*cert, size_t certCount, const struct NetStack_CertBlob \*caCert, const char \*hostname, struct NetStack_CertBlob \*\*outSortedChain, size_t \*outSortedCount)](#oh_netstack_createandverifysortedcertchain) | Verifies the input certificate chain array and builds a sorted certificate chain from the leaf node to the root node. |
| [void OH_NetStack_FreeCertChain(struct NetStack_CertBlob \*certChain, size_t certCount)](#oh_netstack_freecertchain) | Frees the memory of the certificate chain allocated by [OH_NetStack_CreateAndVerifySortedCertChain()](capi-net-ssl-c-h.md#oh_netstack_createandverifysortedcertchain). |
| [int32_t OH_NetStack_GetPinSetForHostName(const char \*hostname, NetStack_CertificatePinning \*pin)](#oh_netstack_getpinsetforhostname) | Obtains the certificate lock information. |
| [int32_t OH_NetStack_GetCertificatesForHostName(const char \*hostname, NetStack_Certificates \*certs)](#oh_netstack_getcertificatesforhostname) | Obtains the certificate information. |
| [void OH_Netstack_DestroyCertificatesContent(NetStack_Certificates \*certs)](#oh_netstack_destroycertificatescontent) | Releases the certificate content. |
| [int32_t OH_Netstack_IsCleartextPermitted(bool \*isCleartextPermitted)](#oh_netstack_iscleartextpermitted) | Boolean value indicating whether plaintext HTTP is allowed. |
| [int32_t OH_Netstack_IsCleartextPermittedByHostName(const char \*hostname, bool \*isCleartextPermitted)](#oh_netstack_iscleartextpermittedbyhostname) | Boolean value indicating whether host name–based plaintext HTTP is allowed. |
| [int32_t OH_Netstack_IsCleartextCfgByComponent(const char \*component, bool \*componentCfg)](#oh_netstack_iscleartextcfgbycomponent) | Checks whether plaintext HTTP interception is enabled. |

## Function description

### OH_NetStack_CertVerification()

```c
uint32_t OH_NetStack_CertVerification(const struct NetStack_CertBlob *cert, const struct NetStack_CertBlob *caCert)
```

**Description**

Provides certificate chain verification APIs for external systems.

<!--Device-uint32_t OH_NetStack_CertVerification(const struct NetStack_CertBlob *cert, const struct NetStack_CertBlob *caCert)--><!--Device-uint32_t OH_NetStack_CertVerification(const struct NetStack_CertBlob *cert, const struct NetStack_CertBlob *caCert)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct NetStack_CertBlob](capi-netstack-netstack-certblob.md) \*cert | Certificate to be verified. |
| [const struct NetStack_CertBlob](capi-netstack-netstack-certblob.md) \*caCert | Certificate specified by the user. If this parameter is left blank, the preset certificate is used for verification. |

**Returns**:

| Type | Description |
| -- | -- |
| uint32_t | <ul><li>**0**: Success.</li> <li>**2305001**: Unspecified error.</li> <li>**2305002**: Cannot obtain issuer certificate.</li> <li>**2305003**: Cannot obtain certificate CRL.</li> <li>**2305004**: Unable to decrypt certificate's signature.</li> <li>**2305005**: Unable to decrypt CRL's signature.</li> <li>**2305006**: Unable to decode issuer public key.</li> <li>**2305007**: Certificate signature failure.</li> <li>**2305008**: CRL signature failure.</li> <li>**2305009**: Certificate is not yet valid.</li> <li>**2305010**: Certificate has expired.</li> <li>**2305011**: CRL is not yet valid.</li> <li>**2305012**: CRL has expired.</li> <li>**2305023**: Certificate revoked.</li> <li>**2305024**: Invalid CA.</li> <li>**2305027**: Certificate untrusted.</li></ul> |

### OH_NetStack_CreateAndVerifySortedCertChain()

```c
uint32_t OH_NetStack_CreateAndVerifySortedCertChain(const struct NetStack_CertBlob *cert, size_t certCount, const struct NetStack_CertBlob *caCert, const char *hostname, struct NetStack_CertBlob **outSortedChain, size_t *outSortedCount)
```

**Description**

Verifies the input certificate chain array and builds a sorted certificate chain from the leaf node to the root node.

<!--Device-uint32_t OH_NetStack_CreateAndVerifySortedCertChain(const struct NetStack_CertBlob *cert, size_t certCount, const struct NetStack_CertBlob *caCert, const char *hostname, struct NetStack_CertBlob **outSortedChain, size_t *outSortedCount)--><!--Device-uint32_t OH_NetStack_CreateAndVerifySortedCertChain(const struct NetStack_CertBlob *cert, size_t certCount, const struct NetStack_CertBlob *caCert, const char *hostname, struct NetStack_CertBlob **outSortedChain, size_t *outSortedCount)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct NetStack_CertBlob](capi-netstack-netstack-certblob.md) \*cert | Array of certificates to verify. The first element (cert[0]) must be the end-entity certificate, and the remaining elements are intermediate certificates. |
| size_t certCount | Actual size of the certificate array **cert** to verify. |
| [const struct NetStack_CertBlob](capi-netstack-netstack-certblob.md) \*caCert | CA certificate specified by the user. If **NULL** is passed, the system preset certificate is used for verification. |
| const char \*hostname | Hostname to verify. If **NULL** is passed, hostname verification is skipped. |
| [struct NetStack_CertBlob](capi-netstack-netstack-certblob.md) \*\*outSortedChain | Output parameter, which is the sorted certificate chain (from the leaf node to the root node). The caller must release it using [OH_NetStack_FreeCertChain()](capi-net-ssl-c-h.md#oh_netstack_freecertchain); otherwise, a memory leak occurs. |
| size_t \*outSortedCount | Output parameter, which is the actual size of the sorted certificate chain **outSortedChain**. |

**Returns**:

| Type | Description |
| -- | -- |
| uint32_t | Result code. <ul><li>**0**: Success.</li> <li>**2305001**: Unspecified error.</li> <li>**2305002**: Cannot obtain issuer certificate.</li> <li>**2305003**: Cannot obtain certificate CRL.</li> <li>**2305004**: Unable to decrypt certificate's signature.</li> <li>**2305005**: Unable to decrypt CRL's signature.</li> <li>**2305006**: Unable to decode issuer public key.</li> <li>**2305007**: Certificate signature failure.</li> <li>**2305008**: CRL signature failure.</li> <li>**2305009**: Certificate is not yet valid.</li> <li>**2305010**: Certificate has expired.</li> <li>**2305011**: CRL is not yet valid.</li> <li>**2305012**: CRL has expired.</li> <li>**2305018**: Self-signed certificate.</li> <li>**2305023**: Certificate revoked.</li> <li>**2305024**: Invalid CA.</li> <li>**2305027**: Certificate untrusted.</li> <li>**2305062**: Hostname mismatch.</li> <li>**2305069**: Invalid certificate verification context.</li></ul> |

### OH_NetStack_FreeCertChain()

```c
void OH_NetStack_FreeCertChain(struct NetStack_CertBlob *certChain, size_t certCount)
```

**Description**

Frees the memory of the certificate chain allocated by [OH_NetStack_CreateAndVerifySortedCertChain()](capi-net-ssl-c-h.md#oh_netstack_createandverifysortedcertchain).

<!--Device-void OH_NetStack_FreeCertChain(struct NetStack_CertBlob *certChain, size_t certCount)--><!--Device-void OH_NetStack_FreeCertChain(struct NetStack_CertBlob *certChain, size_t certCount)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct NetStack_CertBlob](capi-netstack-netstack-certblob.md) \*certChain | Certificate chain returned by [OH_NetStack_CreateAndVerifySortedCertChain()](capi-net-ssl-c-h.md#oh_netstack_createandverifysortedcertchain). |
| size_t certCount | Actual size of the certificate chain **certChain**. |

### OH_NetStack_GetPinSetForHostName()

```c
int32_t OH_NetStack_GetPinSetForHostName(const char *hostname, NetStack_CertificatePinning *pin)
```

**Description**

Obtains the certificate lock information.

<!--Device-int32_t OH_NetStack_GetPinSetForHostName(const char *hostname, NetStack_CertificatePinning *pin)--><!--Device-int32_t OH_NetStack_GetPinSetForHostName(const char *hostname, NetStack_CertificatePinning *pin)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*hostname | Host name. |
| [NetStack_CertificatePinning](capi-netstack-netstack-certificatepinning.md) \*pin | Defines the certificate lock information structure. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**401**: Invalid parameter.</li> <li>**2305999**: Memory error.</li></ul> |

### OH_NetStack_GetCertificatesForHostName()

```c
int32_t OH_NetStack_GetCertificatesForHostName(const char *hostname, NetStack_Certificates *certs)
```

**Description**

Obtains the certificate information.

<!--Device-int32_t OH_NetStack_GetCertificatesForHostName(const char *hostname, NetStack_Certificates *certs)--><!--Device-int32_t OH_NetStack_GetCertificatesForHostName(const char *hostname, NetStack_Certificates *certs)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*hostname | Host name. |
| [NetStack_Certificates](capi-netstack-netstack-certificates.md) \*certs | Defines the certificate information structure. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**401**: Invalid parameter.</li> <li>**2305999**: Memory error.</li></ul> |

### OH_Netstack_DestroyCertificatesContent()

```c
void OH_Netstack_DestroyCertificatesContent(NetStack_Certificates *certs)
```

**Description**

Releases the certificate content.

<!--Device-void OH_Netstack_DestroyCertificatesContent(NetStack_Certificates *certs)--><!--Device-void OH_Netstack_DestroyCertificatesContent(NetStack_Certificates *certs)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [NetStack_Certificates](capi-netstack-netstack-certificates.md) \*certs | Represents the certificate information. |

### OH_Netstack_IsCleartextPermitted()

```c
int32_t OH_Netstack_IsCleartextPermitted(bool *isCleartextPermitted)
```

**Description**

Boolean value indicating whether plaintext HTTP is allowed.

<!--Device-int32_t OH_Netstack_IsCleartextPermitted(bool *isCleartextPermitted)--><!--Device-int32_t OH_Netstack_IsCleartextPermitted(bool *isCleartextPermitted)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Required permission**: ohos.permission.INTERNET

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| bool \*isCleartextPermitted | Boolean value indicating whether plaintext HTTP is allowed. The value **true** means that plaintext HTTP is allowed, and the value **false** means the opposite. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li></ul> |

### OH_Netstack_IsCleartextPermittedByHostName()

```c
int32_t OH_Netstack_IsCleartextPermittedByHostName(const char *hostname, bool *isCleartextPermitted)
```

**Description**

Boolean value indicating whether host name–based plaintext HTTP is allowed.

<!--Device-int32_t OH_Netstack_IsCleartextPermittedByHostName(const char *hostname, bool *isCleartextPermitted)--><!--Device-int32_t OH_Netstack_IsCleartextPermittedByHostName(const char *hostname, bool *isCleartextPermitted)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Required permission**: ohos.permission.INTERNET

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*hostname | Host name. |
| bool \*isCleartextPermitted | Boolean value indicating whether host name–based plaintext HTTP is allowed. The value **true** means that host name–based plaintext HTTP is allowed, and the value **false** means the opposite. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li></ul> |

### OH_Netstack_IsCleartextCfgByComponent()

```c
int32_t OH_Netstack_IsCleartextCfgByComponent(const char *component, bool *componentCfg)
```

**Description**

Checks whether plaintext HTTP interception is enabled.

<!--Device-int32_t OH_Netstack_IsCleartextCfgByComponent(const char *component, bool *componentCfg)--><!--Device-int32_t OH_Netstack_IsCleartextCfgByComponent(const char *component, bool *componentCfg)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*component | Component name. The following components are supported: Network Kit and ArkWeb. |
| bool \*componentCfg | Output parameter, which indicates whether plaintext HTTP interception is enabled. The value **true** indicates that plaintext HTTP interception is enabled, and the value **false** indicates the opposite. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**2100001**: Invalid parameter value.</li></ul> |


