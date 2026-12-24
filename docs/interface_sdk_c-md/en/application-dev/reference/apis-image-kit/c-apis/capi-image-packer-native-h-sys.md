# image_packer_native.h(System API)

## Overview

The file declares the APIs for image encoding.

**Library**: libimage_packer.so

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**System API:** This is a system API.

**Related module**: [Image_NativeModule](capi-image-kit-image-nativemodule.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [Image_ErrorCode OH_PackingOptions_GetNeedsPackDfxData(OH_PackingOptions \*options, bool \*needsPackDfxData)(System API)](#oh_packingoptions_getneedspackdfxdata) | Obtains the **needsPackDfxData** parameter in the OH_PackingOptions struct.<br>**System API:** This is a system API. |
| [Image_ErrorCode OH_PackingOptions_SetNeedsPackDfxData(OH_PackingOptions \*options, bool needsPackDfxData)(System API)](#oh_packingoptions_setneedspackdfxdata) | Sets the **needsPackDfxData** parameter in the OH_PackingOptions struct.<br>**System API:** This is a system API. |
| [Image_ErrorCode OH_PackingOptions_SetC2paDataSize(OH_PackingOptions \*options, uint32_t c2paDataSize)(System API)](#oh_packingoptions_setc2padatasize) | Sets the C2PA data size in the OH_PackingOptions structure to reserve the C2PA data space in the encoded streams.<br>**System API:** This is a system API. |
| [Image_ErrorCode OH_PackingOptions_GetC2paDataSize(const OH_PackingOptions \*options, uint32_t \*c2paDataSize)(System API)](#oh_packingoptions_getc2padatasize) | Obtains the C2PA data size in the OH_PackingOptions structure, in bytes.<br>**System API:** This is a system API. |

## Function description

### OH_PackingOptions_GetNeedsPackDfxData()

```c
Image_ErrorCode OH_PackingOptions_GetNeedsPackDfxData(OH_PackingOptions *options, bool *needsPackDfxData)
```

**Description**

Obtains the **needsPackDfxData** parameter in the OH_PackingOptions struct.

<!--Device-Image_ErrorCode OH_PackingOptions_GetNeedsPackDfxData(OH_PackingOptions *options, bool *needsPackDfxData)--><!--Device-Image_ErrorCode OH_PackingOptions_GetNeedsPackDfxData(OH_PackingOptions *options, bool *needsPackDfxData)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Pointer to an OH_PackingOptions struct. |
| bool \*needsPackDfxData | Whether to encode image DFX data. The values include **true** (yes) and **false** (no). |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[IMAGE_PACKER_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) options or needsPackDfxData is nullptr.</li> </ul> |

### OH_PackingOptions_SetNeedsPackDfxData()

```c
Image_ErrorCode OH_PackingOptions_SetNeedsPackDfxData(OH_PackingOptions *options, bool needsPackDfxData)
```

**Description**

Sets the **needsPackDfxData** parameter in the OH_PackingOptions struct.

<!--Device-Image_ErrorCode OH_PackingOptions_SetNeedsPackDfxData(OH_PackingOptions *options, bool needsPackDfxData)--><!--Device-Image_ErrorCode OH_PackingOptions_SetNeedsPackDfxData(OH_PackingOptions *options, bool needsPackDfxData)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Pointer to an OH_PackingOptions struct. |
| bool needsPackDfxData | Whether to encode image DFX data. The values include **true** (yes) and **false** (no). |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[IMAGE_PACKER_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr.</li> </ul> |

### OH_PackingOptions_SetC2paDataSize()

```c
Image_ErrorCode OH_PackingOptions_SetC2paDataSize(OH_PackingOptions *options, uint32_t c2paDataSize)
```

**Description**

Sets the C2PA data size in the OH_PackingOptions structure to reserve the C2PA data space in the encoded streams.

<!--Device-Image_ErrorCode OH_PackingOptions_SetC2paDataSize(OH_PackingOptions *options, uint32_t c2paDataSize)--><!--Device-Image_ErrorCode OH_PackingOptions_SetC2paDataSize(OH_PackingOptions *options, uint32_t c2paDataSize)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | [in] Pointer to the OH_PackingOptions structure, which cannot be null. |
| uint32_t c2paDataSize | [in] Size of the reserved space for C2PA data. The maximum value is 4, 194, and 304. The unit is byte. The default value is 0, indicating that no C2PA data space is reserved. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>Image_SUCCESS is returned if the operation is successful. </li> <li>If a non-system application calls this system API, 202 is returned. </li> Returns <li>[IMAGE_PACKER_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) if options is NULL. </li> </ul> |

### OH_PackingOptions_GetC2paDataSize()

```c
Image_ErrorCode OH_PackingOptions_GetC2paDataSize(const OH_PackingOptions *options, uint32_t *c2paDataSize)
```

**Description**

Obtains the C2PA data size in the OH_PackingOptions structure, in bytes.

<!--Device-Image_ErrorCode OH_PackingOptions_GetC2paDataSize(const OH_PackingOptions *options, uint32_t *c2paDataSize)--><!--Device-Image_ErrorCode OH_PackingOptions_GetC2paDataSize(const OH_PackingOptions *options, uint32_t *c2paDataSize)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | [in] Pointer to the OH_PackingOptions structure, which cannot be null. |
| uint32_t \*c2paDataSize | [out] Pointer to the size of the obtained C2PA data. The value cannot be null. If the function fails, the value of c2paDataSize remains unchanged. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>Image_SUCCESS is returned if the operation is successful. </li> <li>If a non-system application calls this system API, 202 is returned. </li> Returns <li>[IMAGE_PACKER_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) if options or c2paDataSize is NULL. </li> </ul> |


