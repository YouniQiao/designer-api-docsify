# crypto_asym_cipher.h

## Overview

Defines APIs for asymmetric encryption and decryption.

**File to Include**: <CryptoArchitectureKit/crypto_asym_cipher.h>

**Library**: libohcrypto.so

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Related module**: [CryptoAsymCipherApi](capi-crypto-architecture-kit-cryptoasymcipherapi.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_CryptoAsymCipher](capi-cryptoasymcipherapi-oh-cryptoasymcipher.md) | OH_CryptoAsymCipher | Defines an asymmetric cipher struct, indicating the asymmetric cipher context. |
| [OH_CryptoSm2CiphertextSpec](capi-cryptoasymcipherapi-oh-cryptosm2ciphertextspec.md) | OH_CryptoSm2CiphertextSpec | Defines a struct for SM2 ciphertext specifications. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [CryptoSm2CiphertextSpec_item](#cryptosm2ciphertextspec_item) | CryptoSm2CiphertextSpec_item | Defines the type of SM2 ciphertext specification items. |

### Functions

| Name | Description |
| -- | -- |
| [OH_Crypto_ErrCode OH_CryptoAsymCipher_Create(const char \*algoName, OH_CryptoAsymCipher \*\*ctx)](#oh_cryptoasymcipher_create) | Creates an asymmetric cipher context based on the given algorithm name. |
| [OH_Crypto_ErrCode OH_CryptoAsymCipher_Init(OH_CryptoAsymCipher \*ctx, Crypto_CipherMode mode, OH_CryptoKeyPair \*key)](#oh_cryptoasymcipher_init) | Initializes the asymmetric cipher context using the given cipher mode and key. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoAsymCipher context. Call order: first call OH_CryptoAsymCipher_Create to create a context (once), then call OH_CryptoAsymCipher_Init to initialize the context (once), then call OH_CryptoAsymCipher_Final to perform encryption or decryption (1 or more times), and finally call OH_CryptoAsymCipher_Destroy to destroy the context (once). Different OH_CryptoAsymCipher contexts may be used concurrently, provided they do not share key pair objects. |
| [OH_Crypto_ErrCode OH_CryptoAsymCipher_Final(OH_CryptoAsymCipher \*ctx, const Crypto_DataBlob \*in, Crypto_DataBlob \*out)](#oh_cryptoasymcipher_final) | Finalizes the cipher operation. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoAsymCipher context. Call order: first call OH_CryptoAsymCipher_Create to create a context (once), then call OH_CryptoAsymCipher_Init to initialize the context (once), then call OH_CryptoAsymCipher_Final to perform encryption or decryption (1 or more times), and finally call OH_CryptoAsymCipher_Destroy to destroy the context (once). Different OH_CryptoAsymCipher contexts may be used concurrently, provided they do not share key pair objects. |
| [void OH_CryptoAsymCipher_Destroy(OH_CryptoAsymCipher \*ctx)](#oh_cryptoasymcipher_destroy) | Destroys the asymmetric cipher context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again. |
| [OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_Create(Crypto_DataBlob \*sm2Ciphertext, OH_CryptoSm2CiphertextSpec \*\*spec)](#oh_cryptosm2ciphertextspec_create) | Creates SM2 ciphertext specifications. |
| [OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_GetItem(OH_CryptoSm2CiphertextSpec \*spec, CryptoSm2CiphertextSpec_item item, Crypto_DataBlob \*out)](#oh_cryptosm2ciphertextspec_getitem) | Obtains a specified item in SM2 ciphertext specifications. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoSm2CiphertextSpec object. This API can only be called after OH_CryptoSm2CiphertextSpec_Create and before OH_CryptoSm2CiphertextSpec_Destroy. This API can be called 0 or more times while the object is valid. Different OH_CryptoSm2CiphertextSpec objects may be used concurrently. |
| [OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_SetItem(OH_CryptoSm2CiphertextSpec \*spec, CryptoSm2CiphertextSpec_item item, Crypto_DataBlob \*in)](#oh_cryptosm2ciphertextspec_setitem) | Sets a specified item in the SM2 ciphertext specifications. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoSm2CiphertextSpec object. This API can only be called after OH_CryptoSm2CiphertextSpec_Create and before OH_CryptoSm2CiphertextSpec_Destroy. This API can be called 0 or more times while the object is valid. Different OH_CryptoSm2CiphertextSpec objects may be used concurrently. |
| [OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_Encode(OH_CryptoSm2CiphertextSpec \*spec, Crypto_DataBlob \*out)](#oh_cryptosm2ciphertextspec_encode) | Encodes the SM2 ciphertext specifications into DER-format ciphertext. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoSm2CiphertextSpec object. This API can only be called after OH_CryptoSm2CiphertextSpec_Create and before OH_CryptoSm2CiphertextSpec_Destroy. This API can be called 0 or more times while the object is valid. Different OH_CryptoSm2CiphertextSpec objects may be used concurrently. |
| [void OH_CryptoSm2CiphertextSpec_Destroy(OH_CryptoSm2CiphertextSpec \*spec)](#oh_cryptosm2ciphertextspec_destroy) | Destroys SM2 ciphertext specifications. This API is not concurrency-safe for the same object. Call this API to release the object when it is no longer needed. This API can be called only once. After this call, the object is destroyed and must not be used again. |

## Enum type description

### CryptoSm2CiphertextSpec_item

```c
enum CryptoSm2CiphertextSpec_item
```

**Description**

Defines the type of SM2 ciphertext specification items.

<!--Device-enum CryptoSm2CiphertextSpec_item--><!--Device-enum CryptoSm2CiphertextSpec_item-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

| Enum item | Description |
| -- | -- |
| CRYPTO_SM2_CIPHERTEXT_C1_X = 0 | Public key x, also called C1x.<br>**Since**: 20<br><!--Device-CRYPTO_SM2_CIPHERTEXT_C1_X = 0--><!--Device-CRYPTO_SM2_CIPHERTEXT_C1_X = 0-End--> |
| CRYPTO_SM2_CIPHERTEXT_C1_Y = 1 | Public key y, also known as C1y.<br>**Since**: 20<br><!--Device-CRYPTO_SM2_CIPHERTEXT_C1_Y = 1--><!--Device-CRYPTO_SM2_CIPHERTEXT_C1_Y = 1-End--> |
| CRYPTO_SM2_CIPHERTEXT_C2 = 2 | Ciphertext data, also known as C2.<br>**Since**: 20<br><!--Device-CRYPTO_SM2_CIPHERTEXT_C2 = 2--><!--Device-CRYPTO_SM2_CIPHERTEXT_C2 = 2-End--> |
| CRYPTO_SM2_CIPHERTEXT_C3 = 3 | Message digest (hash value), also known as C3.<br>**Since**: 20<br><!--Device-CRYPTO_SM2_CIPHERTEXT_C3 = 3--><!--Device-CRYPTO_SM2_CIPHERTEXT_C3 = 3-End--> |


## Function description

### OH_CryptoAsymCipher_Create()

```c
OH_Crypto_ErrCode OH_CryptoAsymCipher_Create(const char *algoName, OH_CryptoAsymCipher **ctx)
```

**Description**

Creates an asymmetric cipher context based on the given algorithm name.

<!--Device-OH_Crypto_ErrCode OH_CryptoAsymCipher_Create(const char *algoName, OH_CryptoAsymCipher **ctx)--><!--Device-OH_Crypto_ErrCode OH_CryptoAsymCipher_Create(const char *algoName, OH_CryptoAsymCipher **ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_CryptoAsymCipher_Destroy()](#oh_cryptoasymcipher_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*algoName | [in] Asymmetric cipher algorithm name. Cannot be NULL. Values: - RSA algorithm PKCS1 padding mode: "RSA\|PKCS1". - RSA algorithm OAEP padding mode: Format "RSA\|PKCS1_OAEP\|Digest\|MGF1Digest", e.g. "RSA\|PKCS1_OAEP\|SHA256\|MGF1_SHA256". Digest supports "MD5", "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". MGF1 digest supports "MGF1_SHA1", "MGF1_SHA224", "MGF1_SHA256", "MGF1_SHA384", "MGF1_SHA512". - RSA algorithm NoPadding padding mode: "RSA\|NoPadding". - SM2 algorithm: Format "SM2\|Digest", e.g. "SM2\|SM3". Digest supports "MD5", "SHA1", "SHA224", "SHA256", "SHA384", "SHA512", "SM3". |
| [OH_CryptoAsymCipher](capi-cryptoasymcipherapi-oh-cryptoasymcipher.md) \*\*ctx | [out] Pointer to the asymmetric cipher context pointer. ctx cannot be NULL, *ctx must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if algoName or ctx is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if the algorithm is not supported.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

**Reference**:

[OH_CryptoAsymCipher_Init()](capi-crypto-asym-cipher-h.md#oh_cryptoasymcipher_init)


### OH_CryptoAsymCipher_Init()

```c
OH_Crypto_ErrCode OH_CryptoAsymCipher_Init(OH_CryptoAsymCipher *ctx, Crypto_CipherMode mode, OH_CryptoKeyPair *key)
```

**Description**

Initializes the asymmetric cipher context using the given cipher mode and key. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoAsymCipher context. Call order: first call OH_CryptoAsymCipher_Create to create a context (once), then call OH_CryptoAsymCipher_Init to initialize the context (once), then call OH_CryptoAsymCipher_Final to perform encryption or decryption (1 or more times), and finally call OH_CryptoAsymCipher_Destroy to destroy the context (once). Different OH_CryptoAsymCipher contexts may be used concurrently, provided they do not share key pair objects.

<!--Device-OH_Crypto_ErrCode OH_CryptoAsymCipher_Init(OH_CryptoAsymCipher *ctx, Crypto_CipherMode mode, OH_CryptoKeyPair *key)--><!--Device-OH_Crypto_ErrCode OH_CryptoAsymCipher_Init(OH_CryptoAsymCipher *ctx, Crypto_CipherMode mode, OH_CryptoKeyPair *key)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoAsymCipher](capi-cryptoasymcipherapi-oh-cryptoasymcipher.md) \*ctx | [in] Asymmetric cipher context. Cannot be NULL. |
| [Crypto_CipherMode](capi-crypto-common-h.md#crypto_ciphermode) mode | [in] Cipher mode, encryption or decryption. |
| [OH_CryptoKeyPair](capi-cryptoasymkeyapi-oh-cryptokeypair.md) \*key | [in] Asymmetric key pair. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or key is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if cipher init fails.</li> </ul> |

**Reference**:

[OH_CryptoAsymCipher_Final()](capi-crypto-asym-cipher-h.md#oh_cryptoasymcipher_final)


### OH_CryptoAsymCipher_Final()

```c
OH_Crypto_ErrCode OH_CryptoAsymCipher_Final(OH_CryptoAsymCipher *ctx, const Crypto_DataBlob *in, Crypto_DataBlob *out)
```

**Description**

Finalizes the cipher operation. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoAsymCipher context. Call order: first call OH_CryptoAsymCipher_Create to create a context (once), then call OH_CryptoAsymCipher_Init to initialize the context (once), then call OH_CryptoAsymCipher_Final to perform encryption or decryption (1 or more times), and finally call OH_CryptoAsymCipher_Destroy to destroy the context (once). Different OH_CryptoAsymCipher contexts may be used concurrently, provided they do not share key pair objects.

<!--Device-OH_Crypto_ErrCode OH_CryptoAsymCipher_Final(OH_CryptoAsymCipher *ctx, const Crypto_DataBlob *in, Crypto_DataBlob *out)--><!--Device-OH_Crypto_ErrCode OH_CryptoAsymCipher_Final(OH_CryptoAsymCipher *ctx, const Crypto_DataBlob *in, Crypto_DataBlob *out)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoAsymCipher](capi-cryptoasymcipherapi-oh-cryptoasymcipher.md) \*ctx | [in] Asymmetric cipher context. Cannot be NULL. |
| [const Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*in | [in] Data to be encrypted or decrypted. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | [out] Pointer to the Crypto_DataBlob structure for storing the encrypted or decrypted result. Cannot be NULL. Initialize out to {0} before calling. Do not pre-allocate out->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx, in, or out is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if the cipher operation fails. The possible causes are as follows: During encryption using RSA, the length of the plaintext exceeds the maximum length allowed by the key length and padding mode. During decryption using RSA, the key is incorrect or the ciphertext is damaged. During decryption using SM2, the key is incorrect or the ciphertext is damaged. The ASN.1 structure of the SM2 ciphertext is invalid.</li> </ul> |

### OH_CryptoAsymCipher_Destroy()

```c
void OH_CryptoAsymCipher_Destroy(OH_CryptoAsymCipher *ctx)
```

**Description**

Destroys the asymmetric cipher context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again.

<!--Device-void OH_CryptoAsymCipher_Destroy(OH_CryptoAsymCipher *ctx)--><!--Device-void OH_CryptoAsymCipher_Destroy(OH_CryptoAsymCipher *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoAsymCipher](capi-cryptoasymcipherapi-oh-cryptoasymcipher.md) \*ctx | [in] Asymmetric cipher context. |

### OH_CryptoSm2CiphertextSpec_Create()

```c
OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_Create(Crypto_DataBlob *sm2Ciphertext, OH_CryptoSm2CiphertextSpec **spec)
```

**Description**

Creates SM2 ciphertext specifications.

<!--Device-OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_Create(Crypto_DataBlob *sm2Ciphertext, OH_CryptoSm2CiphertextSpec **spec)--><!--Device-OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_Create(Crypto_DataBlob *sm2Ciphertext, OH_CryptoSm2CiphertextSpec **spec)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_CryptoSm2CiphertextSpec_Destroy()](#oh_cryptosm2ciphertextspec_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*sm2Ciphertext | [in] SM2 ciphertext in DER format. If NULL, an empty SM2 ciphertext specification is created. |
| [OH_CryptoSm2CiphertextSpec](capi-cryptoasymcipherapi-oh-cryptosm2ciphertextspec.md) \*\*spec | [out] Pointer to the SM2 ciphertext specification pointer. spec cannot be NULL, *spec must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if spec is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if parsing SM2 ciphertext fails. Possible causes: the input data is not valid DER-encoded SM2 ciphertext.</li> </ul> |

**Reference**:

[OH_CryptoSm2CiphertextSpec_GetItem()](capi-crypto-asym-cipher-h.md#oh_cryptosm2ciphertextspec_getitem)
[OH_CryptoSm2CiphertextSpec_SetItem()](capi-crypto-asym-cipher-h.md#oh_cryptosm2ciphertextspec_setitem)


### OH_CryptoSm2CiphertextSpec_GetItem()

```c
OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_GetItem(OH_CryptoSm2CiphertextSpec *spec, CryptoSm2CiphertextSpec_item item, Crypto_DataBlob *out)
```

**Description**

Obtains a specified item in SM2 ciphertext specifications. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoSm2CiphertextSpec object. This API can only be called after OH_CryptoSm2CiphertextSpec_Create and before OH_CryptoSm2CiphertextSpec_Destroy. This API can be called 0 or more times while the object is valid. Different OH_CryptoSm2CiphertextSpec objects may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_GetItem(OH_CryptoSm2CiphertextSpec *spec, CryptoSm2CiphertextSpec_item item, Crypto_DataBlob *out)--><!--Device-OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_GetItem(OH_CryptoSm2CiphertextSpec *spec, CryptoSm2CiphertextSpec_item item, Crypto_DataBlob *out)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSm2CiphertextSpec](capi-cryptoasymcipherapi-oh-cryptosm2ciphertextspec.md) \*spec | [in] SM2 ciphertext specification. Cannot be NULL. |
| [CryptoSm2CiphertextSpec_item](capi-crypto-asym-cipher-h.md#cryptosm2ciphertextspec_item) item | [in] SM2 ciphertext specification item. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | [out] Pointer to the Crypto_DataBlob structure for storing the output data. Cannot be NULL. Initialize out to {0} before calling. Do not pre-allocate out->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if spec or out is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

### OH_CryptoSm2CiphertextSpec_SetItem()

```c
OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_SetItem(OH_CryptoSm2CiphertextSpec *spec, CryptoSm2CiphertextSpec_item item, Crypto_DataBlob *in)
```

**Description**

Sets a specified item in the SM2 ciphertext specifications. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoSm2CiphertextSpec object. This API can only be called after OH_CryptoSm2CiphertextSpec_Create and before OH_CryptoSm2CiphertextSpec_Destroy. This API can be called 0 or more times while the object is valid. Different OH_CryptoSm2CiphertextSpec objects may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_SetItem(OH_CryptoSm2CiphertextSpec *spec, CryptoSm2CiphertextSpec_item item, Crypto_DataBlob *in)--><!--Device-OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_SetItem(OH_CryptoSm2CiphertextSpec *spec, CryptoSm2CiphertextSpec_item item, Crypto_DataBlob *in)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSm2CiphertextSpec](capi-cryptoasymcipherapi-oh-cryptosm2ciphertextspec.md) \*spec | [in] SM2 ciphertext specification. Cannot be NULL. |
| [CryptoSm2CiphertextSpec_item](capi-crypto-asym-cipher-h.md#cryptosm2ciphertextspec_item) item | [in] SM2 ciphertext specification item. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*in | [in] Input data. Cannot be NULL. This API performs a deep copy of the input data. The caller can immediately release the input data after the API returns a result. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if spec or in is NULL, in->data is NULL, or in->len is 0.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation for deep copy fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

**Reference**:

[OH_CryptoSm2CiphertextSpec_Encode()](capi-crypto-asym-cipher-h.md#oh_cryptosm2ciphertextspec_encode)


### OH_CryptoSm2CiphertextSpec_Encode()

```c
OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_Encode(OH_CryptoSm2CiphertextSpec *spec, Crypto_DataBlob *out)
```

**Description**

Encodes the SM2 ciphertext specifications into DER-format ciphertext. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoSm2CiphertextSpec object. This API can only be called after OH_CryptoSm2CiphertextSpec_Create and before OH_CryptoSm2CiphertextSpec_Destroy. This API can be called 0 or more times while the object is valid. Different OH_CryptoSm2CiphertextSpec objects may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_Encode(OH_CryptoSm2CiphertextSpec *spec, Crypto_DataBlob *out)--><!--Device-OH_Crypto_ErrCode OH_CryptoSm2CiphertextSpec_Encode(OH_CryptoSm2CiphertextSpec *spec, Crypto_DataBlob *out)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSm2CiphertextSpec](capi-cryptoasymcipherapi-oh-cryptosm2ciphertextspec.md) \*spec | [in] SM2 ciphertext specification. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | [out] Pointer to the Crypto_DataBlob structure for storing the encoded data. Cannot be NULL. Initialize out to {0} before calling. Do not pre-allocate out->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if spec or out is NULL, or SM2 ciphertext fields (C1X, C1Y, C2, C3) have not been set, or C3 (hashData) length is not 32 bytes.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if encoding fails.</li> </ul> |

### OH_CryptoSm2CiphertextSpec_Destroy()

```c
void OH_CryptoSm2CiphertextSpec_Destroy(OH_CryptoSm2CiphertextSpec *spec)
```

**Description**

Destroys SM2 ciphertext specifications. This API is not concurrency-safe for the same object. Call this API to release the object when it is no longer needed. This API can be called only once. After this call, the object is destroyed and must not be used again.

<!--Device-void OH_CryptoSm2CiphertextSpec_Destroy(OH_CryptoSm2CiphertextSpec *spec)--><!--Device-void OH_CryptoSm2CiphertextSpec_Destroy(OH_CryptoSm2CiphertextSpec *spec)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSm2CiphertextSpec](capi-cryptoasymcipherapi-oh-cryptosm2ciphertextspec.md) \*spec | [in] SM2 ciphertext specification. |


