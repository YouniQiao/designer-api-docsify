# image_packer_native.h

## Overview

The file declares the APIs for image encoding.

**Library**: libimage_packer.so

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Related module**: [Image_NativeModule](capi-image-kit-image-nativemodule.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) | - | The struct describes the image packer, which is used to perform operations related to an image packer. |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) | - | OH_PackingOptions is an image encoding option struct encapsulated at the native layer. It cannot be manipulated directly; instead, functions shall be called to create and release the struct, and operate on its specific fields. |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) | OH_PackingOptionsForSequence | OH_PackingOptionsForSequence is an image sequence encoding option struct encapsulated at the native layer. It cannot be manipulated directly; instead, functions shall be called to create and release the struct, and operate on its specific fields. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [IMAGE_PACKER_DYNAMIC_RANGE](#image_packer_dynamic_range) | IMAGE_PACKER_DYNAMIC_RANGE | Enumerates the dynamic range for encoding. |

### Functions

| Name | Description |
| -- | -- |
| [Image_ErrorCode OH_PackingOptions_Create(OH_PackingOptions \*\*options)](#oh_packingoptions_create) | Creates the pointer to an OH_PackingOptions struct. |
| [Image_ErrorCode OH_PackingOptions_GetMimeType(OH_PackingOptions \*options, Image_MimeType \*format)](#oh_packingoptions_getmimetype) | Gets the MIME type in the encoding parameter. The format.data obtained through this interface does not contain the character string terminator '\ 0'. Exercise caution when running this command. <br>Restriction: Both options and format cannot be null pointers. If the value of format->size is not 0, the value of format->size must be greater than or equal to the length of the current MIME type. When the interface returns a failure, format.data should not be read. <br>Resource management: After the interface is successfully executed, the format.data is allocated by the interface. After the interface is used, the caller should use free() to release the format.data. The format.data returned by this interface does not end with the character string terminator '\ 0'. To process the character string as a C character string, you are advised to use [OH_PackingOptions_GetMimeTypeWithNull()](capi-image-packer-native-h.md#oh_packingoptions_getmimetypewithnull). |
| [Image_ErrorCode OH_PackingOptions_GetMimeTypeWithNull(OH_PackingOptions \*options, Image_MimeType \*format)](#oh_packingoptions_getmimetypewithnull) | Obtains the MIME type in the packing options. The output **format.data** ends with the string terminator **\0**. |
| [Image_ErrorCode OH_PackingOptions_SetMimeType(OH_PackingOptions \*options, Image_MimeType \*format)](#oh_packingoptions_setmimetype) | Sets the MIME type. <br>Application scenario: This parameter is used to set the target encoding format of OH_PackingOptions. Before using OH_PackingOptions to encode ImageSource, PixelMap, or Picture, you must call this interface to set the MIME type. If the MIME type is not set, the encoding interface returns a parameter error. <br>The options, format, and format->data cannot be null pointers, and format->size must be greater than 0. The MIME type required for subsequent encoding should be set. For API 20 or later, you can query the image formats supported by encoding by calling [OH_ImagePackerNative_GetSupportedFormats()](capi-image-packer-native-h.md#oh_imagepackernative_getsupportedformats). <br>Resource management: The interface copies the input MIME data and does not hold the format->data pointer transferred by the invoker. After the interface is returned, the invoker still needs to manage the life cycle of the format. |
| [Image_ErrorCode OH_PackingOptions_GetQuality(OH_PackingOptions \*options, uint32_t \*quality)](#oh_packingoptions_getquality) | Obtains the encoding quality. |
| [Image_ErrorCode OH_PackingOptions_SetQuality(OH_PackingOptions \*options, uint32_t quality)](#oh_packingoptions_setquality) | Sets the encoding quality. |
| [Image_ErrorCode OH_PackingOptions_GetNeedsPackProperties(OH_PackingOptions \*options, bool \*needsPackProperties)](#oh_packingoptions_getneedspackproperties) | Obtains the **needsPackProperties** parameter in the OH_PackingOptions struct. |
| [Image_ErrorCode OH_PackingOptions_SetNeedsPackProperties(OH_PackingOptions \*options, bool needsPackProperties)](#oh_packingoptions_setneedspackproperties) | Sets the **needsPackProperties** parameter in the OH_PackingOptions struct. |
| [Image_ErrorCode OH_PackingOptions_GetDesiredDynamicRange(OH_PackingOptions \*options, int32_t\* desiredDynamicRange)](#oh_packingoptions_getdesireddynamicrange) | Obtains the desired dynamic range during encoding. |
| [Image_ErrorCode OH_PackingOptions_SetDesiredDynamicRange(OH_PackingOptions \*options, int32_t desiredDynamicRange)](#oh_packingoptions_setdesireddynamicrange) | Sets the desired dynamic range during encoding. |
| [Image_ErrorCode OH_PackingOptions_Release(OH_PackingOptions \*options)](#oh_packingoptions_release) | Releases the pointer to an OH_PackingOptions struct. |
| [Image_ErrorCode OH_PackingOptionsForSequence_Create(OH_PackingOptionsForSequence \*\*options)](#oh_packingoptionsforsequence_create) | Creates the pointer to an OH_PackingOptionsForSequence struct. |
| [Image_ErrorCode OH_PackingOptionsForSequence_SetFrameCount(OH_PackingOptionsForSequence \*options, uint32_t frameCount)](#oh_packingoptionsforsequence_setframecount) | Sets the number of frames for image sequence encoding. |
| [Image_ErrorCode OH_PackingOptionsForSequence_GetFrameCount(OH_PackingOptionsForSequence \*options, uint32_t \*frameCount)](#oh_packingoptionsforsequence_getframecount) | Obtains the number of frames for image sequence encoding. |
| [Image_ErrorCode OH_PackingOptionsForSequence_SetDelayTimeList(OH_PackingOptionsForSequence \*options, int32_t \*delayTimeList, size_t delayTimeListLength)](#oh_packingoptionsforsequence_setdelaytimelist) | Sets the delay time array for image sequence encoding. |
| [Image_ErrorCode OH_PackingOptionsForSequence_GetDelayTimeList(OH_PackingOptionsForSequence \*options, int32_t \*delayTimeList, size_t delayTimeListLength)](#oh_packingoptionsforsequence_getdelaytimelist) | Obtains the delay time array for image sequence encoding. |
| [Image_ErrorCode OH_PackingOptionsForSequence_SetDisposalTypes(OH_PackingOptionsForSequence \*options, uint32_t \*disposalTypes, size_t disposalTypesLength)](#oh_packingoptionsforsequence_setdisposaltypes) | Sets the disposal type array for image sequence encoding. |
| [Image_ErrorCode OH_PackingOptionsForSequence_GetDisposalTypes(OH_PackingOptionsForSequence \*options, uint32_t \*disposalTypes, size_t disposalTypesLength)](#oh_packingoptionsforsequence_getdisposaltypes) | Obtains the disposal type array for image sequence encoding. |
| [Image_ErrorCode OH_PackingOptionsForSequence_SetLoopCount(OH_PackingOptionsForSequence \*options, uint32_t loopCount)](#oh_packingoptionsforsequence_setloopcount) | Sets the number of loops for image sequence encoding. The value range is [0, 65535], where **0** means an infinite loop. If this field is not carried, loop playback is not performed. |
| [Image_ErrorCode OH_PackingOptionsForSequence_GetLoopCount(OH_PackingOptionsForSequence \*options, uint32_t \*loopCount)](#oh_packingoptionsforsequence_getloopcount) | Obtains the number of loops for image sequence encoding. |
| [Image_ErrorCode OH_PackingOptionsForSequence_Release(OH_PackingOptionsForSequence \*options)](#oh_packingoptionsforsequence_release) | Releases the pointer to an OH_PackingOptionsForSequence struct. |
| [Image_ErrorCode OH_ImagePackerNative_Create(OH_ImagePackerNative \*\*imagePacker)](#oh_imagepackernative_create) | Creates the pointer to an OH_ImagePackerNative struct. |
| [Image_ErrorCode OH_ImagePackerNative_PackToDataFromImageSource(OH_ImagePackerNative \*imagePacker, OH_PackingOptions \*options, OH_ImageSourceNative \*imageSource, uint8_t \*outData, size_t \*size)](#oh_imagepackernative_packtodatafromimagesource) |  |
| [Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmap(OH_ImagePackerNative \*imagePacker, OH_PackingOptions \*options, OH_PixelmapNative \*pixelmap, uint8_t \*outData, size_t \*size)](#oh_imagepackernative_packtodatafrompixelmap) | Encodes the PixelMap to data in the specified format. <br>Application scenario: This method is applicable to encoding the decoded, edited, drawn, or algorithm-processed PixelMap into memory data in JPEG, PNG, or WebP format for uploading, caching, or writing files. <br>The imagePacker, options, pixelmap, outData, and size cannot be null pointers. Before invoking, *size must be set to the capacity of outData. When the interface returns a failure, the content in outData or the size output value should not be used. <br>Resource management: The outData is applied for and released by the invoking party. Before calling, *size should be set to the size of the outData writable buffer. After the interface is called successfully, *size is updated to the length of the actually written encoded data. The life cycles of imagePacker, options, and pixelmap are still managed by the caller. This API does not release these objects. |
| [Image_ErrorCode OH_ImagePackerNative_PackToDataFromPicture(OH_ImagePackerNative \*imagePacker, OH_PackingOptions \*options, OH_PictureNative \*picture, uint8_t \*outData, size_t \*size)](#oh_imagepackernative_packtodatafrompicture) | Encodes a picture into data in a specified format. <br>The imagePacker, options, picture, outData, and size cannot be null pointers. Before calling, *size should be set to the capacity of outData. When the interface returns a failure, the content in outData or the size output value should not be used. <br>Resource management: The outData is applied for and released by the invoking party. Before calling, *size should be set to the size of the outData writable buffer. After the interface is called successfully, *size is updated to the length of the actually written encoded data. The life cycles of imagePacker, options, and picture are still managed by the caller. This API does not release these objects. |
| [Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmapSequence(OH_ImagePackerNative \*imagePacker, OH_PackingOptionsForSequence \*options, OH_PixelmapNative \*\*pixelmapSequence, size_t sequenceLength, uint8_t \*outData, size_t \*outDataSize)](#oh_imagepackernative_packtodatafrompixelmapsequence) | Encodes a PixelMap sequence into data. <br>Application scenario: This scenario is applicable to encoding multiple frames of PixelMap into GIF animation. Before encoding, you need to set parameters such as the number of frames, delay time, and number of cycles by calling [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md). <br>Restriction: When an interface returns a failure, the content in outData or outDataSize should not be used. <br>Resource management: The outData is applied for and released by the invoking party. The life cycle of the PixelMap objects in imagePacker, options, and pixelmapSequence is still managed by the caller. This API does not release these objects. |
| [Image_ErrorCode OH_ImagePackerNative_PackToFileFromImageSource(OH_ImagePackerNative \*imagePacker, OH_PackingOptions \*options, OH_ImageSourceNative \*imageSource, int32_t fd)](#oh_imagepackernative_packtofilefromimagesource) |  |
| [Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmap(OH_ImagePackerNative \*imagePacker, OH_PackingOptions \*options, OH_PixelmapNative \*pixelmap, int32_t fd)](#oh_imagepackernative_packtofilefrompixelmap) | Encode a PixelMap into a file. <br>Application scenario: This scenario is applicable to saving the processed PixelMap as a file. Compared with [OH_ImagePackerNative_PackToDataFromPixelmap()](capi-image-packer-native-h.md#oh_imagepackernative_packtodatafrompixelmap), this interface does not require the caller to allocate the output data buffer in advance. <br>Restrictions: The imagePacker, options, and pixelmap cannot be null pointers. The fd must be a writable file descriptor. <br>Resource management: The fd must be a writable file descriptor. The caller is responsible for opening and closing the file descriptor. The interface does not release imagePacker, options, or pixelmap. |
| [Image_ErrorCode OH_ImagePackerNative_PackToFileFromPicture(OH_ImagePackerNative \*imagePacker, OH_PackingOptions \*options, OH_PictureNative \*picture, int32_t fd)](#oh_imagepackernative_packtofilefrompicture) |  |
| [Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmapSequence(OH_ImagePackerNative \*imagePacker, OH_PackingOptionsForSequence \*options, OH_PixelmapNative \*\*pixelmapSequence, size_t sequenceLength, int32_t fd)](#oh_imagepackernative_packtofilefrompixelmapsequence) | Encodes a PixelMap sequence into a file. <br> usage restriction: When an interface returns a failure message, the content in the target file cannot be used. <br>Resource management: The caller is responsible for enabling and disabling the FD. The interface does not release the PixelMap object in imagePacker, options, or pixelmapSequence. |
| [Image_ErrorCode OH_ImagePackerNative_Release(OH_ImagePackerNative \*imagePacker)](#oh_imagepackernative_release) | Releases the pointer to an OH_ImagePackerNative struct. |
| [Image_ErrorCode OH_ImagePackerNative_GetSupportedFormats(Image_MimeType\*\* supportedFormats, size_t\* length)](#oh_imagepackernative_getsupportedformats) | Obtains the supported image formats that can be encoded. |

## Enum type description

### IMAGE_PACKER_DYNAMIC_RANGE

```c
enum IMAGE_PACKER_DYNAMIC_RANGE
```

**Description**

Enumerates the dynamic range for encoding.

<!--Device-enum IMAGE_PACKER_DYNAMIC_RANGE--><!--Device-enum IMAGE_PACKER_DYNAMIC_RANGE-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

| Enum item | Description |
| -- | -- |
| IMAGE_PACKER_DYNAMIC_RANGE_AUTO = 0 | Packing according to the content of the image.<br><!--Device-IMAGE_PACKER_DYNAMIC_RANGE_AUTO = 0--><!--Device-IMAGE_PACKER_DYNAMIC_RANGE_AUTO = 0-End--> |
| IMAGE_PACKER_DYNAMIC_RANGE_SDR = 1 | Packing to standard dynamic range.<br><!--Device-IMAGE_PACKER_DYNAMIC_RANGE_SDR = 1--><!--Device-IMAGE_PACKER_DYNAMIC_RANGE_SDR = 1-End--> |


## Function description

### OH_PackingOptions_Create()

```c
Image_ErrorCode OH_PackingOptions_Create(OH_PackingOptions **options)
```

**Description**

Creates the pointer to an OH_PackingOptions struct.

<!--Device-Image_ErrorCode OH_PackingOptions_Create(OH_PackingOptions **options)--><!--Device-Image_ErrorCode OH_PackingOptions_Create(OH_PackingOptions **options)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Resource release**: [OH_PackingOptions_Release()](#oh_packingoptions_release)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*\*options | Double pointer to the OH_PackingOptions struct created. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful.</li> <li>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr.</li> </ul> |

### OH_PackingOptions_GetMimeType()

```c
Image_ErrorCode OH_PackingOptions_GetMimeType(OH_PackingOptions *options, Image_MimeType *format)
```

**Description**

Gets the MIME type in the encoding parameter. The format.data obtained through this interface does not contain the character string terminator '\ 0'. Exercise caution when running this command. <br>Restriction: Both options and format cannot be null pointers. If the value of format->size is not 0, the value of format->size must be greater than or equal to the length of the current MIME type. When the interface returns a failure, format.data should not be read. <br>Resource management: After the interface is successfully executed, the format.data is allocated by the interface. After the interface is used, the caller should use free() to release the format.data. The format.data returned by this interface does not end with the character string terminator '\ 0'. To process the character string as a C character string, you are advised to use [OH_PackingOptions_GetMimeTypeWithNull()](capi-image-packer-native-h.md#oh_packingoptions_getmimetypewithnull).

<!--Device-Image_ErrorCode OH_PackingOptions_GetMimeType(OH_PackingOptions *options, Image_MimeType *format)--><!--Device-Image_ErrorCode OH_PackingOptions_GetMimeType(OH_PackingOptions *options, Image_MimeType *format)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Pointer to OH_PackingOptions to be operated. |
| [Image_MimeType](capi-image-nativemodule-image-string.md) \*format | Image format. The format does not need to be manually initialized. The system allocates memory, but the memory must be released after use. <br>The format.data obtained through this interface does not contain the character string terminator '\ 0'. Check whether the actual data length exceeds the length of the applied buffer. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) Execution succeeded. </li> <li>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) The parameter is incorrect. </li> <li>[IMAGE_ALLOC_FAILED](capi-image-common-h.md#image_errorcode) Memory allocation failed. </li> <li>[IMAGE_COPY_FAILED](capi-image-common-h.md#image_errorcode) Memory copy failed. </li> </ul> |

### OH_PackingOptions_GetMimeTypeWithNull()

```c
Image_ErrorCode OH_PackingOptions_GetMimeTypeWithNull(OH_PackingOptions *options, Image_MimeType *format)
```

**Description**

Obtains the MIME type in the packing options. The output **format.data** ends with the string terminator **\0**.

<!--Device-Image_ErrorCode OH_PackingOptions_GetMimeTypeWithNull(OH_PackingOptions *options, Image_MimeType *format)--><!--Device-Image_ErrorCode OH_PackingOptions_GetMimeTypeWithNull(OH_PackingOptions *options, Image_MimeType *format)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 19

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Pointer to an OH_PackingOptions struct. |
| [Image_MimeType](capi-image-nativemodule-image-string.md) \*format | Pointer to the MIME type. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_PACKER_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) if options or format is nullptr. |

### OH_PackingOptions_SetMimeType()

```c
Image_ErrorCode OH_PackingOptions_SetMimeType(OH_PackingOptions *options, Image_MimeType *format)
```

**Description**

Sets the MIME type. <br>Application scenario: This parameter is used to set the target encoding format of OH_PackingOptions. Before using OH_PackingOptions to encode ImageSource, PixelMap, or Picture, you must call this interface to set the MIME type. If the MIME type is not set, the encoding interface returns a parameter error. <br>The options, format, and format->data cannot be null pointers, and format->size must be greater than 0. The MIME type required for subsequent encoding should be set. For API 20 or later, you can query the image formats supported by encoding by calling [OH_ImagePackerNative_GetSupportedFormats()](capi-image-packer-native-h.md#oh_imagepackernative_getsupportedformats). <br>Resource management: The interface copies the input MIME data and does not hold the format->data pointer transferred by the invoker. After the interface is returned, the invoker still needs to manage the life cycle of the format.

<!--Device-Image_ErrorCode OH_PackingOptions_SetMimeType(OH_PackingOptions *options, Image_MimeType *format)--><!--Device-Image_ErrorCode OH_PackingOptions_SetMimeType(OH_PackingOptions *options, Image_MimeType *format)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Pointer to OH_PackingOptions to be operated. |
| [Image_MimeType](capi-image-nativemodule-image-string.md) \*format |  |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) Execution succeeded. </li> <li>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) The parameter is incorrect. </li> <li>[IMAGE_ALLOC_FAILED](capi-image-common-h.md#image_errorcode) Memory allocation failed. </li> <li>[IMAGE_COPY_FAILED](capi-image-common-h.md#image_errorcode) Memory copy failed. </li> </ul> |

### OH_PackingOptions_GetQuality()

```c
Image_ErrorCode OH_PackingOptions_GetQuality(OH_PackingOptions *options, uint32_t *quality)
```

**Description**

Obtains the encoding quality.

<!--Device-Image_ErrorCode OH_PackingOptions_GetQuality(OH_PackingOptions *options, uint32_t *quality)--><!--Device-Image_ErrorCode OH_PackingOptions_GetQuality(OH_PackingOptions *options, uint32_t *quality)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Pointer to an OH_PackingOptions struct. |
| uint32_t \*quality | Pointer to the encoding quality. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr, or quality is nullptr. |

### OH_PackingOptions_SetQuality()

```c
Image_ErrorCode OH_PackingOptions_SetQuality(OH_PackingOptions *options, uint32_t quality)
```

**Description**

Sets the encoding quality.

<!--Device-Image_ErrorCode OH_PackingOptions_SetQuality(OH_PackingOptions *options, uint32_t quality)--><!--Device-Image_ErrorCode OH_PackingOptions_SetQuality(OH_PackingOptions *options, uint32_t quality)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Pointer to an OH_PackingOptions struct. |
| uint32_t quality | Encoding quality. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr. |

### OH_PackingOptions_GetNeedsPackProperties()

```c
Image_ErrorCode OH_PackingOptions_GetNeedsPackProperties(OH_PackingOptions *options, bool *needsPackProperties)
```

**Description**

Obtains the **needsPackProperties** parameter in the OH_PackingOptions struct.

<!--Device-Image_ErrorCode OH_PackingOptions_GetNeedsPackProperties(OH_PackingOptions *options, bool *needsPackProperties)--><!--Device-Image_ErrorCode OH_PackingOptions_GetNeedsPackProperties(OH_PackingOptions *options, bool *needsPackProperties)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Pointer to an OH_PackingOptions struct. |
| bool \*needsPackProperties | Whether to encode image property information (for example, Exif). The values include **true**<br>(yes) and **false** (no). |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr, or needsPackProperties is nullptr. |

### OH_PackingOptions_SetNeedsPackProperties()

```c
Image_ErrorCode OH_PackingOptions_SetNeedsPackProperties(OH_PackingOptions *options, bool needsPackProperties)
```

**Description**

Sets the **needsPackProperties** parameter in the OH_PackingOptions struct.

<!--Device-Image_ErrorCode OH_PackingOptions_SetNeedsPackProperties(OH_PackingOptions *options, bool needsPackProperties)--><!--Device-Image_ErrorCode OH_PackingOptions_SetNeedsPackProperties(OH_PackingOptions *options, bool needsPackProperties)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Pointer to an OH_PackingOptions struct. |
| bool needsPackProperties | Whether to encode image property information (for example, Exif). The values include **true**<br>(yes) and **false** (no). |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr. |

### OH_PackingOptions_GetDesiredDynamicRange()

```c
Image_ErrorCode OH_PackingOptions_GetDesiredDynamicRange(OH_PackingOptions *options, int32_t* desiredDynamicRange)
```

**Description**

Obtains the desired dynamic range during encoding.

<!--Device-Image_ErrorCode OH_PackingOptions_GetDesiredDynamicRange(OH_PackingOptions *options, int32_t* desiredDynamicRange)--><!--Device-Image_ErrorCode OH_PackingOptions_GetDesiredDynamicRange(OH_PackingOptions *options, int32_t* desiredDynamicRange)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Pointer to an OH_PackingOptions struct. |
| int32_t\* desiredDynamicRange | Desired dynamic range. For details about the available options, see [IMAGE_PACKER_DYNAMIC_RANGE](capi-image-packer-native-h.md#image_packer_dynamic_range) |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr, or desiredDynamicRange is nullptr. |

### OH_PackingOptions_SetDesiredDynamicRange()

```c
Image_ErrorCode OH_PackingOptions_SetDesiredDynamicRange(OH_PackingOptions *options, int32_t desiredDynamicRange)
```

**Description**

Sets the desired dynamic range during encoding.

<!--Device-Image_ErrorCode OH_PackingOptions_SetDesiredDynamicRange(OH_PackingOptions *options, int32_t desiredDynamicRange)--><!--Device-Image_ErrorCode OH_PackingOptions_SetDesiredDynamicRange(OH_PackingOptions *options, int32_t desiredDynamicRange)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Pointer to an OH_PackingOptions struct. |
| int32_t desiredDynamicRange | Desired dynamic range. For details about the available options, see [IMAGE_PACKER_DYNAMIC_RANGE](capi-image-packer-native-h.md#image_packer_dynamic_range). |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr. |

### OH_PackingOptions_Release()

```c
Image_ErrorCode OH_PackingOptions_Release(OH_PackingOptions *options)
```

**Description**

Releases the pointer to an OH_PackingOptions struct.

<!--Device-Image_ErrorCode OH_PackingOptions_Release(OH_PackingOptions *options)--><!--Device-Image_ErrorCode OH_PackingOptions_Release(OH_PackingOptions *options)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Pointer to an OH_PackingOptions struct. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr. |

### OH_PackingOptionsForSequence_Create()

```c
Image_ErrorCode OH_PackingOptionsForSequence_Create(OH_PackingOptionsForSequence **options)
```

**Description**

Creates the pointer to an OH_PackingOptionsForSequence struct.

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_Create(OH_PackingOptionsForSequence **options)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_Create(OH_PackingOptionsForSequence **options)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*\*options | Double pointer to OH_PackingOptionsForSequence. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr. |

### OH_PackingOptionsForSequence_SetFrameCount()

```c
Image_ErrorCode OH_PackingOptionsForSequence_SetFrameCount(OH_PackingOptionsForSequence *options, uint32_t frameCount)
```

**Description**

Sets the number of frames for image sequence encoding.

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetFrameCount(OH_PackingOptionsForSequence *options, uint32_t frameCount)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetFrameCount(OH_PackingOptionsForSequence *options, uint32_t frameCount)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | Pointer to OH_PackingOptionsForSequence. |
| uint32_t frameCount | Number of frames. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr. |

### OH_PackingOptionsForSequence_GetFrameCount()

```c
Image_ErrorCode OH_PackingOptionsForSequence_GetFrameCount(OH_PackingOptionsForSequence *options, uint32_t *frameCount)
```

**Description**

Obtains the number of frames for image sequence encoding.

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetFrameCount(OH_PackingOptionsForSequence *options, uint32_t *frameCount)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetFrameCount(OH_PackingOptionsForSequence *options, uint32_t *frameCount)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | Pointer to OH_PackingOptionsForSequence. |
| uint32_t \*frameCount | Pointer to the number of frames. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options or frameCount is nullptr. |

### OH_PackingOptionsForSequence_SetDelayTimeList()

```c
Image_ErrorCode OH_PackingOptionsForSequence_SetDelayTimeList(OH_PackingOptionsForSequence *options, int32_t *delayTimeList, size_t delayTimeListLength)
```

**Description**

Sets the delay time array for image sequence encoding.

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetDelayTimeList(OH_PackingOptionsForSequence *options, int32_t *delayTimeList, size_t delayTimeListLength)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetDelayTimeList(OH_PackingOptionsForSequence *options, int32_t *delayTimeList, size_t delayTimeListLength)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | Pointer to OH_PackingOptionsForSequence. |
| int32_t \*delayTimeList | Pointer to the delay time array. |
| size_t delayTimeListLength | Length of the delay time array. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options or delayTimeList is nullptr. |

### OH_PackingOptionsForSequence_GetDelayTimeList()

```c
Image_ErrorCode OH_PackingOptionsForSequence_GetDelayTimeList(OH_PackingOptionsForSequence *options, int32_t *delayTimeList, size_t delayTimeListLength)
```

**Description**

Obtains the delay time array for image sequence encoding.

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetDelayTimeList(OH_PackingOptionsForSequence *options, int32_t *delayTimeList, size_t delayTimeListLength)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetDelayTimeList(OH_PackingOptionsForSequence *options, int32_t *delayTimeList, size_t delayTimeListLength)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | Pointer to OH_PackingOptionsForSequence. |
| int32_t \*delayTimeList | Pointer to the delay time array. |
| size_t delayTimeListLength | Length of the delay time array. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options or delayTimeList is nullptr. |

### OH_PackingOptionsForSequence_SetDisposalTypes()

```c
Image_ErrorCode OH_PackingOptionsForSequence_SetDisposalTypes(OH_PackingOptionsForSequence *options, uint32_t *disposalTypes, size_t disposalTypesLength)
```

**Description**

Sets the disposal type array for image sequence encoding.

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetDisposalTypes(OH_PackingOptionsForSequence *options, uint32_t *disposalTypes, size_t disposalTypesLength)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetDisposalTypes(OH_PackingOptionsForSequence *options, uint32_t *disposalTypes, size_t disposalTypesLength)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | Pointer to OH_PackingOptionsForSequence. |
| uint32_t \*disposalTypes | Pointer to an array that defines how each image frame transitions. If the array length is less than **frameCount**, the last value in the array will be used for the remaining frames. The values can be: **0**: No operation is required. **1**: Keeps the image unchanged. **2**: Restores the background color. **3**: Restores to the previous state. |
| size_t disposalTypesLength | Length of the disposal type array. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options or disposalTypes is nullptr. |

### OH_PackingOptionsForSequence_GetDisposalTypes()

```c
Image_ErrorCode OH_PackingOptionsForSequence_GetDisposalTypes(OH_PackingOptionsForSequence *options, uint32_t *disposalTypes, size_t disposalTypesLength)
```

**Description**

Obtains the disposal type array for image sequence encoding.

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetDisposalTypes(OH_PackingOptionsForSequence *options, uint32_t *disposalTypes, size_t disposalTypesLength)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetDisposalTypes(OH_PackingOptionsForSequence *options, uint32_t *disposalTypes, size_t disposalTypesLength)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | Pointer to OH_PackingOptionsForSequence. |
| uint32_t \*disposalTypes | Pointer to the disposal type array. |
| size_t disposalTypesLength | Length of the disposal type array. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options or disposalTypes is nullptr. |

### OH_PackingOptionsForSequence_SetLoopCount()

```c
Image_ErrorCode OH_PackingOptionsForSequence_SetLoopCount(OH_PackingOptionsForSequence *options, uint32_t loopCount)
```

**Description**

Sets the number of loops for image sequence encoding. The value range is [0, 65535], where **0** means an infinite loop. If this field is not carried, loop playback is not performed.

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetLoopCount(OH_PackingOptionsForSequence *options, uint32_t loopCount)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_SetLoopCount(OH_PackingOptionsForSequence *options, uint32_t loopCount)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | Pointer to OH_PackingOptionsForSequence . |
| uint32_t loopCount | Number of loops. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr. |

### OH_PackingOptionsForSequence_GetLoopCount()

```c
Image_ErrorCode OH_PackingOptionsForSequence_GetLoopCount(OH_PackingOptionsForSequence *options, uint32_t *loopCount)
```

**Description**

Obtains the number of loops for image sequence encoding.

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetLoopCount(OH_PackingOptionsForSequence *options, uint32_t *loopCount)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_GetLoopCount(OH_PackingOptionsForSequence *options, uint32_t *loopCount)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | Pointer to OH_PackingOptionsForSequence. |
| uint32_t \*loopCount | Pointer to the number of loops. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options or loopCount is nullptr. |

### OH_PackingOptionsForSequence_Release()

```c
Image_ErrorCode OH_PackingOptionsForSequence_Release(OH_PackingOptionsForSequence *options)
```

**Description**

Releases the pointer to an OH_PackingOptionsForSequence struct.

<!--Device-Image_ErrorCode OH_PackingOptionsForSequence_Release(OH_PackingOptionsForSequence *options)--><!--Device-Image_ErrorCode OH_PackingOptionsForSequence_Release(OH_PackingOptionsForSequence *options)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | Pointer to OH_PackingOptionsForSequence. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr. |

### OH_ImagePackerNative_Create()

```c
Image_ErrorCode OH_ImagePackerNative_Create(OH_ImagePackerNative **imagePacker)
```

**Description**

Creates the pointer to an OH_ImagePackerNative struct.

<!--Device-Image_ErrorCode OH_ImagePackerNative_Create(OH_ImagePackerNative **imagePacker)--><!--Device-Image_ErrorCode OH_ImagePackerNative_Create(OH_ImagePackerNative **imagePacker)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Resource release**: [OH_ImagePackerNative_Release()](#oh_imagepackernative_release)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*\*imagePacker | Double pointer to OH_ImagePackerNative. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful.</li> <li>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) imagePacker is nullptr.</li> </ul> |

### OH_ImagePackerNative_PackToDataFromImageSource()

```c
Image_ErrorCode OH_ImagePackerNative_PackToDataFromImageSource(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_ImageSourceNative *imageSource, uint8_t *outData, size_t *size)
```

**Description**

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromImageSource(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_ImageSourceNative *imageSource, uint8_t *outData, size_t *size)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromImageSource(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_ImageSourceNative *imageSource, uint8_t *outData, size_t *size)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | Pointer to OH_ImagePackerNative to be operated. |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | Pointer to OH_ImagePackerNative to be operated. |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Encoding option parameter. |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*imageSource | Pointer to the ImageSource used for encoding. |
| uint8_t \*outData | Buffer for storing the output data of packed images. |
| size_t \*size | Size of the buffer for storing the output data of packed images. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) Execution succeeded. </li> <li>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) The parameter is incorrect. </li> <li>[IMAGE_ENCODE_FAILED](capi-image-common-h.md#image_errorcode) Encoding failed. </li> </ul> |

### OH_ImagePackerNative_PackToDataFromPixelmap()

```c
Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmap(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PixelmapNative *pixelmap, uint8_t *outData, size_t *size)
```

**Description**

Encodes the PixelMap to data in the specified format. <br>Application scenario: This method is applicable to encoding the decoded, edited, drawn, or algorithm-processed PixelMap into memory data in JPEG, PNG, or WebP format for uploading, caching, or writing files. <br>The imagePacker, options, pixelmap, outData, and size cannot be null pointers. Before invoking, *size must be set to the capacity of outData. When the interface returns a failure, the content in outData or the size output value should not be used. <br>Resource management: The outData is applied for and released by the invoking party. Before calling, *size should be set to the size of the outData writable buffer. After the interface is called successfully, *size is updated to the length of the actually written encoded data. The life cycles of imagePacker, options, and pixelmap are still managed by the caller. This API does not release these objects.

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmap(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PixelmapNative *pixelmap, uint8_t *outData, size_t *size)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmap(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PixelmapNative *pixelmap, uint8_t *outData, size_t *size)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | Pointer to OH_ImagePackerNative to be operated. |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Encoding option parameter. |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*pixelmap |  |
| uint8_t \*outData | Buffer for storing the output data of packed images. |
| size_t \*size | Size of the buffer for storing the output data of packed images. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) Execution succeeded. </li> <li>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) The parameter is incorrect. </li> <li>[IMAGE_ENCODE_FAILED](capi-image-common-h.md#image_errorcode) Encoding failed. </li> </ul> |

### OH_ImagePackerNative_PackToDataFromPicture()

```c
Image_ErrorCode OH_ImagePackerNative_PackToDataFromPicture(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PictureNative *picture, uint8_t *outData, size_t *size)
```

**Description**

Encodes a picture into data in a specified format. <br>The imagePacker, options, picture, outData, and size cannot be null pointers. Before calling, *size should be set to the capacity of outData. When the interface returns a failure, the content in outData or the size output value should not be used. <br>Resource management: The outData is applied for and released by the invoking party. Before calling, *size should be set to the size of the outData writable buffer. After the interface is called successfully, *size is updated to the length of the actually written encoded data. The life cycles of imagePacker, options, and picture are still managed by the caller. This API does not release these objects.

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromPicture(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PictureNative *picture, uint8_t *outData, size_t *size)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromPicture(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PictureNative *picture, uint8_t *outData, size_t *size)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | Pointer to OH_ImagePackerNative to be operated. |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options | Encoding option parameter. |
| OH_PictureNative \*picture | Pointer to the picture used for encoding. |
| uint8_t \*outData | Buffer for storing the output data of packed images. |
| size_t \*size | Size of the buffer for storing the output data of packed images. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) Execution succeeded. </li> <li>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) The parameter is incorrect. </li> <li>[IMAGE_ENCODE_FAILED](capi-image-common-h.md#image_errorcode) Encoding failed. </li> </ul> |

### OH_ImagePackerNative_PackToDataFromPixelmapSequence()

```c
Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmapSequence(OH_ImagePackerNative *imagePacker, OH_PackingOptionsForSequence *options, OH_PixelmapNative **pixelmapSequence, size_t sequenceLength, uint8_t *outData, size_t *outDataSize)
```

**Description**

Encodes a PixelMap sequence into data. <br>Application scenario: This scenario is applicable to encoding multiple frames of PixelMap into GIF animation. Before encoding, you need to set parameters such as the number of frames, delay time, and number of cycles by calling [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md). <br>Restriction: When an interface returns a failure, the content in outData or outDataSize should not be used. <br>Resource management: The outData is applied for and released by the invoking party. The life cycle of the PixelMap objects in imagePacker, options, and pixelmapSequence is still managed by the caller. This API does not release these objects.

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmapSequence(OH_ImagePackerNative *imagePacker, OH_PackingOptionsForSequence *options, OH_PixelmapNative **pixelmapSequence, size_t sequenceLength, uint8_t *outData, size_t *outDataSize)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToDataFromPixelmapSequence(OH_ImagePackerNative *imagePacker, OH_PackingOptionsForSequence *options, OH_PixelmapNative **pixelmapSequence, size_t sequenceLength, uint8_t *outData, size_t *outDataSize)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | Pointer to OH_ImagePackerNative to be operated. The value cannot be NULL. |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | Encoding option parameter, which cannot be null. The value of frameCount must be greater than 0. You need to set a valid delayTimeList. The value of loopCount ranges from 0 to 65535. Each delay in delayTimeList must be greater than 0 and less than or equal to 65535. The unit is 10 ms. Each value in disposalTypes must be less than or equal to 3. |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*\*pixelmapSequence | Pointer to the PixelMap sequence used for encoding. The value cannot be NULL. The PixelMap pointer in the array is not allowed to be NULL. |
| size_t sequenceLength | Length of the PixelMap sequence used for encoding. The value must be greater than 0. |
| uint8_t \*outData | Buffer for storing encoded output data. The value cannot be NULL. |
| size_t \*outDataSize | Pointer to the size of the output buffer, in bytes. Before calling, *outDataSize should be set to the size of the outData writeable buffer. After the interface is called successfully, *outDataSize is updated to the length of the actually written encoded data. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) Execution succeeded. </li> <li>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) The parameter is incorrect. </li> <li>[IMAGE_ENCODE_FAILED](capi-image-common-h.md#image_errorcode) Encoding failed. </li> </ul> |

### OH_ImagePackerNative_PackToFileFromImageSource()

```c
Image_ErrorCode OH_ImagePackerNative_PackToFileFromImageSource(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_ImageSourceNative *imageSource, int32_t fd)
```

**Description**

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromImageSource(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_ImageSourceNative *imageSource, int32_t fd)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromImageSource(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_ImageSourceNative *imageSource, int32_t fd)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | Pointer to OH_ImagePackerNative to be operated. |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options |  |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*imageSource | Pointer to the ImageSource used for encoding. |
| int32_t fd | Writable file descriptor, opened and closed by the caller. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) Execution succeeded. </li> <li>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) The parameter is incorrect. </li> <li>[IMAGE_ENCODE_FAILED](capi-image-common-h.md#image_errorcode) Encoding failed. </li> </ul> |

### OH_ImagePackerNative_PackToFileFromPixelmap()

```c
Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmap(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PixelmapNative *pixelmap, int32_t fd)
```

**Description**

Encode a PixelMap into a file. <br>Application scenario: This scenario is applicable to saving the processed PixelMap as a file. Compared with [OH_ImagePackerNative_PackToDataFromPixelmap()](capi-image-packer-native-h.md#oh_imagepackernative_packtodatafrompixelmap), this interface does not require the caller to allocate the output data buffer in advance. <br>Restrictions: The imagePacker, options, and pixelmap cannot be null pointers. The fd must be a writable file descriptor. <br>Resource management: The fd must be a writable file descriptor. The caller is responsible for opening and closing the file descriptor. The interface does not release imagePacker, options, or pixelmap.

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmap(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PixelmapNative *pixelmap, int32_t fd)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmap(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PixelmapNative *pixelmap, int32_t fd)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | Pointer to OH_ImagePackerNative to be operated. |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options |  |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*pixelmap |  |
| int32_t fd | Writable file descriptor. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) Execution succeeded. </li> <li>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) The parameter is incorrect. </li> <li>[IMAGE_ENCODE_FAILED](capi-image-common-h.md#image_errorcode) Encoding failed. </li> </ul> |

### OH_ImagePackerNative_PackToFileFromPicture()

```c
Image_ErrorCode OH_ImagePackerNative_PackToFileFromPicture(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PictureNative *picture, int32_t fd)
```

**Description**

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromPicture(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PictureNative *picture, int32_t fd)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromPicture(OH_ImagePackerNative *imagePacker, OH_PackingOptions *options, OH_PictureNative *picture, int32_t fd)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | Pointer to OH_ImagePackerNative to be operated. |
| [OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md) \*options |  |
| OH_PictureNative \*picture | Pointer to the picture used for encoding. |
| int32_t fd | Writable file descriptor. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) Execution succeeded. </li> <li>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) The parameter is incorrect. </li> <li>[IMAGE_ENCODE_FAILED](capi-image-common-h.md#image_errorcode) Encoding failed. </li> </ul> |

### OH_ImagePackerNative_PackToFileFromPixelmapSequence()

```c
Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmapSequence(OH_ImagePackerNative *imagePacker, OH_PackingOptionsForSequence *options, OH_PixelmapNative **pixelmapSequence, size_t sequenceLength, int32_t fd)
```

**Description**

Encodes a PixelMap sequence into a file. <br> usage restriction: When an interface returns a failure message, the content in the target file cannot be used. <br>Resource management: The caller is responsible for enabling and disabling the FD. The interface does not release the PixelMap object in imagePacker, options, or pixelmapSequence.

<!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmapSequence(OH_ImagePackerNative *imagePacker, OH_PackingOptionsForSequence *options, OH_PixelmapNative **pixelmapSequence, size_t sequenceLength, int32_t fd)--><!--Device-Image_ErrorCode OH_ImagePackerNative_PackToFileFromPixelmapSequence(OH_ImagePackerNative *imagePacker, OH_PackingOptionsForSequence *options, OH_PixelmapNative **pixelmapSequence, size_t sequenceLength, int32_t fd)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | Pointer to OH_ImagePackerNative to be operated. The value cannot be NULL. |
| [OH_PackingOptionsForSequence](capi-image-nativemodule-oh-packingoptionsforsequence.md) \*options | Encoding option parameter, which cannot be null. The value of frameCount must be greater than 0. You need to set a valid delayTimeList. The value of loopCount ranges from 0 to 65535. Each delay time in the delayTimeList must be greater than 0 and no more than 65535. Each value in disposalTypes must be less than or equal to 3. |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*\*pixelmapSequence | 	Pointer to the Pixelmap sequence used for encoding. The value cannot be NULL. The Pixelmap pointer used for encoding in an array is not allowed to be NULL. |
| size_t sequenceLength | Length of the Pixelmap sequence used for encoding. The value must be greater than 0. |
| int32_t fd | Writable file descriptor. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) Execution succeeded. </li> <li>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) The parameter is incorrect. </li> <li>[IMAGE_ENCODE_FAILED](capi-image-common-h.md#image_errorcode) Encoding failed. </li> </ul> |

### OH_ImagePackerNative_Release()

```c
Image_ErrorCode OH_ImagePackerNative_Release(OH_ImagePackerNative *imagePacker)
```

**Description**

Releases the pointer to an OH_ImagePackerNative struct.

<!--Device-Image_ErrorCode OH_ImagePackerNative_Release(OH_ImagePackerNative *imagePacker)--><!--Device-Image_ErrorCode OH_ImagePackerNative_Release(OH_ImagePackerNative *imagePacker)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md) \*imagePacker | Pointer to OH_ImagePackerNative. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_BAD_PARAMETER](capi-image-common-h.md#image_errorcode) imagePacker is nullptr. |

### OH_ImagePackerNative_GetSupportedFormats()

```c
Image_ErrorCode OH_ImagePackerNative_GetSupportedFormats(Image_MimeType** supportedFormats, size_t* length)
```

**Description**

Obtains the supported image formats that can be encoded.

<!--Device-Image_ErrorCode OH_ImagePackerNative_GetSupportedFormats(Image_MimeType** supportedFormats, size_t* length)--><!--Device-Image_ErrorCode OH_ImagePackerNative_GetSupportedFormats(Image_MimeType** supportedFormats, size_t* length)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImagePacker

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Image_MimeType](capi-image-nativemodule-image-string.md)\*\* supportedFormats | Double pointer to the supported image formats. |
| size_t\* length | Pointer to the size of the array. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | [IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful. <br>[IMAGE_PACKER_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) if <b>supportedFormats</b> or <b>length</b> is empty. |


