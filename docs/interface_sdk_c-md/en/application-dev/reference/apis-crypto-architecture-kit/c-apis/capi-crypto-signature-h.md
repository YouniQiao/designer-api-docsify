# crypto_signature.h

## Overview

Defines APIs for signing and signature verification.

**File to Include**: <CryptoArchitectureKit/crypto_signature.h>

**Library**: libohcrypto.so

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Related module**: [CryptoSignatureApi](capi-crypto-architecture-kit-cryptosignatureapi.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_CryptoVerify](capi-cryptosignatureapi-oh-cryptoverify.md) | OH_CryptoVerify | Defines a struct for signature verification, which indicates the signature verification context. |
| [OH_CryptoSign](capi-cryptosignatureapi-oh-cryptosign.md) | OH_CryptoSign | Defines a struct for signing, which indicates the signing context. |
| [OH_CryptoEccSignatureSpec](capi-cryptosignatureapi-oh-cryptoeccsignaturespec.md) | OH_CryptoEccSignatureSpec | Defines a struct for ECC signing specifications. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [CryptoSignature_ParamType](#cryptosignature_paramtype) | CryptoSignature_ParamType | Enumerates the types of signing parameters. |

### Functions

| Name | Description |
| -- | -- |
| [OH_Crypto_ErrCode OH_CryptoVerify_Create(const char \*algoName, OH_CryptoVerify \*\*verify)](#oh_cryptoverify_create) | Creates a signature verification context based on the given algorithm name. |
| [OH_Crypto_ErrCode OH_CryptoVerify_Init(OH_CryptoVerify \*ctx, OH_CryptoPubKey \*pubKey)](#oh_cryptoverify_init) | Initializes the signature verification context using the given public key. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoVerify context. Call order for signature verification: first call OH_CryptoVerify_Create to create a verification context, then call OH_CryptoVerify_Init to initialize the verification context (once), then call OH_CryptoVerify_Update to append data to be verified (0 or more times), then call OH_CryptoVerify_Final to perform verification (once), and finally call OH_CryptoVerify_Destroy to destroy the verification context (once). Call order for signature recovery: first call OH_CryptoVerify_Create to create a verification context (algorithm name with the Recover suffix), then call OH_CryptoVerify_Init to initialize the verification context (once), then call OH_CryptoVerify_Recover to recover signature data (1 or more times), and finally call OH_CryptoVerify_Destroy to destroy the verification context (once). Call order for verify-only mode (algorithm name with the OnlyVerify suffix): first call OH_CryptoVerify_Create to create a verification context, then call OH_CryptoVerify_Init to initialize the verification context (once), then call OH_CryptoVerify_Final to perform verification (in cannot be NULL), and finally call OH_CryptoVerify_Destroy to destroy the verification context (once). Different OH_CryptoVerify contexts may be used concurrently, provided they do not share key objects. |
| [OH_Crypto_ErrCode OH_CryptoVerify_Update(OH_CryptoVerify \*ctx, Crypto_DataBlob \*in)](#oh_cryptoverify_update) | Updates the message data to be verified. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoVerify context. Call order: first call OH_CryptoVerify_Create to create a verification context, then call OH_CryptoVerify_Init to initialize the verification context (once), then call OH_CryptoVerify_Update to append data to be verified (0 or more times), then call OH_CryptoVerify_Final to perform verification (once), and finally call OH_CryptoVerify_Destroy to destroy the verification context (once). This API is not supported for a context created with the Recover or OnlyVerify algorithm suffix. Different OH_CryptoVerify contexts may be used concurrently, provided they do not share key objects. |
| [bool OH_CryptoVerify_Final(OH_CryptoVerify \*ctx, Crypto_DataBlob \*in, Crypto_DataBlob \*signData)](#oh_cryptoverify_final) | Verifies message data. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoVerify context. Call order: first call OH_CryptoVerify_Create to create a verification context, then call OH_CryptoVerify_Init to initialize the verification context (once), then call OH_CryptoVerify_Update to append data to be verified (0 or more times), then call OH_CryptoVerify_Final to perform verification (once), and finally call OH_CryptoVerify_Destroy to destroy the verification context (once). This API is not supported for a context created with a Recover algorithm name. For a context created with the OnlyVerify algorithm suffix, in cannot be NULL because OH_CryptoVerify_Update is not supported. Different OH_CryptoVerify contexts may be used concurrently, provided they do not share key objects. |
| [OH_Crypto_ErrCode OH_CryptoVerify_Recover(OH_CryptoVerify \*ctx, Crypto_DataBlob \*signData, Crypto_DataBlob \*rawSignData)](#oh_cryptoverify_recover) | Recovers the raw signature data. Only the RSA algorithm is supported. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoVerify context. Call order: first call OH_CryptoVerify_Create to create a verification context (algorithm name with the Recover suffix), then call OH_CryptoVerify_Init to initialize the verification context (once), then call OH_CryptoVerify_Recover to recover signature data (1 or more times), and finally call OH_CryptoVerify_Destroy to destroy the verification context (once). A Recover context does not support OH_CryptoVerify_Update or OH_CryptoVerify_Final; OH_CryptoVerify_Recover is not supported for a context created without the Recover suffix. Different OH_CryptoVerify contexts may be used concurrently, provided they do not share key objects. |
| [const char \*OH_CryptoVerify_GetAlgoName(OH_CryptoVerify \*ctx)](#oh_cryptoverify_getalgoname) | Obtains the name of the algorithm used for generating the signature verification context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoVerify context. This API can only be called after OH_CryptoVerify_Create and before OH_CryptoVerify_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoVerify contexts may be used concurrently. |
| [OH_Crypto_ErrCode OH_CryptoVerify_SetParam(OH_CryptoVerify \*ctx, CryptoSignature_ParamType type, Crypto_DataBlob \*value)](#oh_cryptoverify_setparam) | Sets parameters of a signature verification context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoVerify context. This API can only be called after OH_CryptoVerify_Create and before OH_CryptoVerify_Destroy. This API is optional and can be called 0 or more times before or after OH_CryptoVerify_Init. Different OH_CryptoVerify contexts may be used concurrently. |
| [OH_Crypto_ErrCode OH_CryptoVerify_GetParam(OH_CryptoVerify \*ctx, CryptoSignature_ParamType type, Crypto_DataBlob \*value)](#oh_cryptoverify_getparam) | Obtains parameters of a signature verification context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoVerify context. This API can only be called after OH_CryptoVerify_Create and before OH_CryptoVerify_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoVerify contexts may be used concurrently. |
| [void OH_CryptoVerify_Destroy(OH_CryptoVerify \*ctx)](#oh_cryptoverify_destroy) | Destroys the verification context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again. |
| [OH_Crypto_ErrCode OH_CryptoSign_Create(const char \*algoName, OH_CryptoSign \*\*sign)](#oh_cryptosign_create) | Creates a signing context based on the given algorithm name. |
| [OH_Crypto_ErrCode OH_CryptoSign_Init(OH_CryptoSign \*ctx, OH_CryptoPrivKey \*privKey)](#oh_cryptosign_init) | Initializes the signing context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSign context. Call order: first call OH_CryptoSign_Create to create a signing context, then call OH_CryptoSign_Init to initialize the signing context (once), then call OH_CryptoSign_Update to update data to be signed (0 or more times), then call OH_CryptoSign_Final to complete signing (once), and finally call OH_CryptoSign_Destroy to destroy the signing context (once). Call order for sign-only mode (algorithm name with the OnlySign suffix): first call OH_CryptoSign_Create to create a signing context, then call OH_CryptoSign_Init to initialize the signing context (once), then call OH_CryptoSign_Final to complete signing (in cannot be NULL), and finally call OH_CryptoSign_Destroy to destroy the signing context (once). Different OH_CryptoSign contexts may be used concurrently, provided they do not share key objects. |
| [OH_Crypto_ErrCode OH_CryptoSign_Update(OH_CryptoSign \*ctx, const Crypto_DataBlob \*in)](#oh_cryptosign_update) | Updates data to be signed. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSign context. Call order: first call OH_CryptoSign_Create to create a signing context, then call OH_CryptoSign_Init to initialize the signing context (once), then call OH_CryptoSign_Update to update data to be signed (0 or more times), then call OH_CryptoSign_Final to complete signing (once), and finally call OH_CryptoSign_Destroy to destroy the signing context (once). This API is not supported for a context created with the OnlySign algorithm suffix. Different OH_CryptoSign contexts may be used concurrently, provided they do not share key objects. |
| [OH_Crypto_ErrCode OH_CryptoSign_Final(OH_CryptoSign \*ctx, const Crypto_DataBlob \*in, Crypto_DataBlob \*out)](#oh_cryptosign_final) | Finalizes the signing operation. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSign context. Call order: first call OH_CryptoSign_Create to create a signing context, then call OH_CryptoSign_Init to initialize the signing context (once), then call OH_CryptoSign_Update to update data to be signed (0 or more times), then call OH_CryptoSign_Final to complete signing (once), and finally call OH_CryptoSign_Destroy to destroy the signing context (once). For a context created with the OnlySign algorithm suffix, in cannot be NULL because OH_CryptoSign_Update is not supported. Different OH_CryptoSign contexts may be used concurrently, provided they do not share key objects. |
| [const char \*OH_CryptoSign_GetAlgoName(OH_CryptoSign \*ctx)](#oh_cryptosign_getalgoname) | Obtains the name of the algorithm used for generating the signing context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSign context. This API can only be called after OH_CryptoSign_Create and before OH_CryptoSign_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoSign contexts may be used concurrently. |
| [OH_Crypto_ErrCode OH_CryptoSign_SetParam(OH_CryptoSign \*ctx, CryptoSignature_ParamType type, const Crypto_DataBlob \*value)](#oh_cryptosign_setparam) | Sets parameters of a signing context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSign context. This API can only be called after OH_CryptoSign_Create and before OH_CryptoSign_Destroy. This API is optional and can be called 0 or more times before or after OH_CryptoSign_Init. Different OH_CryptoSign contexts may be used concurrently. |
| [OH_Crypto_ErrCode OH_CryptoSign_GetParam(OH_CryptoSign \*ctx, CryptoSignature_ParamType type, Crypto_DataBlob \*value)](#oh_cryptosign_getparam) | Obtains parameters of a signing context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSign context. This API can only be called after OH_CryptoSign_Create and before OH_CryptoSign_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoSign contexts may be used concurrently. |
| [void OH_CryptoSign_Destroy(OH_CryptoSign \*ctx)](#oh_cryptosign_destroy) | Destroys the signing context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again. |
| [OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_Create(Crypto_DataBlob \*eccSignature, OH_CryptoEccSignatureSpec \*\*spec)](#oh_cryptoeccsignaturespec_create) | Creates ECC signing specifications. The specifications also support SM2 signing. |
| [OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_GetRAndS(OH_CryptoEccSignatureSpec \*spec, Crypto_DataBlob \*r, Crypto_DataBlob \*s)](#oh_cryptoeccsignaturespec_getrands) | Obtains the **r** and **s** values in ECC signing specifications. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoEccSignatureSpec object. This API can only be called after OH_CryptoEccSignatureSpec_Create and before OH_CryptoEccSignatureSpec_Destroy. This API can be called 0 or more times while the object is valid. Different OH_CryptoEccSignatureSpec objects may be used concurrently. |
| [OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_SetRAndS(OH_CryptoEccSignatureSpec \*spec, Crypto_DataBlob \*r, Crypto_DataBlob \*s)](#oh_cryptoeccsignaturespec_setrands) | Sets the **r** and **s** values in ECC signing specifications. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoEccSignatureSpec object. This API can only be called after OH_CryptoEccSignatureSpec_Create and before OH_CryptoEccSignatureSpec_Destroy. This API can be called only once during the object's validity period, and it is recommended to call it on an empty specification created by OH_CryptoEccSignatureSpec_Create with a NULL input. Different OH_CryptoEccSignatureSpec objects may be used concurrently. |
| [OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_Encode(OH_CryptoEccSignatureSpec \*spec, Crypto_DataBlob \*out)](#oh_cryptoeccsignaturespec_encode) | Encodes ECC signing specifications into signing data in DER format. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoEccSignatureSpec object. This API can only be called after OH_CryptoEccSignatureSpec_Create and before OH_CryptoEccSignatureSpec_Destroy. This API can be called 0 or more times while the object is valid. Different OH_CryptoEccSignatureSpec objects may be used concurrently. |
| [void OH_CryptoEccSignatureSpec_Destroy(OH_CryptoEccSignatureSpec \*spec)](#oh_cryptoeccsignaturespec_destroy) | Destroys ECC signing specifications. This API is not concurrency-safe for the same object. Call this API to release the object when it is no longer needed. This API can be called only once. After this call, the object is destroyed and must not be used again. |

## Enum type description

### CryptoSignature_ParamType

```c
enum CryptoSignature_ParamType
```

**Description**

Enumerates the types of signing parameters.

<!--Device-enum CryptoSignature_ParamType--><!--Device-enum CryptoSignature_ParamType-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

| Enum item | Description |
| -- | -- |
| CRYPTO_PSS_MD_NAME_STR = 100 | Name of the algorithm used by the message digest function.<br>**Since**: 12<br><!--Device-CRYPTO_PSS_MD_NAME_STR = 100--><!--Device-CRYPTO_PSS_MD_NAME_STR = 100-End--> |
| CRYPTO_PSS_MGF_NAME_STR = 101 | Algorithm name of the mask generation function.<br>**Since**: 12<br><!--Device-CRYPTO_PSS_MGF_NAME_STR = 101--><!--Device-CRYPTO_PSS_MGF_NAME_STR = 101-End--> |
| CRYPTO_PSS_MGF1_NAME_STR = 102 | Message digest parameter of the MGF1 mask generation function.<br>**Since**: 12<br><!--Device-CRYPTO_PSS_MGF1_NAME_STR = 102--><!--Device-CRYPTO_PSS_MGF1_NAME_STR = 102-End--> |
| CRYPTO_PSS_SALT_LEN_INT = 103 | Salt length, in bytes.<br>**Since**: 12<br><!--Device-CRYPTO_PSS_SALT_LEN_INT = 103--><!--Device-CRYPTO_PSS_SALT_LEN_INT = 103-End--> |
| CRYPTO_PSS_TRAILER_FIELD_INT = 104 | Value of the trailer field.<br>**Since**: 12<br><!--Device-CRYPTO_PSS_TRAILER_FIELD_INT = 104--><!--Device-CRYPTO_PSS_TRAILER_FIELD_INT = 104-End--> |
| CRYPTO_SM2_USER_ID_DATABLOB = 105 | User ID of the SM2 algorithm.<br>**Since**: 12<br><!--Device-CRYPTO_SM2_USER_ID_DATABLOB = 105--><!--Device-CRYPTO_SM2_USER_ID_DATABLOB = 105-End--> |


## Function description

### OH_CryptoVerify_Create()

```c
OH_Crypto_ErrCode OH_CryptoVerify_Create(const char *algoName, OH_CryptoVerify **verify)
```

**Description**

Creates a signature verification context based on the given algorithm name.

<!--Device-OH_Crypto_ErrCode OH_CryptoVerify_Create(const char *algoName, OH_CryptoVerify **verify)--><!--Device-OH_Crypto_ErrCode OH_CryptoVerify_Create(const char *algoName, OH_CryptoVerify **verify)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Resource release**: [OH_CryptoVerify_Destroy()](#oh_cryptoverify_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*algoName | [in] Verification algorithm name. Cannot be NULL. Values: - RSA PKCS1 mode: Format "RSA\|PKCS1\|Digest", e.g. "RSA\|PKCS1\|SHA256", "RSA\|PKCS1\|SHA512". Digest supports "MD5", "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". - RSA PSS mode: Format "RSA\|PSS\|Digest\|MGF1Digest", e.g. "RSA\|PSS\|SHA256\|MGF1_SHA256". Digest supports "MD5", "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". MGF1 digest supports "MGF1_MD5", "MGF1_SHA1", "MGF1_SHA224", "MGF1_SHA256", "MGF1_SHA384", "MGF1_SHA512". - RSA verify recovery: Format "RSA\|PKCS1\|Digest\|Recover", e.g. "RSA\|PKCS1\|SHA256\|Recover", "RSA\|PKCS1\|SHA512\|Recover". Digest supports "NoHash", "MD5", "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". - RSA verify only: Format "RSA\|PKCS1\|Digest\|OnlyVerify", e.g. "RSA\|PKCS1\|SHA256\|OnlyVerify". Digest supports "NoHash", "MD5", "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". (new in API version 26.0.0) - RSA PSS verify only: Format "RSA\|PSS\|Digest\|MGF1Digest\|OnlyVerify", e.g. "RSA\|PSS\|SHA256\|MGF1_SHA256\|OnlyVerify". Digest supports "MD5", "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". MGF1 digest supports "MGF1_MD5", "MGF1_SHA1", "MGF1_SHA224", "MGF1_SHA256", "MGF1_SHA384", "MGF1_SHA512". (new in API version 26.0.0) - ECDSA algorithm: Format "ECC\|Digest", e.g. "ECC\|SHA256", "ECC\|SHA384". Digest supports "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". - ECDSA verify only: Format "ECC\|Digest\|OnlyVerify", e.g. "ECC\|SHA256\|OnlyVerify". Digest supports "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". (new in API version 26.0.0) - DSA algorithm: Format "DSA\|Digest", e.g. "DSA\|SHA256", "DSA\|SHA384". Digest supports "NoHash", "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". - SM2 algorithm: "SM2\|SM3". - Ed25519 algorithm: "Ed25519". |
| [OH_CryptoVerify](capi-cryptosignatureapi-oh-cryptoverify.md) \*\*verify | [out] Pointer to the verification context pointer. verify cannot be NULL, *verify must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if verify or algoName is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if the algorithm is not supported.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

**Reference**:

[OH_CryptoVerify_Init()](capi-crypto-signature-h.md#oh_cryptoverify_init)


### OH_CryptoVerify_Init()

```c
OH_Crypto_ErrCode OH_CryptoVerify_Init(OH_CryptoVerify *ctx, OH_CryptoPubKey *pubKey)
```

**Description**

Initializes the signature verification context using the given public key. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoVerify context. Call order for signature verification: first call OH_CryptoVerify_Create to create a verification context, then call OH_CryptoVerify_Init to initialize the verification context (once), then call OH_CryptoVerify_Update to append data to be verified (0 or more times), then call OH_CryptoVerify_Final to perform verification (once), and finally call OH_CryptoVerify_Destroy to destroy the verification context (once). Call order for signature recovery: first call OH_CryptoVerify_Create to create a verification context (algorithm name with the Recover suffix), then call OH_CryptoVerify_Init to initialize the verification context (once), then call OH_CryptoVerify_Recover to recover signature data (1 or more times), and finally call OH_CryptoVerify_Destroy to destroy the verification context (once). Call order for verify-only mode (algorithm name with the OnlyVerify suffix): first call OH_CryptoVerify_Create to create a verification context, then call OH_CryptoVerify_Init to initialize the verification context (once), then call OH_CryptoVerify_Final to perform verification (in cannot be NULL), and finally call OH_CryptoVerify_Destroy to destroy the verification context (once). Different OH_CryptoVerify contexts may be used concurrently, provided they do not share key objects.

<!--Device-OH_Crypto_ErrCode OH_CryptoVerify_Init(OH_CryptoVerify *ctx, OH_CryptoPubKey *pubKey)--><!--Device-OH_Crypto_ErrCode OH_CryptoVerify_Init(OH_CryptoVerify *ctx, OH_CryptoPubKey *pubKey)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoVerify](capi-cryptosignatureapi-oh-cryptoverify.md) \*ctx | [in] Verification context. Cannot be NULL. |
| [OH_CryptoPubKey](capi-cryptoasymkeyapi-oh-cryptopubkey.md) \*pubKey | [in] Public key. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or pubKey is NULL, or the key type does not match the signature algorithm.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if verify init fails.</li> </ul> |

**Reference**:

[OH_CryptoVerify_Update()](capi-crypto-signature-h.md#oh_cryptoverify_update)
[OH_CryptoVerify_Final()](capi-crypto-signature-h.md#oh_cryptoverify_final)
[OH_CryptoVerify_Recover()](capi-crypto-signature-h.md#oh_cryptoverify_recover)


### OH_CryptoVerify_Update()

```c
OH_Crypto_ErrCode OH_CryptoVerify_Update(OH_CryptoVerify *ctx, Crypto_DataBlob *in)
```

**Description**

Updates the message data to be verified. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoVerify context. Call order: first call OH_CryptoVerify_Create to create a verification context, then call OH_CryptoVerify_Init to initialize the verification context (once), then call OH_CryptoVerify_Update to append data to be verified (0 or more times), then call OH_CryptoVerify_Final to perform verification (once), and finally call OH_CryptoVerify_Destroy to destroy the verification context (once). This API is not supported for a context created with the Recover or OnlyVerify algorithm suffix. Different OH_CryptoVerify contexts may be used concurrently, provided they do not share key objects.

<!--Device-OH_Crypto_ErrCode OH_CryptoVerify_Update(OH_CryptoVerify *ctx, Crypto_DataBlob *in)--><!--Device-OH_Crypto_ErrCode OH_CryptoVerify_Update(OH_CryptoVerify *ctx, Crypto_DataBlob *in)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoVerify](capi-cryptosignatureapi-oh-cryptoverify.md) \*ctx | [in] Verification context. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*in | [in] Data to be verified. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or in is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_INVALID_CALL](capi-crypto-common-h.md#oh_crypto_errcode) if the function call is invalid. (new in API version 26.0.0)</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if verify update fails.</li> </ul> |

**Reference**:

[OH_CryptoVerify_Final()](capi-crypto-signature-h.md#oh_cryptoverify_final)


### OH_CryptoVerify_Final()

```c
bool OH_CryptoVerify_Final(OH_CryptoVerify *ctx, Crypto_DataBlob *in, Crypto_DataBlob *signData)
```

**Description**

Verifies message data. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoVerify context. Call order: first call OH_CryptoVerify_Create to create a verification context, then call OH_CryptoVerify_Init to initialize the verification context (once), then call OH_CryptoVerify_Update to append data to be verified (0 or more times), then call OH_CryptoVerify_Final to perform verification (once), and finally call OH_CryptoVerify_Destroy to destroy the verification context (once). This API is not supported for a context created with a Recover algorithm name. For a context created with the OnlyVerify algorithm suffix, in cannot be NULL because OH_CryptoVerify_Update is not supported. Different OH_CryptoVerify contexts may be used concurrently, provided they do not share key objects.

<!--Device-bool OH_CryptoVerify_Final(OH_CryptoVerify *ctx, Crypto_DataBlob *in, Crypto_DataBlob *signData)--><!--Device-bool OH_CryptoVerify_Final(OH_CryptoVerify *ctx, Crypto_DataBlob *in, Crypto_DataBlob *signData)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoVerify](capi-cryptosignatureapi-oh-cryptoverify.md) \*ctx | [in] Verification context. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*in | [in] Data to be verified. Can be NULL if all data has been updated via [OH_CryptoVerify_Update()](capi-crypto-signature-h.md#oh_cryptoverify_update). |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*signData | [in] Signature data. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Returns the boolean verification result. Returns true if verification succeeds, false if verification fails. Possible causes: incorrect public key, corrupted signature data, mismatched hash algorithm, mismatched padding mode, or the data does not match the original signed data. |

### OH_CryptoVerify_Recover()

```c
OH_Crypto_ErrCode OH_CryptoVerify_Recover(OH_CryptoVerify *ctx, Crypto_DataBlob *signData, Crypto_DataBlob *rawSignData)
```

**Description**

Recovers the raw signature data. Only the RSA algorithm is supported. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoVerify context. Call order: first call OH_CryptoVerify_Create to create a verification context (algorithm name with the Recover suffix), then call OH_CryptoVerify_Init to initialize the verification context (once), then call OH_CryptoVerify_Recover to recover signature data (1 or more times), and finally call OH_CryptoVerify_Destroy to destroy the verification context (once). A Recover context does not support OH_CryptoVerify_Update or OH_CryptoVerify_Final; OH_CryptoVerify_Recover is not supported for a context created without the Recover suffix. Different OH_CryptoVerify contexts may be used concurrently, provided they do not share key objects.

<!--Device-OH_Crypto_ErrCode OH_CryptoVerify_Recover(OH_CryptoVerify *ctx, Crypto_DataBlob *signData, Crypto_DataBlob *rawSignData)--><!--Device-OH_Crypto_ErrCode OH_CryptoVerify_Recover(OH_CryptoVerify *ctx, Crypto_DataBlob *signData, Crypto_DataBlob *rawSignData)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoVerify](capi-cryptosignatureapi-oh-cryptoverify.md) \*ctx | [in] Verification context. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*signData | [in] Signature data. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*rawSignData | [out] Pointer to the Crypto_DataBlob structure for storing the raw signature data. Cannot be NULL. Initialize rawSignData to {0} before calling. Do not pre-allocate rawSignData->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx, signData, or rawSignData is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_INVALID_CALL](capi-crypto-common-h.md#oh_crypto_errcode) if the function call is invalid. (new in API version 26.0.0)</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if recover fails. Possible causes: signature data length does not match the RSA key modulus size.</li> </ul> |

### OH_CryptoVerify_GetAlgoName()

```c
const char *OH_CryptoVerify_GetAlgoName(OH_CryptoVerify *ctx)
```

**Description**

Obtains the name of the algorithm used for generating the signature verification context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoVerify context. This API can only be called after OH_CryptoVerify_Create and before OH_CryptoVerify_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoVerify contexts may be used concurrently.

<!--Device-const char *OH_CryptoVerify_GetAlgoName(OH_CryptoVerify *ctx)--><!--Device-const char *OH_CryptoVerify_GetAlgoName(OH_CryptoVerify *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoVerify](capi-cryptosignatureapi-oh-cryptoverify.md) \*ctx | [in] Verification context. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| const char \* | Returns the verification algorithm name. No need to free by the caller. Invalid after the context is destroyed. |

### OH_CryptoVerify_SetParam()

```c
OH_Crypto_ErrCode OH_CryptoVerify_SetParam(OH_CryptoVerify *ctx, CryptoSignature_ParamType type, Crypto_DataBlob *value)
```

**Description**

Sets parameters of a signature verification context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoVerify context. This API can only be called after OH_CryptoVerify_Create and before OH_CryptoVerify_Destroy. This API is optional and can be called 0 or more times before or after OH_CryptoVerify_Init. Different OH_CryptoVerify contexts may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoVerify_SetParam(OH_CryptoVerify *ctx, CryptoSignature_ParamType type, Crypto_DataBlob *value)--><!--Device-OH_Crypto_ErrCode OH_CryptoVerify_SetParam(OH_CryptoVerify *ctx, CryptoSignature_ParamType type, Crypto_DataBlob *value)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoVerify](capi-cryptosignatureapi-oh-cryptoverify.md) \*ctx | [in] Verification context. Cannot be NULL. |
| [CryptoSignature_ParamType](capi-crypto-signature-h.md#cryptosignature_paramtype) type | [in] Signature parameter type. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*value | [in] Input data. This function performs a deep copy of the data in value. The caller can release value immediately after the function returns. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or value is NULL, value->data is NULL, value->len does not match the expected size for the type, or type is not a valid CryptoSignature_ParamType.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if setting parameter fails.</li> </ul> |

### OH_CryptoVerify_GetParam()

```c
OH_Crypto_ErrCode OH_CryptoVerify_GetParam(OH_CryptoVerify *ctx, CryptoSignature_ParamType type, Crypto_DataBlob *value)
```

**Description**

Obtains parameters of a signature verification context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoVerify context. This API can only be called after OH_CryptoVerify_Create and before OH_CryptoVerify_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoVerify contexts may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoVerify_GetParam(OH_CryptoVerify *ctx, CryptoSignature_ParamType type, Crypto_DataBlob *value)--><!--Device-OH_Crypto_ErrCode OH_CryptoVerify_GetParam(OH_CryptoVerify *ctx, CryptoSignature_ParamType type, Crypto_DataBlob *value)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoVerify](capi-cryptosignatureapi-oh-cryptoverify.md) \*ctx | [in] Verification context. Cannot be NULL. |
| [CryptoSignature_ParamType](capi-crypto-signature-h.md#cryptosignature_paramtype) type | [in] Signature parameter type. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*value | [out] Pointer to the Crypto_DataBlob structure for storing the output data. Cannot be NULL. Initialize value to {0} before calling. Do not pre-allocate value->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_INVALID_PARAMS](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or value is NULL, or type is not a valid CryptoSignature_ParamType.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation for the output fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if getting parameter fails.</li> </ul> |

### OH_CryptoVerify_Destroy()

```c
void OH_CryptoVerify_Destroy(OH_CryptoVerify *ctx)
```

**Description**

Destroys the verification context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again.

<!--Device-void OH_CryptoVerify_Destroy(OH_CryptoVerify *ctx)--><!--Device-void OH_CryptoVerify_Destroy(OH_CryptoVerify *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoVerify](capi-cryptosignatureapi-oh-cryptoverify.md) \*ctx | [in] Verification context. |

### OH_CryptoSign_Create()

```c
OH_Crypto_ErrCode OH_CryptoSign_Create(const char *algoName, OH_CryptoSign **sign)
```

**Description**

Creates a signing context based on the given algorithm name.

<!--Device-OH_Crypto_ErrCode OH_CryptoSign_Create(const char *algoName, OH_CryptoSign **sign)--><!--Device-OH_Crypto_ErrCode OH_CryptoSign_Create(const char *algoName, OH_CryptoSign **sign)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_CryptoSign_Destroy()](#oh_cryptosign_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*algoName | [in] Signing algorithm name. Cannot be NULL. Values: - RSA PKCS1 mode: Format "RSA\|PKCS1\|Digest", e.g. "RSA\|PKCS1\|SHA256", "RSA\|PKCS1\|SHA512". Digest supports "MD5", "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". - RSA PSS mode: Format "RSA\|PSS\|Digest\|MGF1Digest", e.g. "RSA\|PSS\|SHA256\|MGF1_SHA256". Digest supports "MD5", "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". MGF1 digest supports "MGF1_MD5", "MGF1_SHA1", "MGF1_SHA224", "MGF1_SHA256", "MGF1_SHA384", "MGF1_SHA512". - RSA sign only: Format "RSA\|PKCS1\|Digest\|OnlySign", e.g. "RSA\|PKCS1\|SHA256\|OnlySign", "RSA\|PKCS1\|SHA512\|OnlySign". Digest supports "NoHash", "MD5", "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". - RSA PSS sign only: Format "RSA\|PSS\|Digest\|MGF1Digest\|OnlySign", e.g. "RSA\|PSS\|SHA256\|MGF1_SHA256\|OnlySign". Digest supports "MD5", "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". MGF1 digest supports "MGF1_MD5", "MGF1_SHA1", "MGF1_SHA224", "MGF1_SHA256", "MGF1_SHA384", "MGF1_SHA512". (new in API version 26.0.0) - ECDSA algorithm: Format "ECC\|Digest", e.g. "ECC\|SHA256", "ECC\|SHA384". Digest supports "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". - ECDSA sign only: Format "ECC\|Digest\|OnlySign", e.g. "ECC\|SHA256\|OnlySign". Digest supports "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". (new in API version 26.0.0) - DSA algorithm: Format "DSA\|Digest", e.g. "DSA\|SHA256", "DSA\|SHA384". Digest supports "NoHash", "SHA1", "SHA224", "SHA256", "SHA384", "SHA512". - SM2 algorithm: "SM2\|SM3". - Ed25519 algorithm: "Ed25519". |
| [OH_CryptoSign](capi-cryptosignatureapi-oh-cryptosign.md) \*\*sign | [out] Pointer to the signing context pointer. sign cannot be NULL, *sign must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if sign or algoName is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if the algorithm is not supported.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

**Reference**:

[OH_CryptoSign_Init()](capi-crypto-signature-h.md#oh_cryptosign_init)


### OH_CryptoSign_Init()

```c
OH_Crypto_ErrCode OH_CryptoSign_Init(OH_CryptoSign *ctx, OH_CryptoPrivKey *privKey)
```

**Description**

Initializes the signing context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSign context. Call order: first call OH_CryptoSign_Create to create a signing context, then call OH_CryptoSign_Init to initialize the signing context (once), then call OH_CryptoSign_Update to update data to be signed (0 or more times), then call OH_CryptoSign_Final to complete signing (once), and finally call OH_CryptoSign_Destroy to destroy the signing context (once). Call order for sign-only mode (algorithm name with the OnlySign suffix): first call OH_CryptoSign_Create to create a signing context, then call OH_CryptoSign_Init to initialize the signing context (once), then call OH_CryptoSign_Final to complete signing (in cannot be NULL), and finally call OH_CryptoSign_Destroy to destroy the signing context (once). Different OH_CryptoSign contexts may be used concurrently, provided they do not share key objects.

<!--Device-OH_Crypto_ErrCode OH_CryptoSign_Init(OH_CryptoSign *ctx, OH_CryptoPrivKey *privKey)--><!--Device-OH_Crypto_ErrCode OH_CryptoSign_Init(OH_CryptoSign *ctx, OH_CryptoPrivKey *privKey)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSign](capi-cryptosignatureapi-oh-cryptosign.md) \*ctx | [in] Signing context. Cannot be NULL. |
| [OH_CryptoPrivKey](capi-cryptoasymkeyapi-oh-cryptoprivkey.md) \*privKey | [in] Private key. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or privKey is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if sign init fails.</li> </ul> |

**Reference**:

[OH_CryptoSign_Update()](capi-crypto-signature-h.md#oh_cryptosign_update)
[OH_CryptoSign_Final()](capi-crypto-signature-h.md#oh_cryptosign_final)


### OH_CryptoSign_Update()

```c
OH_Crypto_ErrCode OH_CryptoSign_Update(OH_CryptoSign *ctx, const Crypto_DataBlob *in)
```

**Description**

Updates data to be signed. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSign context. Call order: first call OH_CryptoSign_Create to create a signing context, then call OH_CryptoSign_Init to initialize the signing context (once), then call OH_CryptoSign_Update to update data to be signed (0 or more times), then call OH_CryptoSign_Final to complete signing (once), and finally call OH_CryptoSign_Destroy to destroy the signing context (once). This API is not supported for a context created with the OnlySign algorithm suffix. Different OH_CryptoSign contexts may be used concurrently, provided they do not share key objects.

<!--Device-OH_Crypto_ErrCode OH_CryptoSign_Update(OH_CryptoSign *ctx, const Crypto_DataBlob *in)--><!--Device-OH_Crypto_ErrCode OH_CryptoSign_Update(OH_CryptoSign *ctx, const Crypto_DataBlob *in)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSign](capi-cryptosignatureapi-oh-cryptosign.md) \*ctx | [in] Signing context. Cannot be NULL. |
| [const Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*in | [in] Data to be signed. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or in is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_INVALID_CALL](capi-crypto-common-h.md#oh_crypto_errcode) if the function call is invalid. (new in API version 26.0.0)</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if sign update fails.</li> </ul> |

**Reference**:

[OH_CryptoSign_Final()](capi-crypto-signature-h.md#oh_cryptosign_final)


### OH_CryptoSign_Final()

```c
OH_Crypto_ErrCode OH_CryptoSign_Final(OH_CryptoSign *ctx, const Crypto_DataBlob *in, Crypto_DataBlob *out)
```

**Description**

Finalizes the signing operation. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSign context. Call order: first call OH_CryptoSign_Create to create a signing context, then call OH_CryptoSign_Init to initialize the signing context (once), then call OH_CryptoSign_Update to update data to be signed (0 or more times), then call OH_CryptoSign_Final to complete signing (once), and finally call OH_CryptoSign_Destroy to destroy the signing context (once). For a context created with the OnlySign algorithm suffix, in cannot be NULL because OH_CryptoSign_Update is not supported. Different OH_CryptoSign contexts may be used concurrently, provided they do not share key objects.

<!--Device-OH_Crypto_ErrCode OH_CryptoSign_Final(OH_CryptoSign *ctx, const Crypto_DataBlob *in, Crypto_DataBlob *out)--><!--Device-OH_Crypto_ErrCode OH_CryptoSign_Final(OH_CryptoSign *ctx, const Crypto_DataBlob *in, Crypto_DataBlob *out)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSign](capi-cryptosignatureapi-oh-cryptosign.md) \*ctx | [in] Signing context. Cannot be NULL. |
| [const Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*in | [in] Data to be signed. Can be NULL if all data has been updated via [OH_CryptoSign_Update()](capi-crypto-signature-h.md#oh_cryptosign_update). |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | [out] Pointer to the Crypto_DataBlob structure for storing the signature result. Cannot be NULL. Initialize out to {0} before calling. Do not pre-allocate out->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or out is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if signing fails.</li> </ul> |

### OH_CryptoSign_GetAlgoName()

```c
const char *OH_CryptoSign_GetAlgoName(OH_CryptoSign *ctx)
```

**Description**

Obtains the name of the algorithm used for generating the signing context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSign context. This API can only be called after OH_CryptoSign_Create and before OH_CryptoSign_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoSign contexts may be used concurrently.

<!--Device-const char *OH_CryptoSign_GetAlgoName(OH_CryptoSign *ctx)--><!--Device-const char *OH_CryptoSign_GetAlgoName(OH_CryptoSign *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSign](capi-cryptosignatureapi-oh-cryptosign.md) \*ctx | [in] Signing context. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| const char \* | Returns the signing algorithm name. No need to free by the caller. Invalid after the context is destroyed. |

### OH_CryptoSign_SetParam()

```c
OH_Crypto_ErrCode OH_CryptoSign_SetParam(OH_CryptoSign *ctx, CryptoSignature_ParamType type, const Crypto_DataBlob *value)
```

**Description**

Sets parameters of a signing context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSign context. This API can only be called after OH_CryptoSign_Create and before OH_CryptoSign_Destroy. This API is optional and can be called 0 or more times before or after OH_CryptoSign_Init. Different OH_CryptoSign contexts may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoSign_SetParam(OH_CryptoSign *ctx, CryptoSignature_ParamType type, const Crypto_DataBlob *value)--><!--Device-OH_Crypto_ErrCode OH_CryptoSign_SetParam(OH_CryptoSign *ctx, CryptoSignature_ParamType type, const Crypto_DataBlob *value)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSign](capi-cryptosignatureapi-oh-cryptosign.md) \*ctx | [in] Signing context. Cannot be NULL. |
| [CryptoSignature_ParamType](capi-crypto-signature-h.md#cryptosignature_paramtype) type | [in] Signing parameter type. |
| [const Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*value | [in] Input data. This function performs a deep copy of the data in value. The caller can release value immediately after the function returns. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or value is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

### OH_CryptoSign_GetParam()

```c
OH_Crypto_ErrCode OH_CryptoSign_GetParam(OH_CryptoSign *ctx, CryptoSignature_ParamType type, Crypto_DataBlob *value)
```

**Description**

Obtains parameters of a signing context. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoSign context. This API can only be called after OH_CryptoSign_Create and before OH_CryptoSign_Destroy. This API can be called 0 or more times while the context is valid. Different OH_CryptoSign contexts may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoSign_GetParam(OH_CryptoSign *ctx, CryptoSignature_ParamType type, Crypto_DataBlob *value)--><!--Device-OH_Crypto_ErrCode OH_CryptoSign_GetParam(OH_CryptoSign *ctx, CryptoSignature_ParamType type, Crypto_DataBlob *value)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSign](capi-cryptosignatureapi-oh-cryptosign.md) \*ctx | [in] Signing context. Cannot be NULL. |
| [CryptoSignature_ParamType](capi-crypto-signature-h.md#cryptosignature_paramtype) type | [in] Signing parameter type. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*value | [out] Pointer to the Crypto_DataBlob structure for storing the output data. Cannot be NULL. Initialize value to {0} before calling. Do not pre-allocate value->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx or value is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

### OH_CryptoSign_Destroy()

```c
void OH_CryptoSign_Destroy(OH_CryptoSign *ctx)
```

**Description**

Destroys the signing context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again.

<!--Device-void OH_CryptoSign_Destroy(OH_CryptoSign *ctx)--><!--Device-void OH_CryptoSign_Destroy(OH_CryptoSign *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoSign](capi-cryptosignatureapi-oh-cryptosign.md) \*ctx | [in] Signing context. |

### OH_CryptoEccSignatureSpec_Create()

```c
OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_Create(Crypto_DataBlob *eccSignature, OH_CryptoEccSignatureSpec **spec)
```

**Description**

Creates ECC signing specifications. The specifications also support SM2 signing.

<!--Device-OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_Create(Crypto_DataBlob *eccSignature, OH_CryptoEccSignatureSpec **spec)--><!--Device-OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_Create(Crypto_DataBlob *eccSignature, OH_CryptoEccSignatureSpec **spec)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_CryptoEccSignatureSpec_Destroy()](#oh_cryptoeccsignaturespec_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*eccSignature | [in] ECC signature data in DER format. If NULL, an empty signature specification is created. |
| [OH_CryptoEccSignatureSpec](capi-cryptosignatureapi-oh-cryptoeccsignaturespec.md) \*\*spec | [out] Pointer to the ECC signature specification pointer. spec cannot be NULL, *spec must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if spec is NULL or *spec is not NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if parsing eccSignature fails or eccSignature contains an invalid DER-encoded ECDSA-Sig-Value.</li> </ul> |

**Reference**:

[OH_CryptoEccSignatureSpec_GetRAndS()](capi-crypto-signature-h.md#oh_cryptoeccsignaturespec_getrands)
[OH_CryptoEccSignatureSpec_SetRAndS()](capi-crypto-signature-h.md#oh_cryptoeccsignaturespec_setrands)


### OH_CryptoEccSignatureSpec_GetRAndS()

```c
OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_GetRAndS(OH_CryptoEccSignatureSpec *spec, Crypto_DataBlob *r, Crypto_DataBlob *s)
```

**Description**

Obtains the **r** and **s** values in ECC signing specifications. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoEccSignatureSpec object. This API can only be called after OH_CryptoEccSignatureSpec_Create and before OH_CryptoEccSignatureSpec_Destroy. This API can be called 0 or more times while the object is valid. Different OH_CryptoEccSignatureSpec objects may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_GetRAndS(OH_CryptoEccSignatureSpec *spec, Crypto_DataBlob *r, Crypto_DataBlob *s)--><!--Device-OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_GetRAndS(OH_CryptoEccSignatureSpec *spec, Crypto_DataBlob *r, Crypto_DataBlob *s)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoEccSignatureSpec](capi-cryptosignatureapi-oh-cryptoeccsignaturespec.md) \*spec | [in] ECC signature specification. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*r | [out] Pointer to the Crypto_DataBlob structure for storing the r value. Cannot be NULL. Initialize r to {0} before calling. Do not pre-allocate r->data. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*s | [out] Pointer to the Crypto_DataBlob structure for storing the s value. Cannot be NULL. Initialize s to {0} before calling. Do not pre-allocate s->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if spec, r, or s is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

### OH_CryptoEccSignatureSpec_SetRAndS()

```c
OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_SetRAndS(OH_CryptoEccSignatureSpec *spec, Crypto_DataBlob *r, Crypto_DataBlob *s)
```

**Description**

Sets the **r** and **s** values in ECC signing specifications. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoEccSignatureSpec object. This API can only be called after OH_CryptoEccSignatureSpec_Create and before OH_CryptoEccSignatureSpec_Destroy. This API can be called only once during the object's validity period, and it is recommended to call it on an empty specification created by OH_CryptoEccSignatureSpec_Create with a NULL input. Different OH_CryptoEccSignatureSpec objects may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_SetRAndS(OH_CryptoEccSignatureSpec *spec, Crypto_DataBlob *r, Crypto_DataBlob *s)--><!--Device-OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_SetRAndS(OH_CryptoEccSignatureSpec *spec, Crypto_DataBlob *r, Crypto_DataBlob *s)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoEccSignatureSpec](capi-cryptosignatureapi-oh-cryptoeccsignaturespec.md) \*spec | [in] ECC signature specification. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*r | [in] r value. This function performs a deep copy of the data in r and s. The caller can release r and s immediately after the function returns. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*s | [in] s value. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if spec, r, or s is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory operation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if crypto operation fails.</li> </ul> |

**Reference**:

[OH_CryptoEccSignatureSpec_Encode()](capi-crypto-signature-h.md#oh_cryptoeccsignaturespec_encode)


### OH_CryptoEccSignatureSpec_Encode()

```c
OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_Encode(OH_CryptoEccSignatureSpec *spec, Crypto_DataBlob *out)
```

**Description**

Encodes ECC signing specifications into signing data in DER format. This API is not concurrency-safe for the same object. The caller must serialize calls on the same OH_CryptoEccSignatureSpec object. This API can only be called after OH_CryptoEccSignatureSpec_Create and before OH_CryptoEccSignatureSpec_Destroy. This API can be called 0 or more times while the object is valid. Different OH_CryptoEccSignatureSpec objects may be used concurrently.

<!--Device-OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_Encode(OH_CryptoEccSignatureSpec *spec, Crypto_DataBlob *out)--><!--Device-OH_Crypto_ErrCode OH_CryptoEccSignatureSpec_Encode(OH_CryptoEccSignatureSpec *spec, Crypto_DataBlob *out)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoEccSignatureSpec](capi-cryptosignatureapi-oh-cryptoeccsignaturespec.md) \*spec | [in] ECC signature specification. Cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | [out] Pointer to the Crypto_DataBlob structure for storing the encoded signature. Cannot be NULL. Initialize out to {0} before calling. Do not pre-allocate out->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if spec or out is NULL, or r and s values have not been set via [OH_CryptoEccSignatureSpec_SetRAndS()](capi-crypto-signature-h.md#oh_cryptoeccsignaturespec_setrands).</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if unsupported operation or algorithm.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if encoding fails.</li> </ul> |

### OH_CryptoEccSignatureSpec_Destroy()

```c
void OH_CryptoEccSignatureSpec_Destroy(OH_CryptoEccSignatureSpec *spec)
```

**Description**

Destroys ECC signing specifications. This API is not concurrency-safe for the same object. Call this API to release the object when it is no longer needed. This API can be called only once. After this call, the object is destroyed and must not be used again.

<!--Device-void OH_CryptoEccSignatureSpec_Destroy(OH_CryptoEccSignatureSpec *spec)--><!--Device-void OH_CryptoEccSignatureSpec_Destroy(OH_CryptoEccSignatureSpec *spec)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoEccSignatureSpec](capi-cryptosignatureapi-oh-cryptoeccsignaturespec.md) \*spec | [in] ECC signature specification. |


