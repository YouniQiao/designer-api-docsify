# crypto_rand.h

## Overview

Defines APIs for a random number generator.

**File to Include**: <CryptoArchitectureKit/crypto_rand.h>

**Library**: libohcrypto.so

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Related module**: [CryptoRandApi](capi-crypto-architecture-kit-cryptorandapi.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) | OH_CryptoRand | Defines a struct for a random number generator, which indicates the context of the random number generator. |

### Functions

| Name | Description |
| -- | -- |
| [OH_Crypto_ErrCode OH_CryptoRand_Create(OH_CryptoRand \*\*ctx)](#oh_cryptorand_create) | Creates a random number generator context. |
| [OH_Crypto_ErrCode OH_CryptoRand_GenerateRandom(OH_CryptoRand \*ctx, int len, Crypto_DataBlob \*out)](#oh_cryptorand_generaterandom) | Generates random numbers. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoRand context. Call order: first call OH_CryptoRand_Create to create a random number generator context. Then call OH_CryptoRand_SetSeed to set the seed, OH_CryptoRand_EnableHardwareEntropy to enable hardware entropy, and OH_CryptoRand_GenerateRandom to generate random numbers in any order, 0 or more times each. Finally, call OH_CryptoRand_Destroy to destroy the random number generator context (once). Different OH_CryptoRand contexts may be used concurrently. |
| [const char \*OH_CryptoRand_GetAlgoName(OH_CryptoRand \*ctx)](#oh_cryptorand_getalgoname) | Obtains the algorithm name of the random number generator. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoRand context. This API can only be called after OH_CryptoRand_Create and before OH_CryptoRand_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoRand contexts may be used concurrently. |
| [OH_Crypto_ErrCode OH_CryptoRand_SetSeed(OH_CryptoRand \*ctx, Crypto_DataBlob \*seed)](#oh_cryptorand_setseed) | Sets the seed of a random number generator. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoRand context. This API can only be called after OH_CryptoRand_Create and before OH_CryptoRand_Destroy. This API can be called 0 or more times. OH_CryptoRand_SetSeed modifies the shared process-wide default random number generator used by software-entropy contexts, so random number generation in other OH_CryptoRand contexts may be affected. For a context with hardware entropy enabled, subsequent OH_CryptoRand_GenerateRandom calls use the hardware entropy source and are not affected by this seed. Different OH_CryptoRand contexts may be used concurrently. |
| [OH_Crypto_ErrCode OH_CryptoRand_EnableHardwareEntropy(OH_CryptoRand \*ctx)](#oh_cryptorand_enablehardwareentropy) | Enables hardware entropy source. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoRand context. This API can only be called after OH_CryptoRand_Create and before OH_CryptoRand_Destroy. This setting affects subsequent OH_CryptoRand_GenerateRandom calls. This API can be called 0 or more times. Different OH_CryptoRand contexts may be used concurrently. |
| [void OH_CryptoRand_Destroy(OH_CryptoRand \*ctx)](#oh_cryptorand_destroy) | Destroys the random number generator context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again. |

## Function description

### OH_CryptoRand_Create()

```c
OH_Crypto_ErrCode OH_CryptoRand_Create(OH_CryptoRand **ctx)
```

**Description**

Creates a random number generator context.

<!--Device-OH_Crypto_ErrCode OH_CryptoRand_Create(OH_CryptoRand **ctx)--><!--Device-OH_Crypto_ErrCode OH_CryptoRand_Create(OH_CryptoRand **ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_CryptoRand_Destroy()](#oh_cryptorand_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*\*ctx | [out] A pointer to the random number generator context. ctx cannot be NULL, *ctx must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

### OH_CryptoRand_GenerateRandom()

```c
OH_Crypto_ErrCode OH_CryptoRand_GenerateRandom(OH_CryptoRand *ctx, int len, Crypto_DataBlob *out)
```

**Description**

Generates random numbers. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoRand context. Call order: first call OH_CryptoRand_Create to create a random number generator context. Then call OH_CryptoRand_SetSeed to set the seed, OH_CryptoRand_EnableHardwareEntropy to enable hardware entropy, and OH_CryptoRand_GenerateRandom to generate random numbers in any order, 0 or more times each. Finally, call OH_CryptoRand_Destroy to destroy the random number generator context (once). Different OH_CryptoRand contexts may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoRand_GenerateRandom(OH_CryptoRand *ctx, int len, Crypto_DataBlob *out)--><!--Device-OH_Crypto_ErrCode OH_CryptoRand_GenerateRandom(OH_CryptoRand *ctx, int len, Crypto_DataBlob *out)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*ctx | [in] Random number generator context. Cannot be NULL. |
| int len | [in] Byte length of the random number. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | [out] A pointer to the **Crypto_DataBlob** struct used to store the random number. The value cannot be NULL. Before calling this method, initialize the structure pointed to by **out** to {0}. Do not pre-allocate out->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or out is NULL, or len is less than or equal to 0.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

### OH_CryptoRand_GetAlgoName()

```c
const char *OH_CryptoRand_GetAlgoName(OH_CryptoRand *ctx)
```

**Description**

Obtains the algorithm name of the random number generator. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoRand context. This API can only be called after OH_CryptoRand_Create and before OH_CryptoRand_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoRand contexts may be used concurrently.

<!--Device-const char *OH_CryptoRand_GetAlgoName(OH_CryptoRand *ctx)--><!--Device-const char *OH_CryptoRand_GetAlgoName(OH_CryptoRand *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*ctx | [in] Random number generator context. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| const char \* | Name of the random number generator algorithm, which does not need to be released by the caller. This value cannot be used after the context is destroyed. |

### OH_CryptoRand_SetSeed()

```c
OH_Crypto_ErrCode OH_CryptoRand_SetSeed(OH_CryptoRand *ctx, Crypto_DataBlob *seed)
```

**Description**

Sets the seed of a random number generator. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoRand context. This API can only be called after OH_CryptoRand_Create and before OH_CryptoRand_Destroy. This API can be called 0 or more times. OH_CryptoRand_SetSeed modifies the shared process-wide default random number generator used by software-entropy contexts, so random number generation in other OH_CryptoRand contexts may be affected. For a context with hardware entropy enabled, subsequent OH_CryptoRand_GenerateRandom calls use the hardware entropy source and are not affected by this seed. Different OH_CryptoRand contexts may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoRand_SetSeed(OH_CryptoRand *ctx, Crypto_DataBlob *seed)--><!--Device-OH_Crypto_ErrCode OH_CryptoRand_SetSeed(OH_CryptoRand *ctx, Crypto_DataBlob *seed)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*ctx | [in] Random number generator context. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*seed | [in] The seed data. This API does not retain the pointer in **seed**. The caller can release **seed** immediately after the API returns a result. The value cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx is NULL, or seed is invalid (seed is NULL, seed->data is NULL, seed->len is 0, or seed->len exceeds INT_MAX).</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

### OH_CryptoRand_EnableHardwareEntropy()

```c
OH_Crypto_ErrCode OH_CryptoRand_EnableHardwareEntropy(OH_CryptoRand *ctx)
```

**Description**

Enables hardware entropy source. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoRand context. This API can only be called after OH_CryptoRand_Create and before OH_CryptoRand_Destroy. This setting affects subsequent OH_CryptoRand_GenerateRandom calls. This API can be called 0 or more times. Different OH_CryptoRand contexts may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoRand_EnableHardwareEntropy(OH_CryptoRand *ctx)--><!--Device-OH_Crypto_ErrCode OH_CryptoRand_EnableHardwareEntropy(OH_CryptoRand *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*ctx | [in] Random number generator context. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

### OH_CryptoRand_Destroy()

```c
void OH_CryptoRand_Destroy(OH_CryptoRand *ctx)
```

**Description**

Destroys the random number generator context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again.

<!--Device-void OH_CryptoRand_Destroy(OH_CryptoRand *ctx)--><!--Device-void OH_CryptoRand_Destroy(OH_CryptoRand *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*ctx | [in] Random number generator context. |


