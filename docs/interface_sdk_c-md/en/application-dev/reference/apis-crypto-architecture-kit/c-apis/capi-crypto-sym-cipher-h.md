# crypto_sym_cipher.h

## Overview

Defines APIs for symmetric encryption and decryption.

**File to Include**: <CryptoArchitectureKit/crypto_sym_cipher.h>

**Library**: libohcrypto.so

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Related module**: [CryptoSymCipherApi](capi-crypto-architecture-kit-cryptosymcipherapi.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_CryptoSymCipher](capi-cryptosymcipherapi-oh-cryptosymcipher.md) | OH_CryptoSymCipher | Defines a symmetric cipher struct, indicating the symmetric cipher context. |
| [OH_CryptoSymCipherParams](capi-cryptosymcipherapi-oh-cryptosymcipherparams.md) | OH_CryptoSymCipherParams | Defines a symmetric cipher parameter struct, indicating the symmetric cipher parameters. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [CryptoSymCipher_ParamsType](#cryptosymcipher_paramstype) | CryptoSymCipher_ParamsType | Enumerates the types of cipher parameters. |

### Functions

| Name | Description |
| -- | -- |
| [OH_Crypto_ErrCode OH_CryptoSymCipherParams_Create(OH_CryptoSymCipherParams \*\*params)](#oh_cryptosymcipherparams_create) | Creates symmetric cipher parameters. |
| [OH_Crypto_ErrCode OH_CryptoSymCipherParams_SetParam(OH_CryptoSymCipherParams \*params, CryptoSymCipher_ParamsType paramsType, Crypto_DataBlob \*value)](#oh_cryptosymcipherparams_setparam) | Sets cipher parameters. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoSymCipherParams object. This API can only be called after OH_CryptoSymCipherParams_Create and before OH_CryptoSymCipherParams_Destroy. This API can be called 0 or more times while the params object is valid. Different OH_CryptoSymCipherParams objects may be used concurrently. |
| [void OH_CryptoSymCipherParams_Destroy(OH_CryptoSymCipherParams \*params)](#oh_cryptosymcipherparams_destroy) | Destroys cipher parameters. This API is not concurrency-safe for the same object. Call this API to release the object when it is no longer needed. This API can be called only once. After this call, the object is destroyed and must not be used again. |
| [OH_Crypto_ErrCode OH_CryptoSymCipher_Create(const char \*algoName, OH_CryptoSymCipher \*\*ctx)](#oh_cryptosymcipher_create) | Creates a symmetric key cipher context based on the given algorithm name. |
| [OH_Crypto_ErrCode OH_CryptoSymCipher_Init(OH_CryptoSymCipher \*ctx, Crypto_CipherMode mod, OH_CryptoSymKey \*key, OH_CryptoSymCipherParams \*params)](#oh_cryptosymcipher_init) | Initializes the encryption or decryption operation using the given cipher mode, key, and parameters. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSymCipher context. Call order: first call OH_CryptoSymCipher_Create to create a symmetric cipher context. Then perform the following sequence: call OH_CryptoSymCipher_Init to initialize the cipher operation (once), call OH_CryptoSymCipher_Update to update cipher data (0 or more times), and call OH_CryptoSymCipher_Final to finalize the cipher operation (once). This sequence can be repeated after OH_CryptoSymCipher_Final to start a new operation. Finally, call OH_CryptoSymCipher_Destroy to destroy the symmetric cipher context (once). Different OH_CryptoSymCipher contexts may be used concurrently, provided they do not share key or params objects. |
| [OH_Crypto_ErrCode OH_CryptoSymCipher_Update(OH_CryptoSymCipher \*ctx, Crypto_DataBlob \*in, Crypto_DataBlob \*out)](#oh_cryptosymcipher_update) | Updates the encryption or decryption data and outputs the encrypted or decrypted data. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSymCipher context. Call order: first call OH_CryptoSymCipher_Create to create a symmetric cipher context. Then perform the following sequence: call OH_CryptoSymCipher_Init to initialize the cipher operation (once), call OH_CryptoSymCipher_Update to update cipher data (0 or more times), and call OH_CryptoSymCipher_Final to finalize the cipher operation (once). This sequence can be repeated after OH_CryptoSymCipher_Final to start a new operation. Finally, call OH_CryptoSymCipher_Destroy to destroy the symmetric cipher context (once). Different OH_CryptoSymCipher contexts may be used concurrently, provided they do not share key or params objects. |
| [OH_Crypto_ErrCode OH_CryptoSymCipher_Final(OH_CryptoSymCipher \*ctx, Crypto_DataBlob \*in, Crypto_DataBlob \*out)](#oh_cryptosymcipher_final) | Finalizes the cipher operation and outputs the final result. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSymCipher context. Call order: first call OH_CryptoSymCipher_Create to create a symmetric cipher context. Then perform the following sequence: call OH_CryptoSymCipher_Init to initialize the cipher operation (once), call OH_CryptoSymCipher_Update to update cipher data (0 or more times), and call OH_CryptoSymCipher_Final to finalize the cipher operation (once). This sequence can be repeated after OH_CryptoSymCipher_Final to start a new operation. Finally, call OH_CryptoSymCipher_Destroy to destroy the symmetric cipher context (once). Different OH_CryptoSymCipher contexts may be used concurrently, provided they do not share key or params objects. |
| [const char \*OH_CryptoSymCipher_GetAlgoName(OH_CryptoSymCipher \*ctx)](#oh_cryptosymcipher_getalgoname) | Obtains the symmetric cipher algorithm name. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSymCipher context. This API can only be called after OH_CryptoSymCipher_Create and before OH_CryptoSymCipher_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoSymCipher contexts may be used concurrently. |
| [void OH_CryptoSymCipher_Destroy(OH_CryptoSymCipher \*ctx)](#oh_cryptosymcipher_destroy) | Destroys the symmetric cipher context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again. |

## Enum type description

### CryptoSymCipher_ParamsType

```c
enum CryptoSymCipher_ParamsType
```

**Description**

Enumerates the types of cipher parameters.

<!--Device-enum CryptoSymCipher_ParamsType--><!--Device-enum CryptoSymCipher_ParamsType-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

| Enum item | Description |
| -- | -- |
| CRYPTO_IV_DATABLOB = 100 | Initialization vector (IV) parameter.<br>**Since**: 12<br><!--Device-CRYPTO_IV_DATABLOB = 100--><!--Device-CRYPTO_IV_DATABLOB = 100-End--> |
| CRYPTO_AAD_DATABLOB = 101 | Additional authentication data (AAD) in AEAD mode, such as GCM and CCM.<br>**Since**: 12<br><!--Device-CRYPTO_AAD_DATABLOB = 101--><!--Device-CRYPTO_AAD_DATABLOB = 101-End--> |
| CRYPTO_TAG_DATABLOB = 102 | Authentication tag in AEAD mode, such as GCM and CCM, used for data integrity check.<br>**Since**: 12<br><!--Device-CRYPTO_TAG_DATABLOB = 102--><!--Device-CRYPTO_TAG_DATABLOB = 102-End--> |


## Function description

### OH_CryptoSymCipherParams_Create()

```c
OH_Crypto_ErrCode OH_CryptoSymCipherParams_Create(OH_CryptoSymCipherParams **params)
```

**Description**

Creates symmetric cipher parameters.

<!--Device-OH_Crypto_ErrCode OH_CryptoSymCipherParams_Create(OH_CryptoSymCipherParams **params)--><!--Device-OH_Crypto_ErrCode OH_CryptoSymCipherParams_Create(OH_CryptoSymCipherParams **params)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Resource release**: [OH_CryptoSymCipherParams_Destroy()](#oh_cryptosymcipherparams_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSymCipherParams](capi-cryptosymcipherapi-oh-cryptosymcipherparams.md) \*\*params | [out] Pointer to the cipher parameters pointer. params cannot be NULL, *params must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if params is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

**Reference**:

[OH_CryptoSymCipherParams_SetParam()](capi-crypto-sym-cipher-h.md#oh_cryptosymcipherparams_setparam)


### OH_CryptoSymCipherParams_SetParam()

```c
OH_Crypto_ErrCode OH_CryptoSymCipherParams_SetParam(OH_CryptoSymCipherParams *params, CryptoSymCipher_ParamsType paramsType, Crypto_DataBlob *value)
```

**Description**

Sets cipher parameters. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoSymCipherParams object. This API can only be called after OH_CryptoSymCipherParams_Create and before OH_CryptoSymCipherParams_Destroy. This API can be called 0 or more times while the params object is valid. Different OH_CryptoSymCipherParams objects may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoSymCipherParams_SetParam(OH_CryptoSymCipherParams *params, CryptoSymCipher_ParamsType paramsType, Crypto_DataBlob *value)--><!--Device-OH_Crypto_ErrCode OH_CryptoSymCipherParams_SetParam(OH_CryptoSymCipherParams *params, CryptoSymCipher_ParamsType paramsType, Crypto_DataBlob *value)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSymCipherParams](capi-cryptosymcipherapi-oh-cryptosymcipherparams.md) \*params | [in] Cipher parameters. Cannot be NULL. |
| [CryptoSymCipher_ParamsType](capi-crypto-sym-cipher-h.md#cryptosymcipher_paramstype) paramsType | [in] Cipher parameter type to set. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*value | [in] Parameter value. This API performs a shallow copy and does not copy the data in **value**. The caller must ensure that the memory to which **value** points remains valid until the [OH_CryptoSymCipher_Init()](capi-crypto-sym-cipher-h.md#oh_cryptosymcipher_init) call completes. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if params or value is NULL, or paramsType is unrecognized.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

### OH_CryptoSymCipherParams_Destroy()

```c
void OH_CryptoSymCipherParams_Destroy(OH_CryptoSymCipherParams *params)
```

**Description**

Destroys cipher parameters. This API is not concurrency-safe for the same object. Call this API to release the object when it is no longer needed. This API can be called only once. After this call, the object is destroyed and must not be used again.

<!--Device-void OH_CryptoSymCipherParams_Destroy(OH_CryptoSymCipherParams *params)--><!--Device-void OH_CryptoSymCipherParams_Destroy(OH_CryptoSymCipherParams *params)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSymCipherParams](capi-cryptosymcipherapi-oh-cryptosymcipherparams.md) \*params | [in] Cipher parameters. |

### OH_CryptoSymCipher_Create()

```c
OH_Crypto_ErrCode OH_CryptoSymCipher_Create(const char *algoName, OH_CryptoSymCipher **ctx)
```

**Description**

Creates a symmetric key cipher context based on the given algorithm name.

<!--Device-OH_Crypto_ErrCode OH_CryptoSymCipher_Create(const char *algoName, OH_CryptoSymCipher **ctx)--><!--Device-OH_Crypto_ErrCode OH_CryptoSymCipher_Create(const char *algoName, OH_CryptoSymCipher **ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Resource release**: [OH_CryptoSymCipher_Destroy()](#oh_cryptosymcipher_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*algoName | [in] Symmetric cipher algorithm name. Cannot be NULL. Format: "Algorithm\|Mode\|Padding", separated by "\|". Algorithms: AES128, AES192, AES256, AES128_WRAP, AES192_WRAP, AES256_WRAP, SM4_128, 3DES192, DES64, RC4, ChaCha20, RC2, Blowfish, CAST. Modes: ECB, CBC, CTR, OFB, CFB, CFB128, GCM, CCM, XTS. Poly1305 is not a standalone mode; it is only supported as "ChaCha20\|Poly1305". Padding: NoPadding, PKCS5, PKCS7. Supported combinations: - AES series since API version 12: AES128, AES192, AES256 algorithms, ECB, CBC, CTR, OFB, CFB, GCM, CCM modes, NoPadding or PKCS7. Examples: "AES128\|GCM", "AES256\|CBC\|PKCS7". - 3DES series since API version 12: 3DES192 algorithm, ECB, CBC, OFB, CFB modes, NoPadding, PKCS5, or PKCS7. Example: "3DES192\|CBC\|PKCS5". - SM4 series since API version 12: SM4_128 algorithm, ECB, CBC, CTR, OFB, CFB, CFB128, GCM modes, NoPadding or PKCS7. Examples: "SM4_128\|CBC\|PKCS7", "SM4_128\|GCM\|NoPadding". - DES series since API version 20: DES64 algorithm, ECB, CBC, OFB, CFB modes, NoPadding, PKCS5, or PKCS7. Example: "DES64\|CBC\|PKCS5". - AES WRAP algorithms since API version 22: AES128-WRAP, AES192-WRAP, AES256-WRAP. Examples: "AES128-WRAP", "AES192-WRAP", "AES256-WRAP". - ChaCha20 since API version 22: "ChaCha20", "ChaCha20\|Poly1305". Examples: "ChaCha20\|Poly1305", "ChaCha20". - AES XTS mode since API version 26.0.0: "AES128\|XTS", "AES256\|XTS". AES192 is not supported. - RC2 since API version 26.0.0: ECB, CBC, OFB, CFB modes, NoPadding, PKCS5, or PKCS7. Example: "RC2\|CBC\|PKCS5". - RC4 since API version 26.0.0: "RC4". Example: "RC4". - Blowfish since API version 26.0.0: ECB, CBC, OFB, CFB modes, NoPadding, PKCS5, or PKCS7. Example: "Blowfish\|CBC\|PKCS5". - CAST since API version 26.0.0: ECB, CBC, OFB, CFB modes, NoPadding, PKCS5, or PKCS7. Example: "CAST\|CBC\|PKCS5". Padding notes: - ECB and CBC modes require padding: when plaintext length is not a multiple of the algorithm block size, PKCS5 or PKCS7 must be used; with NoPadding, input length must be a multiple of the block size (16 bytes for AES/SM4, 8 bytes for DES/3DES/RC2/Blowfish/CAST). - CTR, OFB, CFB, CFB128, GCM, CCM modes convert block ciphers to stream mode and do not need padding. Any specified padding is treated as NoPadding. - XTS mode does not involve padding and does not require a padding field. Any specified padding is treated as NoPadding. - ChaCha20 is a stream cipher algorithm and does not require a padding field. Any specified padding is treated as NoPadding. |
| [OH_CryptoSymCipher](capi-cryptosymcipherapi-oh-cryptosymcipher.md) \*\*ctx | [out] Pointer to the symmetric cipher context pointer. ctx cannot be NULL, *ctx must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or algoName is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if the algorithm is not supported.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if parameters are invalid. (new in API version 20)</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

**Reference**:

[OH_CryptoSymCipher_Init()](capi-crypto-sym-cipher-h.md#oh_cryptosymcipher_init)


### OH_CryptoSymCipher_Init()

```c
OH_Crypto_ErrCode OH_CryptoSymCipher_Init(OH_CryptoSymCipher *ctx, Crypto_CipherMode mod, OH_CryptoSymKey *key, OH_CryptoSymCipherParams *params)
```

**Description**

Initializes the encryption or decryption operation using the given cipher mode, key, and parameters. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSymCipher context. Call order: first call OH_CryptoSymCipher_Create to create a symmetric cipher context. Then perform the following sequence: call OH_CryptoSymCipher_Init to initialize the cipher operation (once), call OH_CryptoSymCipher_Update to update cipher data (0 or more times), and call OH_CryptoSymCipher_Final to finalize the cipher operation (once). This sequence can be repeated after OH_CryptoSymCipher_Final to start a new operation. Finally, call OH_CryptoSymCipher_Destroy to destroy the symmetric cipher context (once). Different OH_CryptoSymCipher contexts may be used concurrently, provided they do not share key or params objects.

<!--Device-OH_Crypto_ErrCode OH_CryptoSymCipher_Init(OH_CryptoSymCipher *ctx, Crypto_CipherMode mod, OH_CryptoSymKey *key, OH_CryptoSymCipherParams *params)--><!--Device-OH_Crypto_ErrCode OH_CryptoSymCipher_Init(OH_CryptoSymCipher *ctx, Crypto_CipherMode mod, OH_CryptoSymKey *key, OH_CryptoSymCipherParams *params)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSymCipher](capi-cryptosymcipherapi-oh-cryptosymcipher.md) \*ctx | [in] Symmetric cipher context. Cannot be NULL. |
| [Crypto_CipherMode](capi-crypto-common-h.md#crypto_ciphermode) mod | [in] Cipher mode, encryption or decryption. |
| [OH_CryptoSymKey](capi-cryptosymkeyapi-oh-cryptosymkey.md) \*key | [in] Symmetric key. Cannot be NULL. |
| [OH_CryptoSymCipherParams](capi-cryptosymcipherapi-oh-cryptosymcipherparams.md) \*params | [in] Algorithm parameters, e.g. IV. may be NULL for AES WRAP algorithms (optional 8-byte IV); cannot be NULL for modes requiring an IV/nonce: CBC, CTR, OFB, CFB, CFB128, GCM, CCM, XTS, ChaCha20. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or key is NULL, or the IV is missing or has an invalid length for modes that require an IV.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if the operation is not supported.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if parameters are invalid. (new in API version 20)</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if cipher init fails. Possible causes: key length does not match the algorithm.</li> </ul> |

**Reference**:

[OH_CryptoSymCipher_Update()](capi-crypto-sym-cipher-h.md#oh_cryptosymcipher_update)
[OH_CryptoSymCipher_Final()](capi-crypto-sym-cipher-h.md#oh_cryptosymcipher_final)


### OH_CryptoSymCipher_Update()

```c
OH_Crypto_ErrCode OH_CryptoSymCipher_Update(OH_CryptoSymCipher *ctx, Crypto_DataBlob *in, Crypto_DataBlob *out)
```

**Description**

Updates the encryption or decryption data and outputs the encrypted or decrypted data. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSymCipher context. Call order: first call OH_CryptoSymCipher_Create to create a symmetric cipher context. Then perform the following sequence: call OH_CryptoSymCipher_Init to initialize the cipher operation (once), call OH_CryptoSymCipher_Update to update cipher data (0 or more times), and call OH_CryptoSymCipher_Final to finalize the cipher operation (once). This sequence can be repeated after OH_CryptoSymCipher_Final to start a new operation. Finally, call OH_CryptoSymCipher_Destroy to destroy the symmetric cipher context (once). Different OH_CryptoSymCipher contexts may be used concurrently, provided they do not share key or params objects.

<!--Device-OH_Crypto_ErrCode OH_CryptoSymCipher_Update(OH_CryptoSymCipher *ctx, Crypto_DataBlob *in, Crypto_DataBlob *out)--><!--Device-OH_Crypto_ErrCode OH_CryptoSymCipher_Update(OH_CryptoSymCipher *ctx, Crypto_DataBlob *in, Crypto_DataBlob *out)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSymCipher](capi-cryptosymcipherapi-oh-cryptosymcipher.md) \*ctx | [in] Symmetric cipher context. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*in | [in] Data to be encrypted or decrypted. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | [out] Pointer to the Crypto_DataBlob structure for storing the updated data. Cannot be NULL. Initialize out to {0} before calling. Do not pre-allocate out->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx, in, or out is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if parameters are invalid. (new in API version 20)</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if cipher update fails.</li> </ul> |

**Reference**:

[OH_CryptoSymCipher_Final()](capi-crypto-sym-cipher-h.md#oh_cryptosymcipher_final)


### OH_CryptoSymCipher_Final()

```c
OH_Crypto_ErrCode OH_CryptoSymCipher_Final(OH_CryptoSymCipher *ctx, Crypto_DataBlob *in, Crypto_DataBlob *out)
```

**Description**

Finalizes the cipher operation and outputs the final result. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSymCipher context. Call order: first call OH_CryptoSymCipher_Create to create a symmetric cipher context. Then perform the following sequence: call OH_CryptoSymCipher_Init to initialize the cipher operation (once), call OH_CryptoSymCipher_Update to update cipher data (0 or more times), and call OH_CryptoSymCipher_Final to finalize the cipher operation (once). This sequence can be repeated after OH_CryptoSymCipher_Final to start a new operation. Finally, call OH_CryptoSymCipher_Destroy to destroy the symmetric cipher context (once). Different OH_CryptoSymCipher contexts may be used concurrently, provided they do not share key or params objects.

<!--Device-OH_Crypto_ErrCode OH_CryptoSymCipher_Final(OH_CryptoSymCipher *ctx, Crypto_DataBlob *in, Crypto_DataBlob *out)--><!--Device-OH_Crypto_ErrCode OH_CryptoSymCipher_Final(OH_CryptoSymCipher *ctx, Crypto_DataBlob *in, Crypto_DataBlob *out)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSymCipher](capi-cryptosymcipherapi-oh-cryptosymcipher.md) \*ctx | [in] Symmetric cipher context. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*in | [in] Data to be encrypted or decrypted. Can be NULL if all data has been updated via [OH_CryptoSymCipher_Update()](capi-crypto-sym-cipher-h.md#oh_cryptosymcipher_update). |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | [out] Pointer to the Crypto_DataBlob structure for storing the final result. Cannot be NULL. Initialize out to {0} before calling. Do not pre-allocate out->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or out is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if parameters are invalid. (new in API version 20)</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if cipher final fails. Possible causes: incorrect IV or key during decryption; AEAD (GCM/CCM) authentication tag verification failure due to incorrect TAG, AAD, ciphertext, or key; block cipher (e.g. AES-CBC/ECB) decryption where ciphertext length is not a multiple of the block size; block cipher encryption with NoPadding where plaintext length is not a multiple of the block size.</li> </ul> |

### OH_CryptoSymCipher_GetAlgoName()

```c
const char *OH_CryptoSymCipher_GetAlgoName(OH_CryptoSymCipher *ctx)
```

**Description**

Obtains the symmetric cipher algorithm name. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSymCipher context. This API can only be called after OH_CryptoSymCipher_Create and before OH_CryptoSymCipher_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoSymCipher contexts may be used concurrently.

<!--Device-const char *OH_CryptoSymCipher_GetAlgoName(OH_CryptoSymCipher *ctx)--><!--Device-const char *OH_CryptoSymCipher_GetAlgoName(OH_CryptoSymCipher *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSymCipher](capi-cryptosymcipherapi-oh-cryptosymcipher.md) \*ctx | [in] Symmetric cipher context. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| const char \* | Returns the symmetric cipher algorithm name. No need to free by the caller. Invalid after the context is destroyed. |

### OH_CryptoSymCipher_Destroy()

```c
void OH_CryptoSymCipher_Destroy(OH_CryptoSymCipher *ctx)
```

**Description**

Destroys the symmetric cipher context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again.

<!--Device-void OH_CryptoSymCipher_Destroy(OH_CryptoSymCipher *ctx)--><!--Device-void OH_CryptoSymCipher_Destroy(OH_CryptoSymCipher *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSymCipher](capi-cryptosymcipherapi-oh-cryptosymcipher.md) \*ctx | [in] Symmetric cipher context. |


