# crypto_mac.h

## Overview

Defines the message authentication code (MAC) APIs.

**File to Include**: <CryptoArchitectureKit/crypto_mac.h>

**Library**: libohcrypto.so

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Related module**: [CryptoMacApi](capi-crypto-architecture-kit-cryptomacapi.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) | OH_CryptoMac | Defines a struct for a MAC, which indicates the MAC context. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [CryptoMac_ParamType](#cryptomac_paramtype) | CryptoMac_ParamType | Defines the parameter type for the MAC algorithm. |

### Functions

| Name | Description |
| -- | -- |
| [OH_Crypto_ErrCode OH_CryptoMac_Create(const char \*algoName, OH_CryptoMac \*\*ctx)](#oh_cryptomac_create) | Creates a MAC context based on the given algorithm name. |
| [OH_Crypto_ErrCode OH_CryptoMac_SetParam(OH_CryptoMac \*ctx, CryptoMac_ParamType type, const Crypto_DataBlob \*value)](#oh_cryptomac_setparam) | Sets parameters of a MAC context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoMac context. This API must be called at least once after OH_CryptoMac_Create and before the first OH_CryptoMac_Init, and can be called multiple times within this window. Do not call this API after the first OH_CryptoMac_Init. Different OH_CryptoMac contexts may be used concurrently. |
| [OH_Crypto_ErrCode OH_CryptoMac_Init(OH_CryptoMac \*ctx, const OH_CryptoSymKey \*key)](#oh_cryptomac_init) | Initializes the MAC context using a symmetric key. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoMac context. Call order: first call OH_CryptoMac_Create to create a MAC context, then call OH_CryptoMac_SetParam to set MAC parameters (1 or more times). After that, perform the following sequence: call OH_CryptoMac_Init to initialize the MAC context (once), call OH_CryptoMac_Update to update MAC data (0 or more times), and call OH_CryptoMac_Final to finalize the MAC operation (once). This sequence can be repeated after OH_CryptoMac_Final to start a new MAC operation. Finally, call OH_CryptoMac_Destroy to destroy the MAC context (once). Different OH_CryptoMac contexts may be used concurrently, provided they do not share key objects. |
| [OH_Crypto_ErrCode OH_CryptoMac_Update(OH_CryptoMac \*ctx, const Crypto_DataBlob \*in)](#oh_cryptomac_update) | Updates the MAC data. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoMac context. Call order: first call OH_CryptoMac_Create to create a MAC context, then call OH_CryptoMac_SetParam to set MAC parameters (1 or more times). After that, perform the following sequence: call OH_CryptoMac_Init to initialize the MAC context (once), call OH_CryptoMac_Update to update MAC data (0 or more times), and call OH_CryptoMac_Final to finalize the MAC operation (once). This sequence can be repeated after OH_CryptoMac_Final to start a new MAC operation. Finally, call OH_CryptoMac_Destroy to destroy the MAC context (once). Different OH_CryptoMac contexts may be used concurrently, provided they do not share key objects. |
| [OH_Crypto_ErrCode OH_CryptoMac_Final(OH_CryptoMac \*ctx, Crypto_DataBlob \*out)](#oh_cryptomac_final) | Finalizes the MAC operation. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoMac context. Call order: first call OH_CryptoMac_Create to create a MAC context, then call OH_CryptoMac_SetParam to set MAC parameters (1 or more times). After that, perform the following sequence: call OH_CryptoMac_Init to initialize the MAC context (once), call OH_CryptoMac_Update to update MAC data (0 or more times), and call OH_CryptoMac_Final to finalize the MAC operation (once). This sequence can be repeated after OH_CryptoMac_Final to start a new MAC operation. Finally, call OH_CryptoMac_Destroy to destroy the MAC context (once). Different OH_CryptoMac contexts may be used concurrently, provided they do not share key objects. |
| [OH_Crypto_ErrCode OH_CryptoMac_GetLength(OH_CryptoMac \*ctx, uint32_t \*length)](#oh_cryptomac_getlength) | Obtains the length of the MAC result. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoMac context. This API can only be called after OH_CryptoMac_SetParam and before OH_CryptoMac_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoMac contexts may be used concurrently. |
| [void OH_CryptoMac_Destroy(OH_CryptoMac \*ctx)](#oh_cryptomac_destroy) | Destroys the MAC context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again. |

## Enum type description

### CryptoMac_ParamType

```c
enum CryptoMac_ParamType
```

**Description**

Defines the parameter type for the MAC algorithm.

<!--Device-enum CryptoMac_ParamType--><!--Device-enum CryptoMac_ParamType-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

| Enum item | Description |
| -- | -- |
| CRYPTO_MAC_DIGEST_NAME_STR = 0 | Algorithm name of the message digest function for HMAC, set via [OH_CryptoMac_SetParam()](capi-crypto-mac-h.md#oh_cryptomac_setparam). Values: "SHA1", "SHA224", "SHA256", "SHA384", "SHA512", "SM3", "MD5". "SHA3-256", "SHA3-384", "SHA3-512" are supported since API version 26.0.0.<br>**Since**: 20<br><!--Device-CRYPTO_MAC_DIGEST_NAME_STR = 0--><!--Device-CRYPTO_MAC_DIGEST_NAME_STR = 0-End--> |
| CRYPTO_MAC_CIPHER_NAME_STR = 1 | Algorithm name of the symmetric cipher function for CMAC, set via [OH_CryptoMac_SetParam()](capi-crypto-mac-h.md#oh_cryptomac_setparam). Values: "AES128", "AES256".<br>**Since**: 20<br><!--Device-CRYPTO_MAC_CIPHER_NAME_STR = 1--><!--Device-CRYPTO_MAC_CIPHER_NAME_STR = 1-End--> |


## Function description

### OH_CryptoMac_Create()

```c
OH_Crypto_ErrCode OH_CryptoMac_Create(const char *algoName, OH_CryptoMac **ctx)
```

**Description**

Creates a MAC context based on the given algorithm name.

<!--Device-OH_Crypto_ErrCode OH_CryptoMac_Create(const char *algoName, OH_CryptoMac **ctx)--><!--Device-OH_Crypto_ErrCode OH_CryptoMac_Create(const char *algoName, OH_CryptoMac **ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_CryptoMac_Destroy()](#oh_cryptomac_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*algoName | [in] MAC algorithm name. Cannot be NULL. Supports "HMAC" and "CMAC". |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) \*\*ctx | [out] Pointer to the MAC context pointer. ctx cannot be NULL, *ctx must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if algoName or ctx is NULL, algoName is not "HMAC" or "CMAC".</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

**Reference**:

[OH_CryptoMac_SetParam()](capi-crypto-mac-h.md#oh_cryptomac_setparam)


### OH_CryptoMac_SetParam()

```c
OH_Crypto_ErrCode OH_CryptoMac_SetParam(OH_CryptoMac *ctx, CryptoMac_ParamType type, const Crypto_DataBlob *value)
```

**Description**

Sets parameters of a MAC context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoMac context. This API must be called at least once after OH_CryptoMac_Create and before the first OH_CryptoMac_Init, and can be called multiple times within this window. Do not call this API after the first OH_CryptoMac_Init. Different OH_CryptoMac contexts may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoMac_SetParam(OH_CryptoMac *ctx, CryptoMac_ParamType type, const Crypto_DataBlob *value)--><!--Device-OH_Crypto_ErrCode OH_CryptoMac_SetParam(OH_CryptoMac *ctx, CryptoMac_ParamType type, const Crypto_DataBlob *value)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) \*ctx | [in] MAC context. Cannot be NULL. |
| [CryptoMac_ParamType](capi-crypto-mac-h.md#cryptomac_paramtype) type | [in] MAC parameter type. |
| [const Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*value | [in] Parameter value. This function performs a deep copy of the data in value. The caller can release value immediately after the function returns. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx, value, or value->data is NULL, type is not valid for the MAC algorithm, or the digest/cipher algorithm name is not supported.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation for param copy fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

**Reference**:

[OH_CryptoMac_Init()](capi-crypto-mac-h.md#oh_cryptomac_init)


### OH_CryptoMac_Init()

```c
OH_Crypto_ErrCode OH_CryptoMac_Init(OH_CryptoMac *ctx, const OH_CryptoSymKey *key)
```

**Description**

Initializes the MAC context using a symmetric key. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoMac context. Call order: first call OH_CryptoMac_Create to create a MAC context, then call OH_CryptoMac_SetParam to set MAC parameters (1 or more times). After that, perform the following sequence: call OH_CryptoMac_Init to initialize the MAC context (once), call OH_CryptoMac_Update to update MAC data (0 or more times), and call OH_CryptoMac_Final to finalize the MAC operation (once). This sequence can be repeated after OH_CryptoMac_Final to start a new MAC operation. Finally, call OH_CryptoMac_Destroy to destroy the MAC context (once). Different OH_CryptoMac contexts may be used concurrently, provided they do not share key objects.

<!--Device-OH_Crypto_ErrCode OH_CryptoMac_Init(OH_CryptoMac *ctx, const OH_CryptoSymKey *key)--><!--Device-OH_Crypto_ErrCode OH_CryptoMac_Init(OH_CryptoMac *ctx, const OH_CryptoSymKey *key)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) \*ctx | [in] MAC context. Cannot be NULL. |
| [const OH_CryptoSymKey](capi-cryptosymkeyapi-oh-cryptosymkey.md) \*key | [in] Symmetric key. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or key is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if MAC initialization fails. Possible causes: The key length does not meet the algorithm requirement. For example, AES-128 used by CMAC requires a 16-byte key.</li> </ul> |

**Reference**:

[OH_CryptoMac_Update()](capi-crypto-mac-h.md#oh_cryptomac_update)


### OH_CryptoMac_Update()

```c
OH_Crypto_ErrCode OH_CryptoMac_Update(OH_CryptoMac *ctx, const Crypto_DataBlob *in)
```

**Description**

Updates the MAC data. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoMac context. Call order: first call OH_CryptoMac_Create to create a MAC context, then call OH_CryptoMac_SetParam to set MAC parameters (1 or more times). After that, perform the following sequence: call OH_CryptoMac_Init to initialize the MAC context (once), call OH_CryptoMac_Update to update MAC data (0 or more times), and call OH_CryptoMac_Final to finalize the MAC operation (once). This sequence can be repeated after OH_CryptoMac_Final to start a new MAC operation. Finally, call OH_CryptoMac_Destroy to destroy the MAC context (once). Different OH_CryptoMac contexts may be used concurrently, provided they do not share key objects.

<!--Device-OH_Crypto_ErrCode OH_CryptoMac_Update(OH_CryptoMac *ctx, const Crypto_DataBlob *in)--><!--Device-OH_Crypto_ErrCode OH_CryptoMac_Update(OH_CryptoMac *ctx, const Crypto_DataBlob *in)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) \*ctx | [in] MAC context. Cannot be NULL. |
| [const Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*in | [in] Data to update. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or in is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if MAC update fails.</li> </ul> |

**Reference**:

[OH_CryptoMac_Final()](capi-crypto-mac-h.md#oh_cryptomac_final)


### OH_CryptoMac_Final()

```c
OH_Crypto_ErrCode OH_CryptoMac_Final(OH_CryptoMac *ctx, Crypto_DataBlob *out)
```

**Description**

Finalizes the MAC operation. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoMac context. Call order: first call OH_CryptoMac_Create to create a MAC context, then call OH_CryptoMac_SetParam to set MAC parameters (1 or more times). After that, perform the following sequence: call OH_CryptoMac_Init to initialize the MAC context (once), call OH_CryptoMac_Update to update MAC data (0 or more times), and call OH_CryptoMac_Final to finalize the MAC operation (once). This sequence can be repeated after OH_CryptoMac_Final to start a new MAC operation. Finally, call OH_CryptoMac_Destroy to destroy the MAC context (once). Different OH_CryptoMac contexts may be used concurrently, provided they do not share key objects.

<!--Device-OH_Crypto_ErrCode OH_CryptoMac_Final(OH_CryptoMac *ctx, Crypto_DataBlob *out)--><!--Device-OH_Crypto_ErrCode OH_CryptoMac_Final(OH_CryptoMac *ctx, Crypto_DataBlob *out)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) \*ctx | [in] MAC context. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | [out] Pointer to the Crypto_DataBlob structure for storing the MAC result. Cannot be NULL. Initialize out to {0} before calling. Do not pre-allocate out->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or out is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if MAC final fails.</li> </ul> |

### OH_CryptoMac_GetLength()

```c
OH_Crypto_ErrCode OH_CryptoMac_GetLength(OH_CryptoMac *ctx, uint32_t *length)
```

**Description**

Obtains the length of the MAC result. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoMac context. This API can only be called after OH_CryptoMac_SetParam and before OH_CryptoMac_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoMac contexts may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoMac_GetLength(OH_CryptoMac *ctx, uint32_t *length)--><!--Device-OH_Crypto_ErrCode OH_CryptoMac_GetLength(OH_CryptoMac *ctx, uint32_t *length)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) \*ctx | [in] MAC context. Cannot be NULL. |
| uint32_t \*length | [out] Pointer to a uint32_t variable that receives the MAC result length, in bytes. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or length is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

### OH_CryptoMac_Destroy()

```c
void OH_CryptoMac_Destroy(OH_CryptoMac *ctx)
```

**Description**

Destroys the MAC context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again.

<!--Device-void OH_CryptoMac_Destroy(OH_CryptoMac *ctx)--><!--Device-void OH_CryptoMac_Destroy(OH_CryptoMac *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) \*ctx | [in] MAC context. |


