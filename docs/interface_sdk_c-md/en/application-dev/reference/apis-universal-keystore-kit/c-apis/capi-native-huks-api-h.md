# native_huks_api.h

## Overview

Declares the APIs used to access HUKS.

**File to Include**: <huks/native_huks_api.h>

**Library**: libhuks_ndk.z.so

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Related module**: [HuksKeyApi](capi-universal-keystore-kit-hukskeyapi.md)

## Summary

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [struct OH_Huks_Result OH_Huks_GetSdkVersion(struct OH_Huks_Blob \*sdkVersion)](#oh_huks_getsdkversion) | - | Obtains the current HUKS SDK version number. |
| [struct OH_Huks_Result OH_Huks_GenerateKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSetIn, struct OH_Huks_ParamSet \*paramSetOut)](#oh_huks_generatekeyitem) | - | Generates a key. |
| [struct OH_Huks_Result OH_Huks_ImportKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, const struct OH_Huks_Blob \*key)](#oh_huks_importkeyitem) | - | Imports a key in plaintext. |
| [struct OH_Huks_Result OH_Huks_ImportWrappedKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_Blob \*wrappingKeyAlias, const struct OH_Huks_ParamSet \*paramSet, const struct OH_Huks_Blob \*wrappedKeyData)](#oh_huks_importwrappedkeyitem) | - | Imports a key in ciphertext. |
| [struct OH_Huks_Result OH_Huks_ExportPublicKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_Blob \*key)](#oh_huks_exportpublickeyitem) | - | Exports the public key. |
| [struct OH_Huks_Result OH_Huks_DeleteKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet)](#oh_huks_deletekeyitem) | - | Deletes a key. |
| [struct OH_Huks_Result OH_Huks_GetKeyItemParamSet(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSetIn, struct OH_Huks_ParamSet \*paramSetOut)](#oh_huks_getkeyitemparamset) | - | Obtains the parameter set of a key. |
| [struct OH_Huks_Result OH_Huks_IsKeyItemExist(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet)](#oh_huks_iskeyitemexist) | - | Checks whether a key exists. |
| [struct OH_Huks_Result OH_Huks_AttestKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_CertChain \*certChain)](#oh_huks_attestkeyitem) | - | Obtains the certificate chain of a key. This API is available only to system applications. |
| [struct OH_Huks_Result OH_Huks_AnonAttestKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_CertChain \*certChain)](#oh_huks_anonattestkeyitem) | - | Obtains the certificate chain of a key. This is a time-consuming API that involves network operations. The caller can obtain the certificate chain through an asynchronous thread. |
| [struct OH_Huks_Result OH_Huks_AnonAttestKeyItemOffline(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_CertChain \*certChain)](#oh_huks_anonattestkeyitemoffline) | - | Obtains an anonymous key certificate offline. The offline key attestation depends on the network. You need to periodically connect to the network to use this API to update the offline certificate. The offline anonymous key attestation requires that the local time be accurate. Otherwise, the certificate of the peer end may expire and cannot work properly. |
| [typedef void (\*OH_Huks_AsyncAnonAttestCallback)(void \*outOwnedCtxData, int32_t result, const struct OH_Huks_CertChain \*outBorrowedCertChain)](#oh_huks_asyncanonattestcallback) | OH_Huks_AsyncAnonAttestCallback | Defines the callback function pointer for receiving the asynchronous anonymous attestation result. |
| [struct OH_Huks_Result OH_Huks_AsyncAnonAttestKeyItem(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, const OH_Huks_AsyncAnonAttestCallback callback, void \*ctxData)](#oh_huks_asyncanonattestkeyitem) | - | Obtains the certificate chain of a key. This API asynchronously performs anonymous attestation on a specified key. This is a time-consuming API that involves network operations. |
| [struct OH_Huks_Result OH_Huks_InitSession(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_Blob \*handle, struct OH_Huks_Blob \*token)](#oh_huks_initsession) | - | Initializes a key session. This function returns a session handle(mandatory) and a challenge value(optional) This API needs to work with the [OH_Huks_UpdateSession()](capi-native-huks-api-h.md#oh_huks_updatesession) and [OH_Huks_FinishSession()](capi-native-huks-api-h.md#oh_huks_finishsession) API. If the operation fails, call [OH_Huks_AbortSession()](capi-native-huks-api-h.md#oh_huks_abortsession) to abort the session. |
| [struct OH_Huks_Result OH_Huks_UpdateSession(const struct OH_Huks_Blob \*handle, const struct OH_Huks_ParamSet \*paramSet, const struct OH_Huks_Blob \*inData, struct OH_Huks_Blob \*outData)](#oh_huks_updatesession) | - | Adds data by segment for the key operation, performs the related key operation, and outputs the processed data. You need to use the handle generated by [OH_Huks_InitSession()](capi-native-huks-api-h.md#oh_huks_initsession) to identify the session. After the operation is complete, you need to call [OH_Huks_FinishSession()](capi-native-huks-api-h.md#oh_huks_finishsession) to end the session. If the operation fails, call [OH_Huks_AbortSession()](capi-native-huks-api-h.md#oh_huks_abortsession) to abort the session. |
| [struct OH_Huks_Result OH_Huks_FinishSession(const struct OH_Huks_Blob \*handle, const struct OH_Huks_ParamSet \*paramSet, const struct OH_Huks_Blob \*inData, struct OH_Huks_Blob \*outData)](#oh_huks_finishsession) | - | Finishes a key session. You need to use the handle generated by [OH_Huks_InitSession()](capi-native-huks-api-h.md#oh_huks_initsession) to identify the session. If the operation fails, call [OH_Huks_AbortSession()](capi-native-huks-api-h.md#oh_huks_abortsession) to abort the session. |
| [struct OH_Huks_Result OH_Huks_AbortSession(const struct OH_Huks_Blob \*handle, const struct OH_Huks_ParamSet \*paramSet)](#oh_huks_abortsession) | - | Aborts a key session. You need to use the handle generated by [OH_Huks_InitSession()](capi-native-huks-api-h.md#oh_huks_initsession) to identify the session. If the operation of the [OH_Huks_InitSession()](capi-native-huks-api-h.md#oh_huks_initsession), [OH_Huks_UpdateSession()](capi-native-huks-api-h.md#oh_huks_updatesession), or [OH_Huks_FinishSession()](capi-native-huks-api-h.md#oh_huks_finishsession) API fails, call this API to abort the session. |
| [struct OH_Huks_Result OH_Huks_ListAliases(const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_KeyAliasSet \*\*outData)](#oh_huks_listaliases) | - | Obtains the key alias set. |
| [struct OH_Huks_Result OH_Huks_WrapKey(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_Blob \*wrappedKey)](#oh_huks_wrapkey) | - | Exports a wrapped key. |
| [struct OH_Huks_Result OH_Huks_UnwrapKey(const struct OH_Huks_Blob \*keyAlias, const struct OH_Huks_ParamSet \*paramSet, struct OH_Huks_Blob \*wrappedKey)](#oh_huks_unwrapkey) | - | Imports a wrapped key. |

## Function description

### OH_Huks_GetSdkVersion()

```c
struct OH_Huks_Result OH_Huks_GetSdkVersion(struct OH_Huks_Blob *sdkVersion)
```

**Description**

Obtains the current HUKS SDK version number.

<!--Device-struct OH_Huks_Result OH_Huks_GetSdkVersion(struct OH_Huks_Blob *sdkVersion)--><!--Device-struct OH_Huks_Result OH_Huks_GetSdkVersion(struct OH_Huks_Blob *sdkVersion)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*sdkVersion | [out] Pointer to the SDK version (string) obtained. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The value of **sdkVersion** or **sdkVersion->data** is null, or the value of **sdkVersion->size** is too small. </li> </ul> |

### OH_Huks_GenerateKeyItem()

```c
struct OH_Huks_Result OH_Huks_GenerateKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSetIn, struct OH_Huks_ParamSet *paramSetOut)
```

**Description**

Generates a key.

<!--Device-struct OH_Huks_Result OH_Huks_GenerateKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSetIn, struct OH_Huks_ParamSet *paramSetOut)--><!--Device-struct OH_Huks_Result OH_Huks_GenerateKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSetIn, struct OH_Huks_ParamSet *paramSetOut)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | [in] Pointer to the alias of the key to generate. The alias must be unique in the process of the service. The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSetIn | [in] Pointer to the parameter set for generating the key. The value cannot be null. |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSetOut | [out] If a temporary key is generated, this parameter stores the key data and cannot be null. If a non-temporary key is generated, this parameter is not used and can be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The **keyAlias**, **paramSetIn**, or **paramSetOut** parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001: This feature is not supported currently. </li> <li>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002: Failed to obtain the key parameter. </li> <li>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003: The key parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_FILE_OPERATION_FAIL 12000004: Failed to delete or write the file. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006: The encryption engine fails. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The key file does not exist. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_CALL_SERVICE_FAILED 12000015: Failed to connect to the user IAM. </li> <li>OH_HUKS_ERR_CODE_DEVICE_PASSWORD_UNSET 12000016: No device password is set. </li> <li>OH_HUKS_ERR_CODE_KEY_ALREADY_EXIST 12000017: A key with the same name already exists.(This error code is added in API version 20.) </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The group name specified by accessing the group tag is invalid.( This error code is added in API version 23.) </li> </ul> |

### OH_Huks_ImportKeyItem()

```c
struct OH_Huks_Result OH_Huks_ImportKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *key)
```

**Description**

Imports a key in plaintext.

<!--Device-struct OH_Huks_Result OH_Huks_ImportKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *key)--><!--Device-struct OH_Huks_Result OH_Huks_ImportKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *key)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | [in] Pointer to the alias of the key to import. The alias must be unique in the process of the service. The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set of the key to import. The value cannot be null. |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*key | [in] Pointer to the data of the key to import, complying with the format requirements of HUKS. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The **keyAlias**, **paramSet**, or **key** parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001: This feature is not supported currently. </li> <li>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002: Failed to obtain the key parameter. </li> <li>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003: The key parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_FILE_OPERATION_FAIL 12000004: Failed to delete or write the file. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_CALL_SERVICE_FAILED 12000015: Failed to connect to the user IAM. </li> <li>OH_HUKS_ERR_CODE_KEY_ALREADY_EXIST 12000017: A key with the same name already exists.(This error code is added in API version 20.) </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The group name specified by accessing the group tag is invalid.( This error code is added in API version 23.) </li> </ul> |

### OH_Huks_ImportWrappedKeyItem()

```c
struct OH_Huks_Result OH_Huks_ImportWrappedKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_Blob *wrappingKeyAlias, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *wrappedKeyData)
```

**Description**

Imports a key in ciphertext.

<!--Device-struct OH_Huks_Result OH_Huks_ImportWrappedKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_Blob *wrappingKeyAlias, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *wrappedKeyData)--><!--Device-struct OH_Huks_Result OH_Huks_ImportWrappedKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_Blob *wrappingKeyAlias, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *wrappedKeyData)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | [in] Pointer to the alias of the key to import. The alias must be unique in the process of the service. The value cannot be null. |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*wrappingKeyAlias | [in] Pointer to the alias of the key used for key agreement or digital envelope decryption. The key corresponding to this alias must already exist. The key generated after key agreement or decryption is then used to decrypt the key to import. The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set for importing the key in ciphertext. The value cannot be null. |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*wrappedKeyData | [in] Pointer to the data of the key to import, complying with the format requirements of HUKS. For details, see [OH_Huks_AlgSuite](capi-native-huks-type-h.md#oh_huks_algsuite). The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The **keyAlias**, **wrappingKeyAlias**, **paramSet**, or **wrappedKeyData** parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001: This feature is not supported currently. </li> <li>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002: Failed to obtain the key parameter. </li> <li>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003: The key parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_FILE_OPERATION_FAIL 12000004: Failed to delete or write the file. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006: The encryption engine fails. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_CALL_SERVICE_FAILED 12000015: Failed to connect to the user IAM. </li> <li>OH_HUKS_ERR_CODE_KEY_ALREADY_EXIST 12000017: A key with the same name already exists.(This error code is added in API version 20.) </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The group name specified by accessing the group tag is invalid.( This error code is added in API version 23.) </li> </ul> |

### OH_Huks_ExportPublicKeyItem()

```c
struct OH_Huks_Result OH_Huks_ExportPublicKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *key)
```

**Description**

Exports the public key.

<!--Device-struct OH_Huks_Result OH_Huks_ExportPublicKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *key)--><!--Device-struct OH_Huks_Result OH_Huks_ExportPublicKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *key)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | [in] Pointer to the alias of the public key to export. It must be the same as the alias used for generating the key. The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set for exporting the public key. If no additional parameter is required, pass null. |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*key | [out] Pointer to the public key exported. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The **keyAlias**, **paramSet**, or **key** parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001: This feature is not supported currently. </li> <li>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002: Failed to obtain the key parameter. </li> <li>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003: The key parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The key file does not exist. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The group name specified by accessing the group tag is invalid.( This error code is added in API version 23.) </li> </ul> |

### OH_Huks_DeleteKeyItem()

```c
struct OH_Huks_Result OH_Huks_DeleteKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet)
```

**Description**

Deletes a key.

<!--Device-struct OH_Huks_Result OH_Huks_DeleteKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_DeleteKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | [in] Pointer to the alias of the key to delete. It must be the same as the alias used for generating the key. The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set for deleting the key. If no additional parameter is required, pass null. In this case, the default key storage level is [OH_HUKS_AUTH_STORAGE_LEVEL_CE](capi-native-huks-type-h.md#oh_huks_authstoragelevel). |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The **keyAlias** or **paramSet** parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002: Failed to obtain the key parameter. </li> <li>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003: The key parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The key file does not exist. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The group name specified by accessing the group tag is invalid.( This error code is added in API version 23.) </li> </ul> |

### OH_Huks_GetKeyItemParamSet()

```c
struct OH_Huks_Result OH_Huks_GetKeyItemParamSet(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSetIn, struct OH_Huks_ParamSet *paramSetOut)
```

**Description**

Obtains the parameter set of a key.

<!--Device-struct OH_Huks_Result OH_Huks_GetKeyItemParamSet(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSetIn, struct OH_Huks_ParamSet *paramSetOut)--><!--Device-struct OH_Huks_Result OH_Huks_GetKeyItemParamSet(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSetIn, struct OH_Huks_ParamSet *paramSetOut)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | [in] Pointer to the alias of the target key. The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSetIn | [in] Pointer to the tag for obtaining the parameter set. If no additional parameter is required, pass null. |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSetOut | [out] Pointer to the parameter set obtained. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The **keyAlias**, **paramSetIn**, or **paramSetOut** parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001: This feature is not supported currently. </li> <li>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002: Failed to obtain the key parameter. </li> <li>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003: The key parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The key file does not exist. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The group name specified by accessing the group tag is invalid.( This error code is added in API version 23.) </li> </ul> |

### OH_Huks_IsKeyItemExist()

```c
struct OH_Huks_Result OH_Huks_IsKeyItemExist(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet)
```

**Description**

Checks whether a key exists.

<!--Device-struct OH_Huks_Result OH_Huks_IsKeyItemExist(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_IsKeyItemExist(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | [in] Pointer to the alias of the key to check. The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set for checking the key. If no additional parameter is required, pass null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The **keyAlias** or **paramSet** parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002: Failed to obtain the key parameter. </li> <li>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003: The key parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The key file does not exist. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The group name specified by accessing the group tag is invalid.( This error code is added in API version 23.) </li> </ul> |

### OH_Huks_AttestKeyItem()

```c
struct OH_Huks_Result OH_Huks_AttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)
```

**Description**

Obtains the certificate chain of a key. This API is available only to system applications.

<!--Device-struct OH_Huks_Result OH_Huks_AttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)--><!--Device-struct OH_Huks_Result OH_Huks_AttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Required permission**: ohos.permission.ATTEST_KEY [since 11] or ohos.permission.ENTERPRISE_ATTEST_KEY [since 26.1.0]

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | [in] Pointer to the alias of the target key. The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set for obtaining the certificate chain. The value cannot be null. |
| [struct OH_Huks_CertChain](capi-hukstypeapi-oh-huks-certchain.md) \*certChain | [out] Pointer to the certificate chain obtained. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_PERMISSION_FAIL 201: Permission verification fails. Request the required permission first. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The **keyAlias**, **paramSet**, or **certChain** parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001: This feature is not supported currently. </li> <li>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002: Failed to obtain the key parameter. </li> <li>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003: The key parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006: The encryption engine fails. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The key file does not exist. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The group name specified by accessing the group tag is invalid.( This error code is added in API version 23.) </li> </ul> |

### OH_Huks_AnonAttestKeyItem()

```c
struct OH_Huks_Result OH_Huks_AnonAttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)
```

**Description**

Obtains the certificate chain of a key. This is a time-consuming API that involves network operations. The caller can obtain the certificate chain through an asynchronous thread.

<!--Device-struct OH_Huks_Result OH_Huks_AnonAttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)--><!--Device-struct OH_Huks_Result OH_Huks_AnonAttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | [in] Pointer to the alias of the target key. The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set for obtaining the certificate chain. The value cannot be null. |
| [struct OH_Huks_CertChain](capi-hukstypeapi-oh-huks-certchain.md) \*certChain | [out] Pointer to the certificate chain obtained. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The **keyAlias**, **paramSet**, or **certChain** parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001: This feature is not supported currently. </li> <li>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002: Failed to obtain the key parameter. </li> <li>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003: The key parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006: The encryption engine fails. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The key file does not exist. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The group name specified by accessing the group tag is invalid.( This error code is added in API version 23.) </li> </ul> |

### OH_Huks_AnonAttestKeyItemOffline()

```c
struct OH_Huks_Result OH_Huks_AnonAttestKeyItemOffline(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)
```

**Description**

Obtains an anonymous key certificate offline. The offline key attestation depends on the network. You need to periodically connect to the network to use this API to update the offline certificate. The offline anonymous key attestation requires that the local time be accurate. Otherwise, the certificate of the peer end may expire and cannot work properly.

<!--Device-struct OH_Huks_Result OH_Huks_AnonAttestKeyItemOffline(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)--><!--Device-struct OH_Huks_Result OH_Huks_AnonAttestKeyItemOffline(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_CertChain *certChain)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | [in] Pointer to the key alias. The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set for obtaining the certificate chain. The value cannot be null. |
| [struct OH_Huks_CertChain](capi-hukstypeapi-oh-huks-certchain.md) \*certChain | [out] Pointer to the obtained certificate chain. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**):<ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_NOT_SUPPORTED_API 801: The capability is not supported. Possible causes: 1. The hardware does not support this capability. 2. The chip does not support this capability. 3. The service feature on which this capability depends is not supported. </li> <li>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001: The algorithm mode is not supported. </li> <li>OH_HUKS_ERR_CODE_FILE_OPERATION_FAIL 12000004: The file operation failed. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006: The encryption engine fails. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The key file does not exist. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The parameter is invalid. Possible causes: 1. A mandatory parameter is left empty. 2. The parameter type is incorrect. 3. The parameter verification failed. 4. The group ID specified for accessing the group tag is invalid. </li> <li>OH_HUKS_ERR_CODE_BUSY 12000024: The resource in the provider or UKey is being used. </li> <li>OH_HUKS_ERR_CODE_NETWORK_UNAVAILABLE 12000027: The network is unavailable. Check the network connection. </li> </ul> |

### OH_Huks_AsyncAnonAttestCallback()

```c
typedef void (*OH_Huks_AsyncAnonAttestCallback)(void *outOwnedCtxData, int32_t result, const struct OH_Huks_CertChain *outBorrowedCertChain)
```

**Description**

Defines the callback function pointer for receiving the asynchronous anonymous attestation result.

<!--Device-typedef void (*OH_Huks_AsyncAnonAttestCallback)(void *outOwnedCtxData, int32_t result, const struct OH_Huks_CertChain *outBorrowedCertChain)--><!--Device-typedef void (*OH_Huks_AsyncAnonAttestCallback)(void *outOwnedCtxData, int32_t result, const struct OH_Huks_CertChain *outBorrowedCertChain)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| void \*outOwnedCtxData | [in] Pointer to the user-defined context data held by the caller. HUKS transfers the same pointer that is passed during callback registration to the callback. The data must be valid before the callback is triggered. If NULL is passed during registration, the value is also NULL. |
| int32_t result | [in] Status code of the asynchronous operation result. The value is the same as the return value description of [OH_Huks_AsyncAnonAttestKeyItem()](capi-native-huks-api-h.md#oh_huks_asyncanonattestkeyitem). |
| [const struct OH_Huks_CertChain](capi-hukstypeapi-oh-huks-certchain.md) \*outBorrowedCertChain | [in] Pointer to the certificate chain structure generated asynchronously. This structure is owned by HUKS and is valid only during callback execution. The callback must not hold, modify, or release the content to which it points. This value can be null if the attestation fails. |

### OH_Huks_AsyncAnonAttestKeyItem()

```c
struct OH_Huks_Result OH_Huks_AsyncAnonAttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, const OH_Huks_AsyncAnonAttestCallback callback, void *ctxData)
```

**Description**

Obtains the certificate chain of a key. This API asynchronously performs anonymous attestation on a specified key. This is a time-consuming API that involves network operations.

<!--Device-struct OH_Huks_Result OH_Huks_AsyncAnonAttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, const OH_Huks_AsyncAnonAttestCallback callback, void *ctxData)--><!--Device-struct OH_Huks_Result OH_Huks_AsyncAnonAttestKeyItem(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, const OH_Huks_AsyncAnonAttestCallback callback, void *ctxData)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | [in] Pointer to the target key alias. The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set for obtaining the certificate chain. The value cannot be null. |
| [const OH_Huks_AsyncAnonAttestCallback](capi-native-huks-api-h.md#oh_huks_asyncanonattestcallback) callback | [in] Callback invoked when the asynchronous operation is complete. The value cannot be null. |
| void \*ctxData | [in] Pointer to the user-defined context data held by the caller, which is passed to the callback function without change. HUKS does not parse, modify, or release this data. The data must be valid before the callback is triggered and can be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**):<ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001: This feature is not supported currently. </li> <li>OH_HUKS_ERR_CODE_FILE_OPERATION_FAIL 12000004: The file operation failed. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006: The encryption engine fails. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The key file does not exist. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The group name specified by accessing the group tag is invalid.( This error code is added in API version 23.)</li> </ul> |

### OH_Huks_InitSession()

```c
struct OH_Huks_Result OH_Huks_InitSession(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *handle, struct OH_Huks_Blob *token)
```

**Description**

Initializes a key session. This function returns a session handle(mandatory) and a challenge value(optional) This API needs to work with the [OH_Huks_UpdateSession()](capi-native-huks-api-h.md#oh_huks_updatesession) and [OH_Huks_FinishSession()](capi-native-huks-api-h.md#oh_huks_finishsession) API. If the operation fails, call [OH_Huks_AbortSession()](capi-native-huks-api-h.md#oh_huks_abortsession) to abort the session.

<!--Device-struct OH_Huks_Result OH_Huks_InitSession(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *handle, struct OH_Huks_Blob *token)--><!--Device-struct OH_Huks_Result OH_Huks_InitSession(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *handle, struct OH_Huks_Blob *token)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | [in] Pointer to the alias of the key to be operated. The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set for the initialization operation. The value cannot be null. |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*handle | [out] Pointer to the handle of the key session. This handle is required for subsequent operations of the same key, including [OH_Huks_UpdateSession()](capi-native-huks-api-h.md#oh_huks_updatesession), [OH_Huks_FinishSession()](capi-native-huks-api-h.md#oh_huks_finishsession), and [OH_Huks_AbortSession()](capi-native-huks-api-h.md#oh_huks_abortsession). The value cannot be null. |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*token | [out] Pointer to the token used for key access control. The value can be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The **keyAlias**, **paramSet**, **handle**, or **token** parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001: This feature is not supported currently. </li> <li>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002: Failed to obtain the key parameter. </li> <li>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003: The key parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006: The encryption engine fails. </li> <li>OH_HUKS_ERR_CODE_SESSION_LIMIT 12000010: Hit the session limit. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The key file does not exist. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The specified AEAD length is invalid or the group name specified by accessing the group tag is invalid.(This error code is added in API version 22.) </li> <li>OH_HUKS_ERR_CODE_EXTERNAL_MODULE 12000020: The provider or UKey internal execution fails.(This error code is added in API version 22.) </li> <li>OH_HUKS_ERR_CODE_PIN_LOCKED 12000021: The PIN is locked. (This error code is added in API version 22.) </li> <li>OH_HUKS_ERR_CODE_PIN_NO_AUTH 12000023: The PIN authentication fails.(This error code is added in API version 22.) </li> <li>OH_HUKS_ERR_CODE_BUSY 12000024: The resource in the provider or UKey is being used.(This error code is added in API version 22.) </li> </ul> |

**Reference**:

[OH_Huks_UpdateSession()](capi-native-huks-api-h.md#oh_huks_updatesession)
[OH_Huks_FinishSession()](capi-native-huks-api-h.md#oh_huks_finishsession)
[OH_Huks_AbortSession()](capi-native-huks-api-h.md#oh_huks_abortsession)


### OH_Huks_UpdateSession()

```c
struct OH_Huks_Result OH_Huks_UpdateSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *inData, struct OH_Huks_Blob *outData)
```

**Description**

Adds data by segment for the key operation, performs the related key operation, and outputs the processed data. You need to use the handle generated by [OH_Huks_InitSession()](capi-native-huks-api-h.md#oh_huks_initsession) to identify the session. After the operation is complete, you need to call [OH_Huks_FinishSession()](capi-native-huks-api-h.md#oh_huks_finishsession) to end the session. If the operation fails, call [OH_Huks_AbortSession()](capi-native-huks-api-h.md#oh_huks_abortsession) to abort the session.

<!--Device-struct OH_Huks_Result OH_Huks_UpdateSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *inData, struct OH_Huks_Blob *outData)--><!--Device-struct OH_Huks_Result OH_Huks_UpdateSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *inData, struct OH_Huks_Blob *outData)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*handle | [in] Pointer to the key session handle, which is returned by [OH_Huks_InitSession()](capi-native-huks-api-h.md#oh_huks_initsession). The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set required for the key operation. The value cannot be null. |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*inData | [in] Pointer to the data to be processed. If there is a large amount of data to be processed, you can call this function multiple times to process data by segment. The value cannot be null. |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*outData | [out] Pointer to the output data. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The **handle**, **paramSet**, **inData**, or **outData** parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001: This feature is not supported currently. </li> <li>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002: Failed to obtain the key parameter. </li> <li>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003: The key parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006: The encryption engine fails. </li> <li>OH_HUKS_ERR_CODE_KEY_AUTH_PERMANENTLY_INVALIDATED 12000007: The authentication token has expired. </li> <li>OH_HUKS_ERR_CODE_KEY_AUTH_VERIFY_FAILED 12000008: Failed to verify the authentication token. </li> <li>OH_HUKS_ERR_CODE_KEY_AUTH_TIME_OUT 12000009: The authentication token times out. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The key file or the handle does not exist. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_CREDENTIAL_NOT_EXIST 12000013: The authentication credential does not exist. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_DEVICE_PASSWORD_UNSET 12000016: No device password is set. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The group name specified by accessing the group tag is invalid.( This error code is added in API version 23.) </li> <li>OH_HUKS_ERR_CODE_EXTERNAL_MODULE 12000020: The provider or UKey internal execution fails.(This error code is added in API version 22.) </li> <li>OH_HUKS_ERR_CODE_PIN_LOCKED 12000021: The PIN is locked. (This error code is added in API version 22.) </li> <li>OH_HUKS_ERR_CODE_PIN_NO_AUTH 12000023: The PIN authentication fails.(This error code is added in API version 22.) </li> <li>OH_HUKS_ERR_CODE_BUSY 12000024: The resource in the provider or UKey is being used.(This error code is added in API version 22.) </li> </ul> |

**Reference**:

[OH_Huks_InitSession()](capi-native-huks-api-h.md#oh_huks_initsession)
[OH_Huks_FinishSession()](capi-native-huks-api-h.md#oh_huks_finishsession)
[OH_Huks_AbortSession()](capi-native-huks-api-h.md#oh_huks_abortsession)


### OH_Huks_FinishSession()

```c
struct OH_Huks_Result OH_Huks_FinishSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *inData, struct OH_Huks_Blob *outData)
```

**Description**

Finishes a key session. You need to use the handle generated by [OH_Huks_InitSession()](capi-native-huks-api-h.md#oh_huks_initsession) to identify the session. If the operation fails, call [OH_Huks_AbortSession()](capi-native-huks-api-h.md#oh_huks_abortsession) to abort the session.

<!--Device-struct OH_Huks_Result OH_Huks_FinishSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *inData, struct OH_Huks_Blob *outData)--><!--Device-struct OH_Huks_Result OH_Huks_FinishSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Blob *inData, struct OH_Huks_Blob *outData)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*handle | [in] Pointer to the key session handle, which is returned by [OH_Huks_InitSession()](capi-native-huks-api-h.md#oh_huks_initsession). The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set required for the key operation. The value cannot be null. |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*inData | [in] Pointer to the data to be passed in. The value cannot be null. |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*outData | [out] Pointer to the output data. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The **handle**, **paramSet**, **inData**, or **outData** parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED 12000001: This feature is not supported currently. </li> <li>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002: Failed to obtain the key parameter. </li> <li>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003: The key parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_CRYPTO_FAIL 12000006: The encryption engine fails. </li> <li>OH_HUKS_ERR_CODE_KEY_AUTH_PERMANENTLY_INVALIDATED 12000007: The authentication token has expired. </li> <li>OH_HUKS_ERR_CODE_KEY_AUTH_VERIFY_FAILED 12000008: Failed to verify the authentication token. </li> <li>OH_HUKS_ERR_CODE_KEY_AUTH_TIME_OUT 12000009: The authentication token times out. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The key file or the handle does not exist. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_CREDENTIAL_NOT_EXIST 12000013: The authentication credential does not exist. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_DEVICE_PASSWORD_UNSET 12000016: No device password is set. </li> <li>OH_HUKS_ERR_CODE_KEY_ALREADY_EXIST 12000017: A key with the same name already exists.(This error code is added in API version 20.) </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The group name specified by accessing the group tag is invalid.( This error code is added in API version 23.) </li> <li>OH_HUKS_ERR_CODE_EXTERNAL_MODULE 12000020: The provider or UKey internal execution fails.(This error code is added in API version 22.) </li> <li>OH_HUKS_ERR_CODE_PIN_LOCKED 12000021: The PIN is locked. (This error code is added in API version 22.) </li> <li>OH_HUKS_ERR_CODE_PIN_NO_AUTH 12000023: The PIN authentication fails.(This error code is added in API version 22.) </li> <li>OH_HUKS_ERR_CODE_BUSY 12000024: The resource in the provider or UKey is being used.(This error code is added in API version 22.) </li> </ul> |

**Reference**:

[OH_Huks_InitSession()](capi-native-huks-api-h.md#oh_huks_initsession)
[OH_Huks_UpdateSession()](capi-native-huks-api-h.md#oh_huks_updatesession)
[OH_Huks_AbortSession()](capi-native-huks-api-h.md#oh_huks_abortsession)


### OH_Huks_AbortSession()

```c
struct OH_Huks_Result OH_Huks_AbortSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet)
```

**Description**

Aborts a key session. You need to use the handle generated by [OH_Huks_InitSession()](capi-native-huks-api-h.md#oh_huks_initsession) to identify the session. If the operation of the [OH_Huks_InitSession()](capi-native-huks-api-h.md#oh_huks_initsession), [OH_Huks_UpdateSession()](capi-native-huks-api-h.md#oh_huks_updatesession), or [OH_Huks_FinishSession()](capi-native-huks-api-h.md#oh_huks_finishsession) API fails, call this API to abort the session.

<!--Device-struct OH_Huks_Result OH_Huks_AbortSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_AbortSession(const struct OH_Huks_Blob *handle, const struct OH_Huks_ParamSet *paramSet)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*handle | [in] Pointer to the key session handle, which is returned by [OH_Huks_InitSession()](capi-native-huks-api-h.md#oh_huks_initsession). The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set for aborting the key session. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The **handle** or **paramSet** parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT 12000002: Failed to obtain the key parameter. </li> <li>OH_HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT 12000003: The key parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The key file or the handle does not exist. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_CREDENTIAL_NOT_EXIST 12000013: The authentication credential does not exist. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The group name specified by accessing the group tag is invalid.( This error code is added in API version 23.) </li> <li>OH_HUKS_ERR_CODE_EXTERNAL_MODULE 12000020: The provider or UKey internal execution fails.(This error code is added in API version 22.) </li> <li>OH_HUKS_ERR_CODE_BUSY 12000024: The resource in the provider or UKey is being used.(This error code is added in API version 22.) </li> </ul> |

**Reference**:

[OH_Huks_InitSession()](capi-native-huks-api-h.md#oh_huks_initsession)
[OH_Huks_UpdateSession()](capi-native-huks-api-h.md#oh_huks_updatesession)
[OH_Huks_FinishSession()](capi-native-huks-api-h.md#oh_huks_finishsession)


### OH_Huks_ListAliases()

```c
struct OH_Huks_Result OH_Huks_ListAliases(const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_KeyAliasSet **outData)
```

**Description**

Obtains the key alias set.

<!--Device-struct OH_Huks_Result OH_Huks_ListAliases(const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_KeyAliasSet **outData)--><!--Device-struct OH_Huks_Result OH_Huks_ListAliases(const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_KeyAliasSet **outData)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to parameter set required for obtaining the key alias set. The value cannot be null. |
| [struct OH_Huks_KeyAliasSet](capi-hukstypeapi-oh-huks-keyaliasset.md) \*\*outData | [out] Double pointer to the obtained key alias set. After the key alias set is used, you need to use [OH_Huks_FreeKeyAliasSet()](capi-native-huks-param-h.md#oh_huks_freekeyaliasset) to release the memory allocated by the system. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The **paramSet** or **outData** parameter is invalid. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The group name specified by accessing the group tag is invalid.( This error code is added in API version 23.) </li> </ul> |

### OH_Huks_WrapKey()

```c
struct OH_Huks_Result OH_Huks_WrapKey(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *wrappedKey)
```

**Description**

Exports a wrapped key.

<!--Device-struct OH_Huks_Result OH_Huks_WrapKey(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *wrappedKey)--><!--Device-struct OH_Huks_Result OH_Huks_WrapKey(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *wrappedKey)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | [in] Pointer to the alias of the key to export. The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set for encrypting the exported key. The value cannot be null. |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*wrappedKey | [out] Pointer to the wrapped key to export. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_NOT_SUPPORTED_API 801: The API is not supported. </li> <li>OH_HUKS_ERR_CODE_FILE_OPERATION_FAIL 12000004: Failed to delete or write the file. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_ITEM_NOT_EXIST 12000011: The key file does not exist. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The key alias, parameter set, or wrapped key is invalid. </li> </ul> |

### OH_Huks_UnwrapKey()

```c
struct OH_Huks_Result OH_Huks_UnwrapKey(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *wrappedKey)
```

**Description**

Imports a wrapped key.

<!--Device-struct OH_Huks_Result OH_Huks_UnwrapKey(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *wrappedKey)--><!--Device-struct OH_Huks_Result OH_Huks_UnwrapKey(const struct OH_Huks_Blob *keyAlias, const struct OH_Huks_ParamSet *paramSet, struct OH_Huks_Blob *wrappedKey)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*keyAlias | [in] Pointer to the alias of the key to import. The alias must be unique in the service process. Otherwise, the key will be overwritten. The value cannot be null. |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set for encrypting the imported key. The value cannot be null. |
| [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) \*wrappedKey | [in] Pointer to the wrapped key to import. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_NOT_SUPPORTED_API 801: The API is not supported. </li> <li>OH_HUKS_ERR_CODE_FILE_OPERATION_FAIL 12000004: Failed to delete or write the file. </li> <li>OH_HUKS_ERR_CODE_COMMUNICATION_FAIL 12000005: IPC communication fails. </li> <li>OH_HUKS_ERR_CODE_INTERNAL_ERROR 12000012: The device environment or input parameters are abnormal. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_CALL_SERVICE_FAILED 12000015: Failed to connect to the user IAM. </li> <li>OH_HUKS_ERR_CODE_INVALID_ARGUMENT 12000018: The key alias, parameter set, or wrapped key is invalid. </li> </ul> |


