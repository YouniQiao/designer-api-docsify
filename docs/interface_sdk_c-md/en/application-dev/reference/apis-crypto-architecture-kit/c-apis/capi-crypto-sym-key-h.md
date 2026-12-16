# crypto_sym_key.h

## Overview

Provides APIs for symmetric keys.

**File to Include**: <CryptoArchitectureKit/crypto_sym_key.h>

**Library**: libohcrypto.so

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Related module**: [CryptoSymKeyApi](capi-crypto-architecture-kit-cryptosymkeyapi.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_CryptoSymKey](capi-cryptosymkeyapi-oh-cryptosymkey.md) | OH_CryptoSymKey | Defines a symmetric key struct. |
| [OH_CryptoSymKeyGenerator](capi-cryptosymkeyapi-oh-cryptosymkeygenerator.md) | OH_CryptoSymKeyGenerator | Defines a struct for a symmetric key generator. |

### Functions

| Name | Description |
| -- | -- |
| [OH_Crypto_ErrCode OH_CryptoSymKeyGenerator_Create(const char \*algoName, OH_CryptoSymKeyGenerator \*\*ctx)](#oh_cryptosymkeygenerator_create) | Creates a symmetric key generator instance based on the given algorithm name. For example, **AES256**. |
| [OH_Crypto_ErrCode OH_CryptoSymKeyGenerator_Generate(OH_CryptoSymKeyGenerator \*ctx, OH_CryptoSymKey \*\*keyCtx)](#oh_cryptosymkeygenerator_generate) | Generates a symmetric key randomly. |
| [OH_Crypto_ErrCode OH_CryptoSymKeyGenerator_Convert(OH_CryptoSymKeyGenerator \*ctx, const Crypto_DataBlob \*keyData, OH_CryptoSymKey \*\*keyCtx)](#oh_cryptosymkeygenerator_convert) | Converts binary data into a symmetric key. |
| [const char \*OH_CryptoSymKeyGenerator_GetAlgoName(OH_CryptoSymKeyGenerator \*ctx)](#oh_cryptosymkeygenerator_getalgoname) | Obtains the algorithm name of the symmetric key generator instance. |
| [void OH_CryptoSymKeyGenerator_Destroy(OH_CryptoSymKeyGenerator \*ctx)](#oh_cryptosymkeygenerator_destroy) | Destroys the symmetric key generator. |
| [const char \*OH_CryptoSymKey_GetAlgoName(OH_CryptoSymKey \*keyCtx)](#oh_cryptosymkey_getalgoname) | Obtains the algorithm name of a symmetric key. |
| [OH_Crypto_ErrCode OH_CryptoSymKey_GetKeyData(OH_CryptoSymKey \*keyCtx, Crypto_DataBlob \*out)](#oh_cryptosymkey_getkeydata) | Obtains the data of a symmetric key. |
| [void OH_CryptoSymKey_Destroy(OH_CryptoSymKey \*keyCtx)](#oh_cryptosymkey_destroy) | Destroys a symmetric key instance. |

## Function description

### OH_CryptoSymKeyGenerator_Create()

```c
OH_Crypto_ErrCode OH_CryptoSymKeyGenerator_Create(const char *algoName, OH_CryptoSymKeyGenerator **ctx)
```

**Description**

Creates a symmetric key generator instance based on the given algorithm name. For example, **AES256**.

<!--Device-OH_Crypto_ErrCode OH_CryptoSymKeyGenerator_Create(const char *algoName, OH_CryptoSymKeyGenerator **ctx)--><!--Device-OH_Crypto_ErrCode OH_CryptoSymKeyGenerator_Create(const char *algoName, OH_CryptoSymKeyGenerator **ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Resource release**: [OH_CryptoSymKeyGenerator_Destroy()](#oh_cryptosymkeygenerator_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*algoName | [in] Symmetric key algorithm name. Cannot be NULL. Values: - "AES128", "AES192", "AES256", "3DES192", "HMAC\|SHA1", "HMAC\|SHA224", "HMAC\|SHA256", "HMAC\|SHA384", "HMAC\|SHA512", "HMAC\|SM3", "HMAC\|MD5" supported since API version 12. "HMAC\|SHA3-256", "HMAC\|SHA3-384", "HMAC\|SHA3-512" supported since API version 26.0.0. - "SM4_128" supported since API version 12. - "DES64" supported since API version 20. - "ChaCha20" supported since API version 22. - "RC2", "RC4", "Blowfish", "CAST" supported since API version 26.0.0. Note: only key conversion is supported, random generation is not. |
| [OH_CryptoSymKeyGenerator](capi-cryptosymkeyapi-oh-cryptosymkeygenerator.md) \*\*ctx | [out] Pointer to the symmetric key generator pointer. ctx cannot be NULL, *ctx must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or algoName is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if the algorithm is not supported.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

**Reference**:

[OH_CryptoSymKeyGenerator_Generate()](capi-crypto-sym-key-h.md#oh_cryptosymkeygenerator_generate)
[OH_CryptoSymKeyGenerator_Convert()](capi-crypto-sym-key-h.md#oh_cryptosymkeygenerator_convert)


### OH_CryptoSymKeyGenerator_Generate()

```c
OH_Crypto_ErrCode OH_CryptoSymKeyGenerator_Generate(OH_CryptoSymKeyGenerator *ctx, OH_CryptoSymKey **keyCtx)
```

**Description**

Generates a symmetric key randomly.

<!--Device-OH_Crypto_ErrCode OH_CryptoSymKeyGenerator_Generate(OH_CryptoSymKeyGenerator *ctx, OH_CryptoSymKey **keyCtx)--><!--Device-OH_Crypto_ErrCode OH_CryptoSymKeyGenerator_Generate(OH_CryptoSymKeyGenerator *ctx, OH_CryptoSymKey **keyCtx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Resource release**: [OH_CryptoSymKey_Destroy()](#oh_cryptosymkey_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSymKeyGenerator](capi-cryptosymkeyapi-oh-cryptosymkeygenerator.md) \*ctx | [in] Symmetric key generator. Cannot be NULL. |
| [OH_CryptoSymKey](capi-cryptosymkeyapi-oh-cryptosymkey.md) \*\*keyCtx | [out] Pointer to the symmetric key pointer. keyCtx cannot be NULL, *keyCtx must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or keyCtx is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_INVALID_CALL](capi-crypto-common-h.md#oh_crypto_errcode) if the function call is invalid. Possible causes: the algorithm does not support random key generation (e.g. RC2, RC4, Blowfish, CAST), use OH_CryptoSymKeyGenerator_Convert interface instead. (new in API version 26.0.0)</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

### OH_CryptoSymKeyGenerator_Convert()

```c
OH_Crypto_ErrCode OH_CryptoSymKeyGenerator_Convert(OH_CryptoSymKeyGenerator *ctx, const Crypto_DataBlob *keyData, OH_CryptoSymKey **keyCtx)
```

**Description**

Converts binary data into a symmetric key.

<!--Device-OH_Crypto_ErrCode OH_CryptoSymKeyGenerator_Convert(OH_CryptoSymKeyGenerator *ctx, const Crypto_DataBlob *keyData, OH_CryptoSymKey **keyCtx)--><!--Device-OH_Crypto_ErrCode OH_CryptoSymKeyGenerator_Convert(OH_CryptoSymKeyGenerator *ctx, const Crypto_DataBlob *keyData, OH_CryptoSymKey **keyCtx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Resource release**: [OH_CryptoSymKey_Destroy()](#oh_cryptosymkey_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSymKeyGenerator](capi-cryptosymkeyapi-oh-cryptosymkeygenerator.md) \*ctx | [in] Symmetric key generator. Cannot be NULL. |
| [const Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*keyData | [in] Data used to generate the symmetric key. Cannot be NULL. |
| [OH_CryptoSymKey](capi-cryptosymkeyapi-oh-cryptosymkey.md) \*\*keyCtx | [out] Pointer to the symmetric key pointer. keyCtx cannot be NULL, *keyCtx must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx, keyData, or keyCtx is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

### OH_CryptoSymKeyGenerator_GetAlgoName()

```c
const char *OH_CryptoSymKeyGenerator_GetAlgoName(OH_CryptoSymKeyGenerator *ctx)
```

**Description**

Obtains the algorithm name of the symmetric key generator instance.

<!--Device-const char *OH_CryptoSymKeyGenerator_GetAlgoName(OH_CryptoSymKeyGenerator *ctx)--><!--Device-const char *OH_CryptoSymKeyGenerator_GetAlgoName(OH_CryptoSymKeyGenerator *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSymKeyGenerator](capi-cryptosymkeyapi-oh-cryptosymkeygenerator.md) \*ctx | [in] Symmetric key generator. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| const char \* | Name of the symmetric key algorithm, which does not need to be released by the caller. This value cannot be used after the generator instance is destroyed. |

### OH_CryptoSymKeyGenerator_Destroy()

```c
void OH_CryptoSymKeyGenerator_Destroy(OH_CryptoSymKeyGenerator *ctx)
```

**Description**

Destroys the symmetric key generator.

<!--Device-void OH_CryptoSymKeyGenerator_Destroy(OH_CryptoSymKeyGenerator *ctx)--><!--Device-void OH_CryptoSymKeyGenerator_Destroy(OH_CryptoSymKeyGenerator *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSymKeyGenerator](capi-cryptosymkeyapi-oh-cryptosymkeygenerator.md) \*ctx | [in] Symmetric key generator. |

### OH_CryptoSymKey_GetAlgoName()

```c
const char *OH_CryptoSymKey_GetAlgoName(OH_CryptoSymKey *keyCtx)
```

**Description**

Obtains the algorithm name of a symmetric key.

<!--Device-const char *OH_CryptoSymKey_GetAlgoName(OH_CryptoSymKey *keyCtx)--><!--Device-const char *OH_CryptoSymKey_GetAlgoName(OH_CryptoSymKey *keyCtx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSymKey](capi-cryptosymkeyapi-oh-cryptosymkey.md) \*keyCtx | [in] Symmetric key. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| const char \* | Algorithm name, which does not need to be released by the caller and cannot be used after the key is destroyed. |

### OH_CryptoSymKey_GetKeyData()

```c
OH_Crypto_ErrCode OH_CryptoSymKey_GetKeyData(OH_CryptoSymKey *keyCtx, Crypto_DataBlob *out)
```

**Description**

Obtains the data of a symmetric key.

<!--Device-OH_Crypto_ErrCode OH_CryptoSymKey_GetKeyData(OH_CryptoSymKey *keyCtx, Crypto_DataBlob *out)--><!--Device-OH_Crypto_ErrCode OH_CryptoSymKey_GetKeyData(OH_CryptoSymKey *keyCtx, Crypto_DataBlob *out)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSymKey](capi-cryptosymkeyapi-oh-cryptosymkey.md) \*keyCtx | [in] Symmetric key. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | [out] Pointer to the Crypto_DataBlob structure for storing the key data. Cannot be NULL. Initialize out to {0} before calling. Do not pre-allocate out->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if keyCtx or out is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

### OH_CryptoSymKey_Destroy()

```c
void OH_CryptoSymKey_Destroy(OH_CryptoSymKey *keyCtx)
```

**Description**

Destroys a symmetric key instance.

<!--Device-void OH_CryptoSymKey_Destroy(OH_CryptoSymKey *keyCtx)--><!--Device-void OH_CryptoSymKey_Destroy(OH_CryptoSymKey *keyCtx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSymKey](capi-cryptosymkeyapi-oh-cryptosymkey.md) \*keyCtx | [in] Symmetric key. |


