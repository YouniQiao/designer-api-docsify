# crypto_digest.h

## Overview

Defines APIs for MD algorithms.

**File to Include**: <CryptoArchitectureKit/crypto_digest.h>

**Library**: libohcrypto.so

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Related module**: [CryptoDigestApi](capi-crypto-architecture-kit-cryptodigestapi.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) | OH_CryptoDigest | Defines a struct, which indicates the digest context. |

### Functions

| Name | Description |
| -- | -- |
| [OH_Crypto_ErrCode OH_CryptoDigest_Create(const char \*algoName, OH_CryptoDigest \*\*ctx)](#oh_cryptodigest_create) | Creates a digest context based on the given algorithm name. |
| [OH_Crypto_ErrCode OH_CryptoDigest_Update(OH_CryptoDigest \*ctx, Crypto_DataBlob \*in)](#oh_cryptodigest_update) | Updates the digest data. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoDigest context. Call order: first call OH_CryptoDigest_Create to create a digest context, then call OH_CryptoDigest_Update to update the digest data (0 or more times), then call OH_CryptoDigest_Final to finalize the digest operation (once), and finally call OH_DigestCrypto_Destroy to destroy the digest context (once). Different OH_CryptoDigest contexts may be used concurrently. |
| [OH_Crypto_ErrCode OH_CryptoDigest_Final(OH_CryptoDigest \*ctx, Crypto_DataBlob \*out)](#oh_cryptodigest_final) | Finalizes the digest operation and outputs the digest result. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoDigest context. Call order: first call OH_CryptoDigest_Create to create a digest context, then call OH_CryptoDigest_Update to update the digest data (0 or more times), then call OH_CryptoDigest_Final to finalize the digest operation (once), and finally call OH_DigestCrypto_Destroy to destroy the digest context (once). Different OH_CryptoDigest contexts may be used concurrently. |
| [uint32_t OH_CryptoDigest_GetLength(OH_CryptoDigest \*ctx)](#oh_cryptodigest_getlength) | Obtains the length of the digest result. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoDigest context. This API can only be called after OH_CryptoDigest_Create and before OH_DigestCrypto_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoDigest contexts may be used concurrently. |
| [const char \*OH_CryptoDigest_GetAlgoName(OH_CryptoDigest \*ctx)](#oh_cryptodigest_getalgoname) | Obtains the name of the algorithm used for generating the digest context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoDigest context. This API can only be called after OH_CryptoDigest_Create and before OH_DigestCrypto_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoDigest contexts may be used concurrently. |
| [void OH_DigestCrypto_Destroy(OH_CryptoDigest \*ctx)](#oh_digestcrypto_destroy) | Destroys the digest context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again. |

## Function description

### OH_CryptoDigest_Create()

```c
OH_Crypto_ErrCode OH_CryptoDigest_Create(const char *algoName, OH_CryptoDigest **ctx)
```

**Description**

Creates a digest context based on the given algorithm name.

<!--Device-OH_Crypto_ErrCode OH_CryptoDigest_Create(const char *algoName, OH_CryptoDigest **ctx)--><!--Device-OH_Crypto_ErrCode OH_CryptoDigest_Create(const char *algoName, OH_CryptoDigest **ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Resource release**: [OH_DigestCrypto_Destroy()](#oh_digestcrypto_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*algoName | [in] Digest algorithm name. Cannot be NULL. Values: - "SHA1", "SHA224", "SHA256", "SHA384", "SHA512", "MD5", "SM3" supported since API version 12. - "SHA3-256", "SHA3-384", "SHA3-512" supported since API version 22. |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*\*ctx | [out] A pointer to the digest context. ctx cannot be NULL, *ctx must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx is NULL, algoName is NULL, algoName is not a supported digest algorithm name.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if the digest operation fails.</li> </ul> |

**Reference**:

[OH_CryptoDigest_Update()](capi-crypto-digest-h.md#oh_cryptodigest_update)


### OH_CryptoDigest_Update()

```c
OH_Crypto_ErrCode OH_CryptoDigest_Update(OH_CryptoDigest *ctx, Crypto_DataBlob *in)
```

**Description**

Updates the digest data. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoDigest context. Call order: first call OH_CryptoDigest_Create to create a digest context, then call OH_CryptoDigest_Update to update the digest data (0 or more times), then call OH_CryptoDigest_Final to finalize the digest operation (once), and finally call OH_DigestCrypto_Destroy to destroy the digest context (once). Different OH_CryptoDigest contexts may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoDigest_Update(OH_CryptoDigest *ctx, Crypto_DataBlob *in)--><!--Device-OH_Crypto_ErrCode OH_CryptoDigest_Update(OH_CryptoDigest *ctx, Crypto_DataBlob *in)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*ctx | [in] Digest context. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*in | [in] The data whose digest is to be calculated. The value cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or in is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if the digest update fails.</li> </ul> |

**Reference**:

[OH_CryptoDigest_Final()](capi-crypto-digest-h.md#oh_cryptodigest_final)


### OH_CryptoDigest_Final()

```c
OH_Crypto_ErrCode OH_CryptoDigest_Final(OH_CryptoDigest *ctx, Crypto_DataBlob *out)
```

**Description**

Finalizes the digest operation and outputs the digest result. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoDigest context. Call order: first call OH_CryptoDigest_Create to create a digest context, then call OH_CryptoDigest_Update to update the digest data (0 or more times), then call OH_CryptoDigest_Final to finalize the digest operation (once), and finally call OH_DigestCrypto_Destroy to destroy the digest context (once). Different OH_CryptoDigest contexts may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoDigest_Final(OH_CryptoDigest *ctx, Crypto_DataBlob *out)--><!--Device-OH_Crypto_ErrCode OH_CryptoDigest_Final(OH_CryptoDigest *ctx, Crypto_DataBlob *out)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*ctx | [in] Digest context. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | [out] A pointer to the **Crypto_DataBlob** struct used to store the digest result. The value cannot be NULL. Before calling this method, initialize the structure pointed to by **out** to {0}. Do not pre-allocate out->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or out is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if the digest final operation fails.</li> </ul> |

### OH_CryptoDigest_GetLength()

```c
uint32_t OH_CryptoDigest_GetLength(OH_CryptoDigest *ctx)
```

**Description**

Obtains the length of the digest result. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoDigest context. This API can only be called after OH_CryptoDigest_Create and before OH_DigestCrypto_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoDigest contexts may be used concurrently.

<!--Device-uint32_t OH_CryptoDigest_GetLength(OH_CryptoDigest *ctx)--><!--Device-uint32_t OH_CryptoDigest_GetLength(OH_CryptoDigest *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*ctx | [in] Digest context. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| uint32_t | Length of the digest result, in bytes. Returns **401** if the input parameter **ctx** is NULL; returns **0** in other failure scenarios. |

### OH_CryptoDigest_GetAlgoName()

```c
const char *OH_CryptoDigest_GetAlgoName(OH_CryptoDigest *ctx)
```

**Description**

Obtains the name of the algorithm used for generating the digest context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoDigest context. This API can only be called after OH_CryptoDigest_Create and before OH_DigestCrypto_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoDigest contexts may be used concurrently.

<!--Device-const char *OH_CryptoDigest_GetAlgoName(OH_CryptoDigest *ctx)--><!--Device-const char *OH_CryptoDigest_GetAlgoName(OH_CryptoDigest *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*ctx | [in] Digest context. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| const char \* | Name of the digest algorithm, which does not need to be released by the caller. This value cannot be used after the context is destroyed. |

### OH_DigestCrypto_Destroy()

```c
void OH_DigestCrypto_Destroy(OH_CryptoDigest *ctx)
```

**Description**

Destroys the digest context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again.

<!--Device-void OH_DigestCrypto_Destroy(OH_CryptoDigest *ctx)--><!--Device-void OH_DigestCrypto_Destroy(OH_CryptoDigest *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*ctx | [in] Digest context. |


