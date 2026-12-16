# native_huks_param.h

## Overview

Provides APIs for constructing, using, and destroying a parameter set.

**File to Include**: <huks/native_huks_param.h>

**Library**: libhuks_ndk.z.so

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Related module**: [HuksParamSetApi](capi-universal-keystore-kit-huksparamsetapi.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [struct OH_Huks_Result OH_Huks_InitParamSet(struct OH_Huks_ParamSet \*\*paramSet)](#oh_huks_initparamset) | Initializes a parameter set and allocates the default available memory space. The initialized parameter set needs to be released by using [OH_Huks_FreeParamSet()](capi-native-huks-param-h.md#oh_huks_freeparamset). To add parameters to a parameter set, you need to use [OH_Huks_AddParams()](capi-native-huks-param-h.md#oh_huks_addparams) to add parameters and use [OH_Huks_BuildParamSet()](capi-native-huks-param-h.md#oh_huks_buildparamset) to construct the parameter set. |
| [struct OH_Huks_Result OH_Huks_AddParams(struct OH_Huks_ParamSet \*paramSet, const struct OH_Huks_Param \*params, uint32_t paramCnt)](#oh_huks_addparams) | Adds parameters to a parameter set. After the parameters are added, use [OH_Huks_BuildParamSet()](capi-native-huks-param-h.md#oh_huks_buildparamset) to construct a parameter set. |
| [struct OH_Huks_Result OH_Huks_BuildParamSet(struct OH_Huks_ParamSet \*\*paramSet)](#oh_huks_buildparamset) | Constructs a parameter set. After [OH_Huks_InitParamSet()](capi-native-huks-param-h.md#oh_huks_initparamset) is called to initialize the parameter set and [OH_Huks_AddParams()](capi-native-huks-param-h.md#oh_huks_addparams) is called to add parameters, serialize the parameter set and copy the data of the BLOB type to the adjacent memory area at the end of the **paramSet** structure. |
| [void OH_Huks_FreeParamSet(struct OH_Huks_ParamSet \*\*paramSet)](#oh_huks_freeparamset) | Frees a parameter set. This function frees the memory allocated by [OH_Huks_InitParamSet()](capi-native-huks-param-h.md#oh_huks_initparamset). |
| [struct OH_Huks_Result OH_Huks_CopyParamSet(const struct OH_Huks_ParamSet \*fromParamSet, uint32_t fromParamSetSize, struct OH_Huks_ParamSet \*\*paramSet)](#oh_huks_copyparamset) | Copies a parameter set (deep copy). |
| [struct OH_Huks_Result OH_Huks_GetParam(const struct OH_Huks_ParamSet \*paramSet, uint32_t tag, struct OH_Huks_Param \*\*param)](#oh_huks_getparam) | Obtains a parameter from a parameter set. |
| [struct OH_Huks_Result OH_Huks_FreshParamSet(struct OH_Huks_ParamSet \*paramSet, bool isCopy)](#oh_huks_freshparamset) | Refreshes data of the [OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) type in a parameter set. |
| [struct OH_Huks_Result OH_Huks_IsParamSetTagValid(const struct OH_Huks_ParamSet \*paramSet)](#oh_huks_isparamsettagvalid) | Checks whether the tags in a parameter set are valid and unique. |
| [struct OH_Huks_Result OH_Huks_IsParamSetValid(const struct OH_Huks_ParamSet \*paramSet, uint32_t size)](#oh_huks_isparamsetvalid) | Checks whether a parameter set is of the valid size. |
| [struct OH_Huks_Result OH_Huks_CheckParamMatch(const struct OH_Huks_Param \*baseParam, const struct OH_Huks_Param \*param)](#oh_huks_checkparammatch) | Checks whether two parameters are the same. |
| [void OH_Huks_FreeKeyAliasSet(struct OH_Huks_KeyAliasSet \*keyAliasSet)](#oh_huks_freekeyaliasset) | Destroy a key alias set. |

## Function description

### OH_Huks_InitParamSet()

```c
struct OH_Huks_Result OH_Huks_InitParamSet(struct OH_Huks_ParamSet **paramSet)
```

**Description**

Initializes a parameter set and allocates the default available memory space. The initialized parameter set needs to be released by using [OH_Huks_FreeParamSet()](capi-native-huks-param-h.md#oh_huks_freeparamset). To add parameters to a parameter set, you need to use [OH_Huks_AddParams()](capi-native-huks-param-h.md#oh_huks_addparams) to add parameters and use [OH_Huks_BuildParamSet()](capi-native-huks-param-h.md#oh_huks_buildparamset) to construct the parameter set.

<!--Device-struct OH_Huks_Result OH_Huks_InitParamSet(struct OH_Huks_ParamSet **paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_InitParamSet(struct OH_Huks_ParamSet **paramSet)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*\*paramSet | [out] Pointer to the parameter set to initialize. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Initialization successful. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: Invalid **paramSet**. </li> </ul> |

### OH_Huks_AddParams()

```c
struct OH_Huks_Result OH_Huks_AddParams(struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Param *params, uint32_t paramCnt)
```

**Description**

Adds parameters to a parameter set. After the parameters are added, use [OH_Huks_BuildParamSet()](capi-native-huks-param-h.md#oh_huks_buildparamset) to construct a parameter set.

<!--Device-struct OH_Huks_Result OH_Huks_AddParams(struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Param *params, uint32_t paramCnt)--><!--Device-struct OH_Huks_Result OH_Huks_AddParams(struct OH_Huks_ParamSet *paramSet, const struct OH_Huks_Param *params, uint32_t paramCnt)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in,out] Pointer to the parameter set to which parameters are to be added. The parameter set must be initialized using [OH_Huks_InitParamSet()](capi-native-huks-param-h.md#oh_huks_initparamset). The value cannot be null. |
| [const struct OH_Huks_Param](capi-hukstypeapi-oh-huks-param.md) \*params | [in] Pointer to the array of parameters to add. The value cannot be null. |
| uint32_t paramCnt | [in] Number of parameters to add. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: **params** is null or **paramSet** is invalid. </li> </ul> |

### OH_Huks_BuildParamSet()

```c
struct OH_Huks_Result OH_Huks_BuildParamSet(struct OH_Huks_ParamSet **paramSet)
```

**Description**

Constructs a parameter set. After [OH_Huks_InitParamSet()](capi-native-huks-param-h.md#oh_huks_initparamset) is called to initialize the parameter set and [OH_Huks_AddParams()](capi-native-huks-param-h.md#oh_huks_addparams) is called to add parameters, serialize the parameter set and copy the data of the BLOB type to the adjacent memory area at the end of the **paramSet** structure.

<!--Device-struct OH_Huks_Result OH_Huks_BuildParamSet(struct OH_Huks_ParamSet **paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_BuildParamSet(struct OH_Huks_ParamSet **paramSet)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*\*paramSet | [in,out] Double pointer to the parameter set to construct. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: Invalid **paramSet**. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> </ul> |

### OH_Huks_FreeParamSet()

```c
void OH_Huks_FreeParamSet(struct OH_Huks_ParamSet **paramSet)
```

**Description**

Frees a parameter set. This function frees the memory allocated by [OH_Huks_InitParamSet()](capi-native-huks-param-h.md#oh_huks_initparamset).

<!--Device-void OH_Huks_FreeParamSet(struct OH_Huks_ParamSet **paramSet)--><!--Device-void OH_Huks_FreeParamSet(struct OH_Huks_ParamSet **paramSet)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*\*paramSet | [in,out] Pointer to the parameter set to free. If this parameter is null, no operation is performed. |

### OH_Huks_CopyParamSet()

```c
struct OH_Huks_Result OH_Huks_CopyParamSet(const struct OH_Huks_ParamSet *fromParamSet, uint32_t fromParamSetSize, struct OH_Huks_ParamSet **paramSet)
```

**Description**

Copies a parameter set (deep copy).

<!--Device-struct OH_Huks_Result OH_Huks_CopyParamSet(const struct OH_Huks_ParamSet *fromParamSet, uint32_t fromParamSetSize, struct OH_Huks_ParamSet **paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_CopyParamSet(const struct OH_Huks_ParamSet *fromParamSet, uint32_t fromParamSetSize, struct OH_Huks_ParamSet **paramSet)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*fromParamSet | [in] Pointer to the parameter set to copy. The value cannot be null. |
| uint32_t fromParamSetSize | [in] Size of the memory occupied by the parameter set to copy, in bytes. |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*\*paramSet | [out] Double pointer to the new parameter set generated. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: **fromParamSet**, **fromParamSetSize**, or **paramSet** is invalid. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> </ul> |

### OH_Huks_GetParam()

```c
struct OH_Huks_Result OH_Huks_GetParam(const struct OH_Huks_ParamSet *paramSet, uint32_t tag, struct OH_Huks_Param **param)
```

**Description**

Obtains a parameter from a parameter set.

<!--Device-struct OH_Huks_Result OH_Huks_GetParam(const struct OH_Huks_ParamSet *paramSet, uint32_t tag, struct OH_Huks_Param **param)--><!--Device-struct OH_Huks_Result OH_Huks_GetParam(const struct OH_Huks_ParamSet *paramSet, uint32_t tag, struct OH_Huks_Param **param)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set. The value cannot be null. |
| uint32_t tag | [in] Tag value of the parameter to be obtained. |
| [struct OH_Huks_Param](capi-hukstypeapi-oh-huks-param.md) \*\*param | [out] Double pointer to the obtained parameter. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: The **paramSet** or **param** parameter is invalid, or the **param** parameter is not in the **paramSet**. </li> </ul> |

### OH_Huks_FreshParamSet()

```c
struct OH_Huks_Result OH_Huks_FreshParamSet(struct OH_Huks_ParamSet *paramSet, bool isCopy)
```

**Description**

Refreshes data of the [OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) type in a parameter set.

<!--Device-struct OH_Huks_Result OH_Huks_FreshParamSet(struct OH_Huks_ParamSet *paramSet, bool isCopy)--><!--Device-struct OH_Huks_Result OH_Huks_FreshParamSet(struct OH_Huks_ParamSet *paramSet, bool isCopy)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in,out] Pointer to the parameter set. The value cannot be null. |
| bool isCopy | [in] If the value is **true**, the address of the [OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) data is refreshed and copied to the parameter set. If the value is **false**, only the address of the [OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) data is refreshed. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: Operation successful. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: Invalid **paramSet**. </li> <li>OH_HUKS_ERR_CODE_INSUFFICIENT_MEMORY 12000014: Insufficient memory. </li> </ul> |

### OH_Huks_IsParamSetTagValid()

```c
struct OH_Huks_Result OH_Huks_IsParamSetTagValid(const struct OH_Huks_ParamSet *paramSet)
```

**Description**

Checks whether the tags in a parameter set are valid and unique.

<!--Device-struct OH_Huks_Result OH_Huks_IsParamSetTagValid(const struct OH_Huks_ParamSet *paramSet)--><!--Device-struct OH_Huks_Result OH_Huks_IsParamSetTagValid(const struct OH_Huks_ParamSet *paramSet)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: All tags in **paramSet** are valid. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: **paramSet** is invalid, or the parameter set contains invalid, duplicate, or incorrect tags. </li> </ul> |

### OH_Huks_IsParamSetValid()

```c
struct OH_Huks_Result OH_Huks_IsParamSetValid(const struct OH_Huks_ParamSet *paramSet, uint32_t size)
```

**Description**

Checks whether a parameter set is of the valid size.

<!--Device-struct OH_Huks_Result OH_Huks_IsParamSetValid(const struct OH_Huks_ParamSet *paramSet, uint32_t size)--><!--Device-struct OH_Huks_Result OH_Huks_IsParamSetValid(const struct OH_Huks_ParamSet *paramSet, uint32_t size)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md) \*paramSet | [in] Pointer to the parameter set. The value cannot be null. |
| uint32_t size | [in] Memory size occupied by the parameter set, in bytes. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: The size of the parameter set is valid. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: Invalid **paramSet**. </li> </ul> |

### OH_Huks_CheckParamMatch()

```c
struct OH_Huks_Result OH_Huks_CheckParamMatch(const struct OH_Huks_Param *baseParam, const struct OH_Huks_Param *param)
```

**Description**

Checks whether two parameters are the same.

<!--Device-struct OH_Huks_Result OH_Huks_CheckParamMatch(const struct OH_Huks_Param *baseParam, const struct OH_Huks_Param *param)--><!--Device-struct OH_Huks_Result OH_Huks_CheckParamMatch(const struct OH_Huks_Param *baseParam, const struct OH_Huks_Param *param)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Huks_Param](capi-hukstypeapi-oh-huks-param.md) \*baseParam | [in] Pointer to the first parameter to compare. The value cannot be null. |
| [const struct OH_Huks_Param](capi-hukstypeapi-oh-huks-param.md) \*param | [in] Pointer to the second parameter to compare. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md) | Possible error codes (**errorCode**): <ul> <li>OH_HUKS_SUCCESS 0: The two parameters to be compared are the same. </li> <li>OH_HUKS_ERR_CODE_ILLEGAL_ARGUMENT 401: One of the parameters is invalid, the parameters do not match, or there is an invalid tag in the parameters. </li> </ul> |

### OH_Huks_FreeKeyAliasSet()

```c
void OH_Huks_FreeKeyAliasSet(struct OH_Huks_KeyAliasSet *keyAliasSet)
```

**Description**

Destroy a key alias set.

<!--Device-void OH_Huks_FreeKeyAliasSet(struct OH_Huks_KeyAliasSet *keyAliasSet)--><!--Device-void OH_Huks_FreeKeyAliasSet(struct OH_Huks_KeyAliasSet *keyAliasSet)-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct OH_Huks_KeyAliasSet](capi-hukstypeapi-oh-huks-keyaliasset.md) \*keyAliasSet | [in] Pointer to the key alias set to be destroyed. If this parameter is null, no operation is performed. |


