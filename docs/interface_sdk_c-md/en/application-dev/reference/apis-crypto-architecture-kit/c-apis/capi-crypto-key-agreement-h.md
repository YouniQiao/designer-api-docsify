# crypto_key_agreement.h

## Overview

Defines key agreement APIs.

**File to Include**: <CryptoArchitectureKit/crypto_key_agreement.h>

**Library**: libohcrypto.so

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Related module**: [CryptoKeyAgreementApi](capi-crypto-architecture-kit-cryptokeyagreementapi.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_CryptoKeyAgreement](capi-cryptokeyagreementapi-oh-cryptokeyagreement.md) | OH_CryptoKeyAgreement | Defines a struct for key agreement, which indicates the key agreement context. |

### Functions

| Name | Description |
| -- | -- |
| [OH_Crypto_ErrCode OH_CryptoKeyAgreement_Create(const char \*algoName, OH_CryptoKeyAgreement \*\*ctx)](#oh_cryptokeyagreement_create) | Creates a key agreement context based on the given algorithm name. |
| [OH_Crypto_ErrCode OH_CryptoKeyAgreement_GenerateSecret(OH_CryptoKeyAgreement \*ctx, OH_CryptoPrivKey \*privkey, OH_CryptoPubKey \*pubkey, Crypto_DataBlob \*secret)](#oh_cryptokeyagreement_generatesecret) | Generates a shared secret value. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoKeyAgreement context. Call order: first call OH_CryptoKeyAgreement_Create to create a key agreement context, then call OH_CryptoKeyAgreement_GenerateSecret to generate a shared secret (0 or more times), and finally call OH_CryptoKeyAgreement_Destroy to destroy the key agreement context (once). Different OH_CryptoKeyAgreement contexts may be used concurrently, provided they do not share key objects. |
| [void OH_CryptoKeyAgreement_Destroy(OH_CryptoKeyAgreement \*ctx)](#oh_cryptokeyagreement_destroy) | Destroys the key agreement context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again. |

## Function description

### OH_CryptoKeyAgreement_Create()

```c
OH_Crypto_ErrCode OH_CryptoKeyAgreement_Create(const char *algoName, OH_CryptoKeyAgreement **ctx)
```

**Description**

Creates a key agreement context based on the given algorithm name.

<!--Device-OH_Crypto_ErrCode OH_CryptoKeyAgreement_Create(const char *algoName, OH_CryptoKeyAgreement **ctx)--><!--Device-OH_Crypto_ErrCode OH_CryptoKeyAgreement_Create(const char *algoName, OH_CryptoKeyAgreement **ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_CryptoKeyAgreement_Destroy()](#oh_cryptokeyagreement_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*algoName | [in] Key agreement algorithm name. Cannot be NULL. Values: - ECDH ECC series since API version 20: "ECC224", "ECC256", "ECC384", "ECC521". - ECDH BrainPool series since API version 20: "ECC_BrainPoolP160r1", "ECC_BrainPoolP160t1", "ECC_BrainPoolP192r1", "ECC_BrainPoolP192t1", "ECC_BrainPoolP224r1", "ECC_BrainPoolP224t1", "ECC_BrainPoolP256r1", "ECC_BrainPoolP256t1", "ECC_BrainPoolP320r1", "ECC_BrainPoolP320t1", "ECC_BrainPoolP384r1", "ECC_BrainPoolP384t1", "ECC_BrainPoolP512r1", "ECC_BrainPoolP512t1". - "ECC_Secp256k1" supported since API version 20. - "X25519" supported since API version 20. - DH series since API version 20: "DH_modp1536", "DH_modp2048", "DH_modp3072", "DH_modp4096", "DH_modp6144", "DH_modp8192", "DH_ffdhe2048", "DH_ffdhe3072", "DH_ffdhe4096", "DH_ffdhe6144", "DH_ffdhe8192". - "ECC192" supported since API version 26.0.0. |
| [OH_CryptoKeyAgreement](capi-cryptokeyagreementapi-oh-cryptokeyagreement.md) \*\*ctx | [out] Pointer to the key agreement context pointer. ctx cannot be NULL, *ctx must be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if algoName or ctx is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if the algorithm is not supported.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if key agreement operation fails.</li> </ul> |

**Reference**:

[OH_CryptoKeyAgreement_GenerateSecret()](capi-crypto-key-agreement-h.md#oh_cryptokeyagreement_generatesecret)


### OH_CryptoKeyAgreement_GenerateSecret()

```c
OH_Crypto_ErrCode OH_CryptoKeyAgreement_GenerateSecret(OH_CryptoKeyAgreement *ctx, OH_CryptoPrivKey *privkey, OH_CryptoPubKey *pubkey, Crypto_DataBlob *secret)
```

**Description**

Generates a shared secret value. This API is not concurrency-safe for the same context. The caller must serialize calls on the same OH_CryptoKeyAgreement context. Call order: first call OH_CryptoKeyAgreement_Create to create a key agreement context, then call OH_CryptoKeyAgreement_GenerateSecret to generate a shared secret (0 or more times), and finally call OH_CryptoKeyAgreement_Destroy to destroy the key agreement context (once). Different OH_CryptoKeyAgreement contexts may be used concurrently, provided they do not share key objects.

<!--Device-OH_Crypto_ErrCode OH_CryptoKeyAgreement_GenerateSecret(OH_CryptoKeyAgreement *ctx, OH_CryptoPrivKey *privkey, OH_CryptoPubKey *pubkey, Crypto_DataBlob *secret)--><!--Device-OH_Crypto_ErrCode OH_CryptoKeyAgreement_GenerateSecret(OH_CryptoKeyAgreement *ctx, OH_CryptoPrivKey *privkey, OH_CryptoPubKey *pubkey, Crypto_DataBlob *secret)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Resource release**: [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoKeyAgreement](capi-cryptokeyagreementapi-oh-cryptokeyagreement.md) \*ctx | [in] A pointer to the key agreement context. The value cannot be NULL. |
| [OH_CryptoPrivKey](capi-cryptoasymkeyapi-oh-cryptoprivkey.md) \*privkey | [in] A private key. The value cannot be NULL. |
| [OH_CryptoPubKey](capi-cryptoasymkeyapi-oh-cryptopubkey.md) \*pubkey | [in] A public key. The value cannot be NULL. |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*secret | [out] A pointer to the **Crypto_DataBlob** struct used to store the shared secret value. The value cannot be NULL. Before calling this method, initialize the structure pointed to by **secret** to {0}. Do not pre-allocate secret->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) if the operation succeeds.</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) if ctx, privkey, pubkey, or secret is NULL.</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) if the algorithm is not supported.</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if memory allocation fails.</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) if the key agreement operation fails. Possible causes: the public key and private key do not belong to the same curve or algorithm, or the public key data is invalid.</li> </ul> |

### OH_CryptoKeyAgreement_Destroy()

```c
void OH_CryptoKeyAgreement_Destroy(OH_CryptoKeyAgreement *ctx)
```

**Description**

Destroys the key agreement context. This API is not concurrency-safe for the same context. Call this API to release the context when it is no longer needed. This API can be called only once. After this call, the context is destroyed and must not be used again.

<!--Device-void OH_CryptoKeyAgreement_Destroy(OH_CryptoKeyAgreement *ctx)--><!--Device-void OH_CryptoKeyAgreement_Destroy(OH_CryptoKeyAgreement *ctx)-End-->

**System capability**: SystemCapability.Security.CryptoFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CryptoKeyAgreement](capi-cryptokeyagreementapi-oh-cryptokeyagreement.md) \*ctx | [in] Key agreement context. |


