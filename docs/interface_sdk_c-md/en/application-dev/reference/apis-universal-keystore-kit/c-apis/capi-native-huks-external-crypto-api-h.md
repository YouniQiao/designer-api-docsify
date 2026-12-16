# native_huks_external_crypto_api.h

## Overview

Declares the HUKS APIs for external key management extensions.

**File to Include**: <huks/native_huks_external_crypto_api.h>

**Library**: libhuks_external_crypto.z.so

**System capability**: SystemCapability.Security.Huks.CryptoExtension

**Since**: 22

**Related module**: [HuksExternalCryptoApi](capi-universal-keystore-kit-huksexternalcryptoapi.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [struct OH_Huks_Result OH_Huks_RegisterProvider(const struct OH_Huks_Blob \*providerName, const OH_Huks_ExternalCryptoParamSet \*paramSet)](#oh_huks_registerprovider) | Registers an external key management extension provider. |
| [struct OH_Huks_Result OH_Huks_UnregisterProvider(const struct OH_Huks_Blob \*providerName, const OH_Huks_ExternalCryptoParamSet \*paramSet)](#oh_huks_unregisterprovider) | Unregisters an external key management extension provider. |
| [struct OH_Huks_Result OH_Huks_OpenResource(const struct OH_Huks_Blob \*resourceId, const OH_Huks_ExternalCryptoParamSet \*paramSet)](#oh_huks_openresource) | Opens a resource based on the specified resource ID. <br>Note: The opened resource must be closed using [OH_Huks_CloseResource()](capi-native-huks-external-crypto-api-h.md#oh_huks_closeresource). |
| [struct OH_Huks_Result OH_Huks_CloseResource(const struct OH_Huks_Blob \*resourceId, const OH_Huks_ExternalCryptoParamSet \*paramSet)](#oh_huks_closeresource) | Closes a resource based on the specified resource ID. |
| [struct OH_Huks_Result OH_Huks_GetUkeyPinAuthState(const struct OH_Huks_Blob \*resourceId, const OH_Huks_ExternalCryptoParamSet \*paramSet, OH_Huks_ExternalPinAuthState \*authState)](#oh_huks_getukeypinauthstate) | Obtains the PIN authorization state of the specified UKey resource ID. |
| [struct OH_Huks_Result OH_Huks_GetProperty(const struct OH_Huks_Blob \*resourceId, const struct OH_Huks_Blob \*propertyId, const OH_Huks_ExternalCryptoParamSet \*paramSetIn, OH_Huks_ExternalCryptoParamSet \*\*paramSetOut)](#oh_huks_getproperty) | Obtains the property information of the external key management capability extension provider. |
| [struct OH_Huks_Result OH_Huks_InitExternalCryptoParamSet(OH_Huks_ExternalCryptoParamSet \*\*paramSet)](#oh_huks_initexternalcryptoparamset) | Initializes a parameter set. |
| [struct OH_Huks_Result OH_Huks_AddExternalCryptoParams(OH_Huks_ExternalCryptoParamSet \*paramSet, const OH_Huks_ExternalCryptoParam \*params, uint32_t paramCnt)](#oh_huks_addexternalcryptoparams) | Adds parameters to a parameter set. |
| [struct OH_Huks_Result OH_Huks_BuildExternalCryptoParamSet(OH_Huks_ExternalCryptoParamSet \*\*paramSet)](#oh_huks_buildexternalcryptoparamset) | Builds a parameter set. |
| [void OH_Huks_FreeExternalCryptoParamSet(OH_Huks_ExternalCryptoParamSet \*\*paramSet)](#oh_huks_freeexternalcryptoparamset) | Destroys a parameter set and releases related memory. |
| [struct OH_Huks_Result OH_Huks_GetExternalCryptoParam(OH_Huks_ExternalCryptoParamSet \*paramSet, const uint32_t tag, OH_Huks_ExternalCryptoParam \*\*param)](#oh_huks_getexternalcryptoparam) | Obtains a specified parameter from a parameter set. |

## Function description

### OH_Huks_RegisterProvider()

```c
struct OH_Huks_Result OH_Huks_RegisterProvider(const struct OH_Huks_Blob *providerName, const OH_Huks_ExternalCryptoParamSet *paramSet)
```

**Description**

Registers an external key management extension provider.

<!--Device-struct OH_Huks_Result OH_Huks_RegisterProvider(const struct OH_Huks_Blob *providerName, const OH_Huks_ExternalCryptoParamSet *paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_RegisterProvider(const struct OH_Huks_Blob *providerName, const OH_Huks_ExternalCryptoParamSet *paramSet)-End-->

**System capability**: SystemCapability.Security.Huks.CryptoExtension

**Required permission**: ohos.permission.CRYPTO_EXTENSION_REGISTER

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| const struct OH_Huks_Blob \*providerName | [in] Pointer to the provider name. The value cannot be null. |
| [const OH_Huks_ExternalCryptoParamSet](capi-huksexternalcryptotypeapi-oh-huks-externalcryptoparamset.md) \*paramSet | [in] Pointer to the registration parameters. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| struct OH_Huks_Result | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_PERMISSION_FAIL 201: Permission verification fails. Apply for the required permission first. </li> <li>OH_HUKS_ERR_CODE_NOT_SUPPORTED_API 801: The API is not supported. </li> <li>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002: Failed to obtain the provider parameters. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication failed. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: Invalid **providerName** or **paramSet**. </li> <li>OH_HUKS_ERR_CODE_ITEM_EXISTS 12000019: The provider has been registered. </li> <li>OH_HUKS_ERR_CODE_EXTERNAL_MODULE 12000020: An error occurs in the dependent module. </li> <li>OH_HUKS_ERR_CODE_EXCEED_LIMIT 12000025: The number of providers exceeds the upper limit. </li> </ul> |

### OH_Huks_UnregisterProvider()

```c
struct OH_Huks_Result OH_Huks_UnregisterProvider(const struct OH_Huks_Blob *providerName, const OH_Huks_ExternalCryptoParamSet *paramSet)
```

**Description**

Unregisters an external key management extension provider.

<!--Device-struct OH_Huks_Result OH_Huks_UnregisterProvider(const struct OH_Huks_Blob *providerName, const OH_Huks_ExternalCryptoParamSet *paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_UnregisterProvider(const struct OH_Huks_Blob *providerName, const OH_Huks_ExternalCryptoParamSet *paramSet)-End-->

**System capability**: SystemCapability.Security.Huks.CryptoExtension

**Required permission**: ohos.permission.CRYPTO_EXTENSION_REGISTER

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| const struct OH_Huks_Blob \*providerName | [in] Pointer to the provider name. The value cannot be null. |
| [const OH_Huks_ExternalCryptoParamSet](capi-huksexternalcryptotypeapi-oh-huks-externalcryptoparamset.md) \*paramSet | [in] Pointer to the unregistration parameters. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| struct OH_Huks_Result | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_PERMISSION_FAIL 201: Permission verification fails. Apply for the required permission first. </li> <li>OH_HUKS_ERR_CODE_NOT_SUPPORTED_API 801: The API is not supported. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication failed. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The specified provider is not found. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: An internal system error occurs. The key management extension module is not loaded. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: Invalid **providerName**. </li> </ul> |

### OH_Huks_OpenResource()

```c
struct OH_Huks_Result OH_Huks_OpenResource(const struct OH_Huks_Blob *resourceId, const OH_Huks_ExternalCryptoParamSet *paramSet)
```

**Description**

Opens a resource based on the specified resource ID. <br>Note: The opened resource must be closed using [OH_Huks_CloseResource()](capi-native-huks-external-crypto-api-h.md#oh_huks_closeresource).

<!--Device-struct OH_Huks_Result OH_Huks_OpenResource(const struct OH_Huks_Blob *resourceId, const OH_Huks_ExternalCryptoParamSet *paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_OpenResource(const struct OH_Huks_Blob *resourceId, const OH_Huks_ExternalCryptoParamSet *paramSet)-End-->

**System capability**: SystemCapability.Security.Huks.CryptoExtension

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| const struct OH_Huks_Blob \*resourceId | [in] Pointer to the resource ID of the specified provider. The value cannot be null. |
| [const OH_Huks_ExternalCryptoParamSet](capi-huksexternalcryptotypeapi-oh-huks-externalcryptoparamset.md) \*paramSet | [in] Pointer to the handle operation parameters. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| struct OH_Huks_Result | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_NOT_SUPPORTED_API 801: The API is not supported. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication failed. </li> <li>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006: The UKey driver reports an error. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The cached resource handle is not found. Open the resource based on the resource ID first. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: An internal system error occurs. The processing function is not found. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_KEY_ALREADY_EXIST 12000017: The resource is already open. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: Invalid **resourceId** or **paramSet**. </li> <li>OH_HUKS_ERR_CODE_EXTERNAL_MODULE 12000020: Provider execution fails. </li> <li>OH_HUKS_ERR_CODE_BUSY 12000024: The provider or UKey is busy. </li> <li>OH_HUKS_ERR_CODE_EXCEED_LIMIT 12000025: The number of opened resources exceeds the limit. </li> </ul> |

### OH_Huks_CloseResource()

```c
struct OH_Huks_Result OH_Huks_CloseResource(const struct OH_Huks_Blob *resourceId, const OH_Huks_ExternalCryptoParamSet *paramSet)
```

**Description**

Closes a resource based on the specified resource ID.

<!--Device-struct OH_Huks_Result OH_Huks_CloseResource(const struct OH_Huks_Blob *resourceId, const OH_Huks_ExternalCryptoParamSet *paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_CloseResource(const struct OH_Huks_Blob *resourceId, const OH_Huks_ExternalCryptoParamSet *paramSet)-End-->

**System capability**: SystemCapability.Security.Huks.CryptoExtension

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| const struct OH_Huks_Blob \*resourceId | [in] Pointer to the resource ID of the specified provider. The value cannot be null. |
| [const OH_Huks_ExternalCryptoParamSet](capi-huksexternalcryptotypeapi-oh-huks-externalcryptoparamset.md) \*paramSet | [in] Pointer to the handle operation parameters. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| struct OH_Huks_Result | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_NOT_SUPPORTED_API 801: The API is not supported. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication failed. </li> <li>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006: The UKey driver reports an error. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: An internal system error occurs. The processing function is not found. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: Invalid **resourceId** or **paramSet**. </li> <li>OH_HUKS_ERR_CODE_EXTERNAL_MODULE 12000020: Provider execution fails. </li> <li>OH_HUKS_ERR_CODE_BUSY 12000024: The provider or UKey is busy. </li> </ul> |

### OH_Huks_GetUkeyPinAuthState()

```c
struct OH_Huks_Result OH_Huks_GetUkeyPinAuthState(const struct OH_Huks_Blob *resourceId, const OH_Huks_ExternalCryptoParamSet *paramSet, OH_Huks_ExternalPinAuthState *authState)
```

**Description**

Obtains the PIN authorization state of the specified UKey resource ID.

<!--Device-struct OH_Huks_Result OH_Huks_GetUkeyPinAuthState(const struct OH_Huks_Blob *resourceId, const OH_Huks_ExternalCryptoParamSet *paramSet, OH_Huks_ExternalPinAuthState *authState)--><!--Device-struct OH_Huks_Result OH_Huks_GetUkeyPinAuthState(const struct OH_Huks_Blob *resourceId, const OH_Huks_ExternalCryptoParamSet *paramSet, OH_Huks_ExternalPinAuthState *authState)-End-->

**System capability**: SystemCapability.Security.Huks.CryptoExtension

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| const struct OH_Huks_Blob \*resourceId | [in] Pointer to the resource ID of the specified provider. The value cannot be null. |
| [const OH_Huks_ExternalCryptoParamSet](capi-huksexternalcryptotypeapi-oh-huks-externalcryptoparamset.md) \*paramSet | [in] Pointer to the PIN authorization parameters. The value cannot be null. |
| [OH_Huks_ExternalPinAuthState](capi-native-huks-external-crypto-type-h.md#oh_huks_externalpinauthstate) \*authState | [out] Pointer to whether a specified index is authorized. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| struct OH_Huks_Result | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_NOT_SUPPORTED_API 801: The API is not supported. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication failed. </li> <li>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006: The UKey driver reports an error. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The specified resource ID is invalid. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: An internal system error occurs. The processing function is not found. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: Invalid **resourceId** or **paramSet**. </li> <li>OH_HUKS_ERR_CODE_EXTERNAL_MODULE 12000020: Provider execution fails. </li> <li>OH_HUKS_ERR_CODE_BUSY 12000024: The provider or UKey is busy. </li> </ul> |

### OH_Huks_GetProperty()

```c
struct OH_Huks_Result OH_Huks_GetProperty(const struct OH_Huks_Blob *resourceId, const struct OH_Huks_Blob *propertyId, const OH_Huks_ExternalCryptoParamSet *paramSetIn, OH_Huks_ExternalCryptoParamSet **paramSetOut)
```

**Description**

Obtains the property information of the external key management capability extension provider.

<!--Device-struct OH_Huks_Result OH_Huks_GetProperty(const struct OH_Huks_Blob *resourceId, const struct OH_Huks_Blob *propertyId, const OH_Huks_ExternalCryptoParamSet *paramSetIn, OH_Huks_ExternalCryptoParamSet **paramSetOut)--><!--Device-struct OH_Huks_Result OH_Huks_GetProperty(const struct OH_Huks_Blob *resourceId, const struct OH_Huks_Blob *propertyId, const OH_Huks_ExternalCryptoParamSet *paramSetIn, OH_Huks_ExternalCryptoParamSet **paramSetOut)-End-->

**System capability**: SystemCapability.Security.Huks.CryptoExtension

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| const struct OH_Huks_Blob \*resourceId | [in] Pointer to the resource ID of the specified provider. The value cannot be null. |
| const struct OH_Huks_Blob \*propertyId | [in] Pointer to the name of the property function defined by GMT 0016-2023. The value cannot be null. |
| [const OH_Huks_ExternalCryptoParamSet](capi-huksexternalcryptotypeapi-oh-huks-externalcryptoparamset.md) \*paramSetIn | [in] Pointer to the input operation parameters. The value cannot be null. |
| [OH_Huks_ExternalCryptoParamSet](capi-huksexternalcryptotypeapi-oh-huks-externalcryptoparamset.md) \*\*paramSetOut | [out] Double pointer to the output parameters, which must contain the **OH_HUKS_EXT_CRYPTO_TAG_EXTRA_DATA** parameter. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| struct OH_Huks_Result | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_NOT_SUPPORTED_API 801: The API is not supported. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication failed. </li> <li>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006: Driver error. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The specified handle in the cache is not found. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: An internal system error occurs. The processing function is not found. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The **resourceId**, **propertyId**, **paramSetIn**, or **paramSetOut** parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_EXTERNAL_MODULE 12000020: The provider or Ukey internal execution failed. </li> <li>OH_HUKS_ERR_CODE_PIN_LOCKED 12000021: The PIN is locked. </li> <li>OH_HUKS_ERR_CODE_PIN_NO_AUTH 12000023: The PIN authentication failed. </li> <li>OH_HUKS_ERR_CODE_BUSY 12000024: The resources in the provider or Ukey are being used. </li> </ul> |

### OH_Huks_InitExternalCryptoParamSet()

```c
struct OH_Huks_Result OH_Huks_InitExternalCryptoParamSet(OH_Huks_ExternalCryptoParamSet **paramSet)
```

**Description**

Initializes a parameter set.

<!--Device-struct OH_Huks_Result OH_Huks_InitExternalCryptoParamSet(OH_Huks_ExternalCryptoParamSet **paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_InitExternalCryptoParamSet(OH_Huks_ExternalCryptoParamSet **paramSet)-End-->

**System capability**: SystemCapability.Security.Huks.CryptoExtension

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Huks_ExternalCryptoParamSet](capi-huksexternalcryptotypeapi-oh-huks-externalcryptoparamset.md) \*\*paramSet | [out] Double pointer to the parameter set to initialize. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| struct OH_Huks_Result | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: Invalid **paramSet**. </li> </ul> |

### OH_Huks_AddExternalCryptoParams()

```c
struct OH_Huks_Result OH_Huks_AddExternalCryptoParams(OH_Huks_ExternalCryptoParamSet *paramSet, const OH_Huks_ExternalCryptoParam *params, uint32_t paramCnt)
```

**Description**

Adds parameters to a parameter set.

<!--Device-struct OH_Huks_Result OH_Huks_AddExternalCryptoParams(OH_Huks_ExternalCryptoParamSet *paramSet, const OH_Huks_ExternalCryptoParam *params, uint32_t paramCnt)--><!--Device-struct OH_Huks_Result OH_Huks_AddExternalCryptoParams(OH_Huks_ExternalCryptoParamSet *paramSet, const OH_Huks_ExternalCryptoParam *params, uint32_t paramCnt)-End-->

**System capability**: SystemCapability.Security.Huks.CryptoExtension

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Huks_ExternalCryptoParamSet](capi-huksexternalcryptotypeapi-oh-huks-externalcryptoparamset.md) \*paramSet | [in,out] Pointer to the parameter set to which parameters are to be added. The value cannot be null. |
| [const OH_Huks_ExternalCryptoParam](capi-huksexternalcryptotypeapi-oh-huks-externalcryptoparam.md) \*params | [in] Pointer to the parameter array to be added. The value cannot be null. |
| uint32_t paramCnt | [in] Number of parameters to be added. |

**Returns**:

| Type | Description |
| -- | -- |
| struct OH_Huks_Result | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: **params** is **NULL** or **paramSet** is invalid. </li> </ul> |

### OH_Huks_BuildExternalCryptoParamSet()

```c
struct OH_Huks_Result OH_Huks_BuildExternalCryptoParamSet(OH_Huks_ExternalCryptoParamSet **paramSet)
```

**Description**

Builds a parameter set.

<!--Device-struct OH_Huks_Result OH_Huks_BuildExternalCryptoParamSet(OH_Huks_ExternalCryptoParamSet **paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_BuildExternalCryptoParamSet(OH_Huks_ExternalCryptoParamSet **paramSet)-End-->

**System capability**: SystemCapability.Security.Huks.CryptoExtension

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Huks_ExternalCryptoParamSet](capi-huksexternalcryptotypeapi-oh-huks-externalcryptoparamset.md) \*\*paramSet | [in,out] Double pointer to the parameter set to build. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| struct OH_Huks_Result | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: Invalid **paramSet**. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> </ul> |

### OH_Huks_FreeExternalCryptoParamSet()

```c
void OH_Huks_FreeExternalCryptoParamSet(OH_Huks_ExternalCryptoParamSet **paramSet)
```

**Description**

Destroys a parameter set and releases related memory.

<!--Device-void OH_Huks_FreeExternalCryptoParamSet(OH_Huks_ExternalCryptoParamSet **paramSet)--><!--Device-void OH_Huks_FreeExternalCryptoParamSet(OH_Huks_ExternalCryptoParamSet **paramSet)-End-->

**System capability**: SystemCapability.Security.Huks.CryptoExtension

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Huks_ExternalCryptoParamSet](capi-huksexternalcryptotypeapi-oh-huks-externalcryptoparamset.md) \*\*paramSet | [in,out] Double pointer to the parameter set to destroy. If this parameter is null, no operation is performed. |

### OH_Huks_GetExternalCryptoParam()

```c
struct OH_Huks_Result OH_Huks_GetExternalCryptoParam(OH_Huks_ExternalCryptoParamSet *paramSet, const uint32_t tag, OH_Huks_ExternalCryptoParam **param)
```

**Description**

Obtains a specified parameter from a parameter set.

<!--Device-struct OH_Huks_Result OH_Huks_GetExternalCryptoParam(OH_Huks_ExternalCryptoParamSet *paramSet, const uint32_t tag, OH_Huks_ExternalCryptoParam **param)--><!--Device-struct OH_Huks_Result OH_Huks_GetExternalCryptoParam(OH_Huks_ExternalCryptoParamSet *paramSet, const uint32_t tag, OH_Huks_ExternalCryptoParam **param)-End-->

**System capability**: SystemCapability.Security.Huks.CryptoExtension

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Huks_ExternalCryptoParamSet](capi-huksexternalcryptotypeapi-oh-huks-externalcryptoparamset.md) \*paramSet | [in] Pointer to the target parameter set. The value cannot be null. |
| const uint32_t tag | [in] Tag of the parameter to obtain. |
| [OH_Huks_ExternalCryptoParam](capi-huksexternalcryptotypeapi-oh-huks-externalcryptoparam.md) \*\*param | [out] Double pointer to the obtained parameter. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| struct OH_Huks_Result | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The **paramSet** or **param** is invalid, or the parameter does not exist in the set. </li> </ul> |


