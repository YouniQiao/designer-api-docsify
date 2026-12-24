# crypto_kdf.h

## Overview

Defines key derivation function (KDF) APIs.

**File to Include**: <CryptoArchitectureKit/crypto_kdf.h>

**Library**: libohcrypto.so

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Related module**: [CryptoKdfApi](capi-crypto-architecture-kit-cryptokdfapi.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_CryptoKdf](capi-cryptokdfapi-oh-cryptokdf.md) | OH_CryptoKdf | Defines a KDF struct, which indicates the KDF context. |
| [OH_CryptoKdfParams](capi-cryptokdfapi-oh-cryptokdfparams.md) | OH_CryptoKdfParams | Defines a KDF parameter struct, which indicates the KDF parameters. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [CryptoKdf_ParamType](#cryptokdf_paramtype) | CryptoKdf_ParamType | Enumerates KDF parameter types. |

### Functions

| Name | Description |
| -- | -- |
| [OH_Crypto_ErrCode OH_CryptoKdfParams_Create(const char \*algoName, OH_CryptoKdfParams \*\*params)](#oh_cryptokdfparams_create) | Creates KDF parameters. |
| [OH_Crypto_ErrCode OH_CryptoKdfParams_SetParam(OH_CryptoKdfParams \*params, CryptoKdf_ParamType type, Crypto_DataBlob \*value)](#oh_cryptokdfparams_setparam) | Sets KDF parameters. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoKdfParams object. This API can only be called after OH_CryptoKdfParams_Create and before OH_CryptoKdfParams_Destroy. This API can be called 0 or more times while the params object is valid, including between OH_CryptoKdf_Derive calls. Different OH_CryptoKdfParams objects may be used concurrently. |
| [void OH_CryptoKdfParams_Destroy(OH_CryptoKdfParams \*params)](#oh_cryptokdfparams_destroy) | Destroys KDF parameters. This API is not concurrency-safe for the same object. Call this API to release the object when it is no longer needed. This API can be called only once. After this call, the object is destroyed and must not be used again. |
| [OH_Crypto_ErrCode OH_CryptoKdf_Create(const char \*algoName, OH_CryptoKdf \*\*ctx)](#oh_cryptokdf_create) | Creates a KDF context based on the given algorithm name. |
| [OH_Crypto_ErrCode OH_CryptoKdf_Derive(OH_CryptoKdf \*ctx, const OH_CryptoKdfParams \*params, int keyLen, Crypto_DataBlob \*key)](#oh_cryptokdf_derive) | Derives a key. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoKdf context. Call order: first call OH_CryptoKdfParams_Create to create a KDF parameter object, then call OH_CryptoKdfParams_SetParam to set KDF parameters (0 or more times), then call OH_CryptoKdf_Create to create a KDF context, then call OH_CryptoKdf_Derive to derive a key (0 or more times), and finally call OH_CryptoKdf_Destroy to destroy the KDF context (once). Calling OH_CryptoKdfParams_SetParam to set KDF parameters may also occur between two OH_CryptoKdf_Derive calls, and OH_CryptoKdfParams_Destroy to destroy the KDF parameter object must be called after the last OH_CryptoKdf_Derive call that uses **params**. Different OH_CryptoKdf contexts may be used concurrently, provided they do not concurrently use or modify the same OH_CryptoKdfParams object. |
| [void OH_CryptoKdf_Destroy(OH_CryptoKdf \*ctx)](#oh_cryptokdf_destroy) | Destroys the KDF context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again. |

## Enum type description

### CryptoKdf_ParamType

```c
enum CryptoKdf_ParamType
```

**Description**

Enumerates KDF parameter types.

<!--Device-enum CryptoKdf_ParamType--><!--Device-enum CryptoKdf_ParamType-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

| Enum item | Description |
| -- | -- |
| CRYPTO_KDF_KEY_DATABLOB = 0 | Key or password of the KDF.<br>**Since**: 20<br><!--Device-CRYPTO_KDF_KEY_DATABLOB = 0--><!--Device-CRYPTO_KDF_KEY_DATABLOB = 0-End--> |
| CRYPTO_KDF_SALT_DATABLOB = 1 | Salt value of the KDF.<br>**Since**: 20<br><!--Device-CRYPTO_KDF_SALT_DATABLOB = 1--><!--Device-CRYPTO_KDF_SALT_DATABLOB = 1-End--> |
| CRYPTO_KDF_INFO_DATABLOB = 2 | Information of the KDF.<br>**Since**: 20<br><!--Device-CRYPTO_KDF_INFO_DATABLOB = 2--><!--Device-CRYPTO_KDF_INFO_DATABLOB = 2-End--> |
| CRYPTO_KDF_ITER_COUNT_INT = 3 | Iteration count of PBKDF2.<br>**Since**: 20<br><!--Device-CRYPTO_KDF_ITER_COUNT_INT = 3--><!--Device-CRYPTO_KDF_ITER_COUNT_INT = 3-End--> |
| CRYPTO_KDF_SCRYPT_N_UINT64 = 4 | Parameter **n** of the SCRYPT KDF.<br>**Since**: 20<br><!--Device-CRYPTO_KDF_SCRYPT_N_UINT64 = 4--><!--Device-CRYPTO_KDF_SCRYPT_N_UINT64 = 4-End--> |
| CRYPTO_KDF_SCRYPT_R_UINT64 = 5 | Parameter **r** of the SCRYPT KDF.<br>**Since**: 20<br><!--Device-CRYPTO_KDF_SCRYPT_R_UINT64 = 5--><!--Device-CRYPTO_KDF_SCRYPT_R_UINT64 = 5-End--> |
| CRYPTO_KDF_SCRYPT_P_UINT64 = 6 | Parameter **p** of the SCRYPT KDF.<br>**Since**: 20<br><!--Device-CRYPTO_KDF_SCRYPT_P_UINT64 = 6--><!--Device-CRYPTO_KDF_SCRYPT_P_UINT64 = 6-End--> |
| CRYPTO_KDF_SCRYPT_MAX_MEM_UINT64 = 7 | Maximum memory parameter of the SCRYPT KDF.<br>**Since**: 20<br><!--Device-CRYPTO_KDF_SCRYPT_MAX_MEM_UINT64 = 7--><!--Device-CRYPTO_KDF_SCRYPT_MAX_MEM_UINT64 = 7-End--> |


## Function description

### OH_CryptoKdfParams_Create()

```c
OH_Crypto_ErrCode OH_CryptoKdfParams_Create(const char *algoName, OH_CryptoKdfParams **params)
```

**Description**

Creates KDF parameters.

<!--Device-OH_Crypto_ErrCode OH_CryptoKdfParams_Create(const char *algoName, OH_CryptoKdfParams **params)--><!--Device-OH_Crypto_ErrCode OH_CryptoKdfParams_Create(const char *algoName, OH_CryptoKdfParams **params)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_CryptoKdfParams_Destroy()](#oh_cryptokdfparams_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*algoName | [in] The KDF algorithm name. Cannot be NULL. Values: - "HKDF", "PBKDF2", "SCRYPT" supported since API version 20. - "X963KDF" supported since API version 22. |
| [OH_CryptoKdfParams](capi-cryptokdfapi-oh-cryptokdfparams.md) \*\*params | [out] A pointer to the KDF parameter. params cannot be NULL, *params must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if algoName or params is NULL, algoName is not a supported KDF type.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

**Reference**:

[OH_CryptoKdfParams_SetParam()](capi-crypto-kdf-h.md#oh_cryptokdfparams_setparam)


### OH_CryptoKdfParams_SetParam()

```c
OH_Crypto_ErrCode OH_CryptoKdfParams_SetParam(OH_CryptoKdfParams *params, CryptoKdf_ParamType type, Crypto_DataBlob *value)
```

**Description**

Sets KDF parameters. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoKdfParams object. This API can only be called after OH_CryptoKdfParams_Create and before OH_CryptoKdfParams_Destroy. This API can be called 0 or more times while the params object is valid, including between OH_CryptoKdf_Derive calls. Different OH_CryptoKdfParams objects may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoKdfParams_SetParam(OH_CryptoKdfParams *params, CryptoKdf_ParamType type, Crypto_DataBlob *value)--><!--Device-OH_Crypto_ErrCode OH_CryptoKdfParams_SetParam(OH_CryptoKdfParams *params, CryptoKdf_ParamType type, Crypto_DataBlob *value)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoKdfParams](capi-cryptokdfapi-oh-cryptokdfparams.md) \*params | [in] KDF parameters. Cannot be NULL. |
| [CryptoKdf_ParamType](capi-crypto-kdf-h.md#cryptokdf_paramtype) type | [in] KDF parameter type. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*value | [in] KDF parameter value. This API performs a deep copy of the data in **value**. The caller can immediately release **value** after the API returns a result. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if params or value is NULL, value->data is NULL, or type is not valid for the KDF algorithm.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation for param copy fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

### OH_CryptoKdfParams_Destroy()

```c
void OH_CryptoKdfParams_Destroy(OH_CryptoKdfParams *params)
```

**Description**

Destroys KDF parameters. This API is not concurrency-safe for the same object. Call this API to release the object when it is no longer needed. This API can be called only once. After this call, the object is destroyed and must not be used again.

<!--Device-void OH_CryptoKdfParams_Destroy(OH_CryptoKdfParams *params)--><!--Device-void OH_CryptoKdfParams_Destroy(OH_CryptoKdfParams *params)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoKdfParams](capi-cryptokdfapi-oh-cryptokdfparams.md) \*params | [in] KDF parameters. |

### OH_CryptoKdf_Create()

```c
OH_Crypto_ErrCode OH_CryptoKdf_Create(const char *algoName, OH_CryptoKdf **ctx)
```

**Description**

Creates a KDF context based on the given algorithm name.

<!--Device-OH_Crypto_ErrCode OH_CryptoKdf_Create(const char *algoName, OH_CryptoKdf **ctx)--><!--Device-OH_Crypto_ErrCode OH_CryptoKdf_Create(const char *algoName, OH_CryptoKdf **ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_CryptoKdf_Destroy()](#oh_cryptokdf_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*algoName | [in] KDF algorithm name. Cannot be NULL. Format: "KDFType\|DigestAlgorithm". Values: - "PBKDF2\|SHA1", "PBKDF2\|SHA224", "PBKDF2\|SHA256", "PBKDF2\|SHA384", "PBKDF2\|SHA512", "PBKDF2\|SM3" supported since API version 20. "PBKDF2\|SHA3-256", "PBKDF2\|SHA3-384", "PBKDF2\|SHA3-512" supported since API version 26.0.0. - "HKDF\|SHA1", "HKDF\|SHA224", "HKDF\|SHA256", "HKDF\|SHA384", "HKDF\|SHA512", "HKDF\|SM3" supported since API version 20. HKDF supports an optional third parameter to specify the mode: "EXTRACT_AND_EXPAND" (default), "EXTRACT_ONLY", "EXPAND_ONLY", e.g. "HKDF\|SHA256\|EXTRACT_ONLY". "HKDF\|SHA3-256", "HKDF\|SHA3-384", "HKDF\|SHA3-512" supported since API version 26.0.0. - "SCRYPT" supported since API version 20. - "X963KDF\|SHA1", "X963KDF\|SHA224", "X963KDF\|SHA256", "X963KDF\|SHA384", "X963KDF\|SHA512" supported since API version 22. "X963KDF\|SHA3-256", "X963KDF\|SHA3-384", "X963KDF\|SHA3-512" supported since API version 26.0.0. |
| [OH_CryptoKdf](capi-cryptokdfapi-oh-cryptokdf.md) \*\*ctx | [out] Pointer to the KDF context pointer. ctx cannot be NULL, *ctx must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if algoName or ctx is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if the algorithm is not supported.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

**Reference**:

[OH_CryptoKdf_Derive()](capi-crypto-kdf-h.md#oh_cryptokdf_derive)


### OH_CryptoKdf_Derive()

```c
OH_Crypto_ErrCode OH_CryptoKdf_Derive(OH_CryptoKdf *ctx, const OH_CryptoKdfParams *params, int keyLen, Crypto_DataBlob *key)
```

**Description**

Derives a key. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoKdf context. Call order: first call OH_CryptoKdfParams_Create to create a KDF parameter object, then call OH_CryptoKdfParams_SetParam to set KDF parameters (0 or more times), then call OH_CryptoKdf_Create to create a KDF context, then call OH_CryptoKdf_Derive to derive a key (0 or more times), and finally call OH_CryptoKdf_Destroy to destroy the KDF context (once). Calling OH_CryptoKdfParams_SetParam to set KDF parameters may also occur between two OH_CryptoKdf_Derive calls, and OH_CryptoKdfParams_Destroy to destroy the KDF parameter object must be called after the last OH_CryptoKdf_Derive call that uses **params**. Different OH_CryptoKdf contexts may be used concurrently, provided they do not concurrently use or modify the same OH_CryptoKdfParams object.

<!--Device-OH_Crypto_ErrCode OH_CryptoKdf_Derive(OH_CryptoKdf *ctx, const OH_CryptoKdfParams *params, int keyLen, Crypto_DataBlob *key)--><!--Device-OH_Crypto_ErrCode OH_CryptoKdf_Derive(OH_CryptoKdf *ctx, const OH_CryptoKdfParams *params, int keyLen, Crypto_DataBlob *key)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoKdf](capi-cryptokdfapi-oh-cryptokdf.md) \*ctx | [in] KDF context. Cannot be NULL. |
| [const OH_CryptoKdfParams](capi-cryptokdfapi-oh-cryptokdfparams.md) \*params | [in] KDF parameters. Cannot be NULL. |
| int keyLen | [in] Byte length of the derived key. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*key | [out] A pointer to the **Crypto_DataBlob** struct used to store the derived key. The value cannot be NULL. Before calling this method, initialize the structure pointed to by **key** to {0}. Do not pre-allocate key->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx, params, or key is NULL, or keyLen is less than or equal to 0, or required parameters are missing (e.g. HKDF key, Scrypt password or salt).</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if the algorithm is not supported.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if the key derivation fails.</li> </ul> |

### OH_CryptoKdf_Destroy()

```c
void OH_CryptoKdf_Destroy(OH_CryptoKdf *ctx)
```

**Description**

Destroys the KDF context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again.

<!--Device-void OH_CryptoKdf_Destroy(OH_CryptoKdf *ctx)--><!--Device-void OH_CryptoKdf_Destroy(OH_CryptoKdf *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoKdf](capi-cryptokdfapi-oh-cryptokdf.md) \*ctx | [in] KDF context. |


