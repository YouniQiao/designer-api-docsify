# buffer_common.h

## Overview

Provides common type definitions for the NativeBuffer module, including enumeration definitions such as color space, metadata type, pixel format, and conversion type. The definitions are used for buffer configuration and management in graphics processing. Support for multiple color space standards(such as BT601, BT709, BT2020, and P3) and pixel formats(such as RGB, YUV, and RGBA) are applicable to graphics scenarios that require flexible configuration of buffer attributes, such as video encoding and decoding, image processing, and camera preview, helping developers implement compatible conversion and efficient processing between different formats.

**Library**: libnative_buffer.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 12

**Related module**: [OH_NativeBuffer](capi-arkgraphics2d-oh-nativebuffer.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_NativeBuffer_ColorXY](capi-oh-nativebuffer-oh-nativebuffer-colorxy.md) | OH_NativeBuffer_ColorXY | Represents the X and Y coordinates of the primary color. |
| [OH_NativeBuffer_Smpte2086](capi-oh-nativebuffer-oh-nativebuffer-smpte2086.md) | OH_NativeBuffer_Smpte2086 | Indicates SMPTE 2086 static metadata. |
| [OH_NativeBuffer_Cta861](capi-oh-nativebuffer-oh-nativebuffer-cta861.md) | OH_NativeBuffer_Cta861 | Represents CTA-861.3 static metadata. |
| [OH_NativeBuffer_StaticMetadata](capi-oh-nativebuffer-oh-nativebuffer-staticmetadata.md) | OH_NativeBuffer_StaticMetadata | HDR static metadata. |
| [OH_NativeBuffer_ScreenInfoRect](capi-oh-nativebuffer-oh-nativebuffer-screeninforect.md) | OH_NativeBuffer_ScreenInfoRect | Rectangular area in the screen coordinate system, which is described by the coordinate of the upper left corner and the width and height. The unit is pixel(px). |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) | OH_NativeBuffer | Provides the OH_NativeBuffer structure declaration. In API version 26.1.0 and later versions, this structure is moved from native_buffer.h to this header file. If the API version is earlier than 26.1.0, reference the native_buffer.h header file when using this structure. In API version 26.1.0 and later versions, this structure can be used when native_buffer.h or buffer_common.h is referenced. |
| [NativeWindow](capi-oh-nativebuffer-nativewindow.md) | - | Provides access to NativeWindow. In API version 26.1.0 and later versions, this structure is moved from external_window.h to this header file. If the API version is earlier than 26.1.0, reference the external_window.h header file when using this structure. In API 26.1.0 and later versions, this structure can be used when external_window.h or buffer_common.h is referenced. |
| [NativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md) | - | Provides access to the NativeWindowBuffer. In API version 26.1.0 and later versions, this structure is moved from external_window.h to this header file. If the API version is earlier than 26.1.0, reference the external_window.h header file when using this structure. In API 26.1.0 and later versions, this structure can be used when external_window.h or buffer_common.h is referenced. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_NativeBuffer_ColorSpace](#oh_nativebuffer_colorspace) | OH_NativeBuffer_ColorSpace | Color space of OH_NativeBuffer. Starting with API version 12, this enumeration was moved from native_buffer.h to this header file. Before API version 12, reference the native_buffer.h header file to use this enumeration. Starting with API version 12, reference to native_buffer.h or buffer_common.h can use this enumeration normally. |
| [OH_NativeBuffer_MetadataType](#oh_nativebuffer_metadatatype) | OH_NativeBuffer_MetadataType | Image standard of OH_NativeBuffer. |
| [OH_NativeBuffer_MetadataKey](#oh_nativebuffer_metadatakey) | OH_NativeBuffer_MetadataKey | Key value of the OH_NativeBuffer description, such as HDR metadata and ROI metadata. |
| [OH_NativeBuffer_Format](#oh_nativebuffer_format) | OH_NativeBuffer_Format | Indicates the format of a native buffer. |
| [OH_NativeBuffer_TransformType](#oh_nativebuffer_transformtype) | OH_NativeBuffer_TransformType | Enumeration of the OH_NativeBuffer conversion type. Starting from API version 22, this enumeration is moved from native_buffer.h to this header file. Before API version 22, reference the native_buffer.h header file to use this enumeration. Since API version 22, this enumeration can be used when native_buffer.h or buffer_common.h is referenced. |
| [OH_NativeBuffer_VideoDimensionType](#oh_nativebuffer_videodimensiontype) | OH_NativeBuffer_VideoDimensionType | Video dimension type enumeration. |
| [OH_NativeBuffer_3D_MetadataKey](#oh_nativebuffer_3d_metadatakey) | OH_NativeBuffer_3D_MetadataKey | 3D metadata attribute enumeration of the NativeBuffer. |

## Enum type description

### OH_NativeBuffer_ColorSpace

```c
enum OH_NativeBuffer_ColorSpace
```

**Description**

Color space of OH_NativeBuffer. Starting with API version 12, this enumeration was moved from native_buffer.h to this header file. Before API version 12, reference the native_buffer.h header file to use this enumeration. Starting with API version 12, reference to native_buffer.h or buffer_common.h can use this enumeration normally.

<!--Device-enum OH_NativeBuffer_ColorSpace--><!--Device-enum OH_NativeBuffer_ColorSpace-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 11

| Enum item | Description |
| -- | -- |
| OH_COLORSPACE_NONE | No color space.<br><!--Device-OH_COLORSPACE_NONE--><!--Device-OH_COLORSPACE_NONE-End--> |
| OH_COLORSPACE_BT601_EBU_FULL | The color gamut range is BT601_P, the transfer function is BT709, the conversion matrix is BT601_P, and the data range is Range_FULL.<br><!--Device-OH_COLORSPACE_BT601_EBU_FULL--><!--Device-OH_COLORSPACE_BT601_EBU_FULL-End--> |
| OH_COLORSPACE_BT601_SMPTE_C_FULL | The color gamut range is BT601_N, the transfer function is BT709, the conversion matrix is BT601_N, and the data range is Range_FULL.<br><!--Device-OH_COLORSPACE_BT601_SMPTE_C_FULL--><!--Device-OH_COLORSPACE_BT601_SMPTE_C_FULL-End--> |
| OH_COLORSPACE_BT709_FULL | The color gamut range is BT709, the transfer function is BT709, the conversion matrix is BT709, and the data range is Range_FULL.<br><!--Device-OH_COLORSPACE_BT709_FULL--><!--Device-OH_COLORSPACE_BT709_FULL-End--> |
| OH_COLORSPACE_BT2020_HLG_FULL | The color gamut range is BT2020, the transfer function is HLG, the conversion matrix is BT2020, and the data range is Range_FULL.<br><!--Device-OH_COLORSPACE_BT2020_HLG_FULL--><!--Device-OH_COLORSPACE_BT2020_HLG_FULL-End--> |
| OH_COLORSPACE_BT2020_PQ_FULL | The color gamut range is BT2020, the transfer function is PQ, the conversion matrix is BT2020, and the data range is Range_FULL.<br><!--Device-OH_COLORSPACE_BT2020_PQ_FULL--><!--Device-OH_COLORSPACE_BT2020_PQ_FULL-End--> |
| OH_COLORSPACE_BT601_EBU_LIMIT | The color gamut range is BT601_P, the transfer function is BT709, the conversion matrix is BT601_P, and the data range is Range_LIMITED.<br><!--Device-OH_COLORSPACE_BT601_EBU_LIMIT--><!--Device-OH_COLORSPACE_BT601_EBU_LIMIT-End--> |
| OH_COLORSPACE_BT601_SMPTE_C_LIMIT | The color gamut range is BT601_N, the transfer function is BT709, the conversion matrix is BT601_N, and the data range is Range_LIMITED.<br><!--Device-OH_COLORSPACE_BT601_SMPTE_C_LIMIT--><!--Device-OH_COLORSPACE_BT601_SMPTE_C_LIMIT-End--> |
| OH_COLORSPACE_BT709_LIMIT | The color gamut range is BT709, the transfer function is BT709, the conversion matrix is BT709, and the data range is Range_LIMITED.<br><!--Device-OH_COLORSPACE_BT709_LIMIT--><!--Device-OH_COLORSPACE_BT709_LIMIT-End--> |
| OH_COLORSPACE_BT2020_HLG_LIMIT | The color gamut range is BT2020, the transfer function is HLG, the conversion matrix is BT2020, and the data range is Range_LIMITED.<br><!--Device-OH_COLORSPACE_BT2020_HLG_LIMIT--><!--Device-OH_COLORSPACE_BT2020_HLG_LIMIT-End--> |
| OH_COLORSPACE_BT2020_PQ_LIMIT | The color gamut range is BT2020, the transfer function is PQ, the conversion matrix is BT2020, and the data range is Range_LIMITED.<br><!--Device-OH_COLORSPACE_BT2020_PQ_LIMIT--><!--Device-OH_COLORSPACE_BT2020_PQ_LIMIT-End--> |
| OH_COLORSPACE_SRGB_FULL | The color gamut range is SRGB, the transfer function is SRGB, the conversion matrix is BT601_N, and the data range is Range_FULL.<br><!--Device-OH_COLORSPACE_SRGB_FULL--><!--Device-OH_COLORSPACE_SRGB_FULL-End--> |
| OH_COLORSPACE_P3_FULL | The color gamut range is P3_D65, the transfer function is SRGB, the conversion matrix is P3, and the data range is Range_FULL.<br><!--Device-OH_COLORSPACE_P3_FULL--><!--Device-OH_COLORSPACE_P3_FULL-End--> |
| OH_COLORSPACE_P3_HLG_FULL | The color gamut range is P3_D65, the transfer function is HLG, the conversion matrix is P3, and the data range is Range_FULL.<br><!--Device-OH_COLORSPACE_P3_HLG_FULL--><!--Device-OH_COLORSPACE_P3_HLG_FULL-End--> |
| OH_COLORSPACE_P3_PQ_FULL | The color gamut range is P3_D65, the transfer function is PQ, the conversion matrix is P3, and the data range is Range_FULL.<br><!--Device-OH_COLORSPACE_P3_PQ_FULL--><!--Device-OH_COLORSPACE_P3_PQ_FULL-End--> |
| OH_COLORSPACE_ADOBERGB_FULL | The color gamut range is ADObergB, the transfer function is ADObergB, the conversion matrix is ADObergB, and the data range is Range_FULL.<br><!--Device-OH_COLORSPACE_ADOBERGB_FULL--><!--Device-OH_COLORSPACE_ADOBERGB_FULL-End--> |
| OH_COLORSPACE_SRGB_LIMIT | The color gamut range is SRGB, the transfer function is SRGB, the conversion matrix is BT601_N, and the data range is Range_LIMITED.<br><!--Device-OH_COLORSPACE_SRGB_LIMIT--><!--Device-OH_COLORSPACE_SRGB_LIMIT-End--> |
| OH_COLORSPACE_P3_LIMIT | The color gamut range is P3_D65, the transfer function is SRGB, the conversion matrix is P3, and the data range is Range_LIMITED.<br><!--Device-OH_COLORSPACE_P3_LIMIT--><!--Device-OH_COLORSPACE_P3_LIMIT-End--> |
| OH_COLORSPACE_P3_HLG_LIMIT | The color gamut range is P3_D65, the transfer function is HLG, the conversion matrix is P3, and the data range is Range_LIMITED.<br><!--Device-OH_COLORSPACE_P3_HLG_LIMIT--><!--Device-OH_COLORSPACE_P3_HLG_LIMIT-End--> |
| OH_COLORSPACE_P3_PQ_LIMIT | The color gamut range is P3_D65, the transfer function is PQ, the conversion matrix is P3, and the data range is Range_LIMITED.<br><!--Device-OH_COLORSPACE_P3_PQ_LIMIT--><!--Device-OH_COLORSPACE_P3_PQ_LIMIT-End--> |
| OH_COLORSPACE_ADOBERGB_LIMIT | The color gamut range is ADObergB, the transfer function is ADObergB, the conversion matrix is ADObergB, and the data range is Range_LIMITED.<br><!--Device-OH_COLORSPACE_ADOBERGB_LIMIT--><!--Device-OH_COLORSPACE_ADOBERGB_LIMIT-End--> |
| OH_COLORSPACE_LINEAR_SRGB | The color gamut range is SRGB, and the transfer function is LINEAR.<br><!--Device-OH_COLORSPACE_LINEAR_SRGB--><!--Device-OH_COLORSPACE_LINEAR_SRGB-End--> |
| OH_COLORSPACE_LINEAR_BT709 | Equivalent to OH_COLORSPACE_LINEAR_SRGB.<br><!--Device-OH_COLORSPACE_LINEAR_BT709--><!--Device-OH_COLORSPACE_LINEAR_BT709-End--> |
| OH_COLORSPACE_LINEAR_P3 | The color gamut range is P3_D65, and the transfer function is LINEAR.<br><!--Device-OH_COLORSPACE_LINEAR_P3--><!--Device-OH_COLORSPACE_LINEAR_P3-End--> |
| OH_COLORSPACE_LINEAR_BT2020 | The color gamut range is BT2020, and the transfer function is LINEAR.<br><!--Device-OH_COLORSPACE_LINEAR_BT2020--><!--Device-OH_COLORSPACE_LINEAR_BT2020-End--> |
| OH_COLORSPACE_DISPLAY_SRGB | Equivalent to OH_COLORSPACE_SRGB_FULL.<br><!--Device-OH_COLORSPACE_DISPLAY_SRGB--><!--Device-OH_COLORSPACE_DISPLAY_SRGB-End--> |
| OH_COLORSPACE_DISPLAY_P3_SRGB | Equivalent to OH_COLORSPACE_P3_FULL.<br><!--Device-OH_COLORSPACE_DISPLAY_P3_SRGB--><!--Device-OH_COLORSPACE_DISPLAY_P3_SRGB-End--> |
| OH_COLORSPACE_DISPLAY_P3_HLG | Equivalent to OH_COLORSPACE_P3_HLG_FULL.<br><!--Device-OH_COLORSPACE_DISPLAY_P3_HLG--><!--Device-OH_COLORSPACE_DISPLAY_P3_HLG-End--> |
| OH_COLORSPACE_DISPLAY_P3_PQ | Equivalent to OH_COLORSPACE_P3_PQ_FULL.<br><!--Device-OH_COLORSPACE_DISPLAY_P3_PQ--><!--Device-OH_COLORSPACE_DISPLAY_P3_PQ-End--> |
| OH_COLORSPACE_DISPLAY_BT2020_SRGB | The color gamut range is BT2020, the transfer function is SRGB, the conversion matrix is BT2020, and the data range is Range_FULL.<br><!--Device-OH_COLORSPACE_DISPLAY_BT2020_SRGB--><!--Device-OH_COLORSPACE_DISPLAY_BT2020_SRGB-End--> |
| OH_COLORSPACE_DISPLAY_BT2020_HLG | Equivalent to OH_COLORSPACE_BT2020_HLG_FULL.<br><!--Device-OH_COLORSPACE_DISPLAY_BT2020_HLG--><!--Device-OH_COLORSPACE_DISPLAY_BT2020_HLG-End--> |
| OH_COLORSPACE_DISPLAY_BT2020_PQ | Equivalent to OH_COLORSPACE_BT2020_PQ_FULL.<br><!--Device-OH_COLORSPACE_DISPLAY_BT2020_PQ--><!--Device-OH_COLORSPACE_DISPLAY_BT2020_PQ-End--> |
| OH_COLORSPACE_BT2020_LOG_FULL | The color gamut range is BT2020, the transfer function is PRIV_LOG, the conversion matrix is BT2020, and the data range is Range_FULL.<br>**Since**: 26.0.0<br><!--Device-OH_COLORSPACE_BT2020_LOG_FULL--><!--Device-OH_COLORSPACE_BT2020_LOG_FULL-End--> |
| OH_COLORSPACE_BT2020_LOG_LIMIT | The color gamut range is BT2020, the transfer function is PRIV_LOG, the conversion matrix is BT2020, and the data range is Range_LIMITED.<br>**Since**: 26.0.0<br><!--Device-OH_COLORSPACE_BT2020_LOG_LIMIT--><!--Device-OH_COLORSPACE_BT2020_LOG_LIMIT-End--> |

### OH_NativeBuffer_MetadataType

```c
enum OH_NativeBuffer_MetadataType
```

**Description**

Image standard of OH_NativeBuffer.

<!--Device-enum OH_NativeBuffer_MetadataType--><!--Device-enum OH_NativeBuffer_MetadataType-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 12

| Enum item | Description |
| -- | -- |
| OH_VIDEO_HDR_HLG | Video HLG.<br><!--Device-OH_VIDEO_HDR_HLG--><!--Device-OH_VIDEO_HDR_HLG-End--> |
| OH_VIDEO_HDR_HDR10 | Video HDR10.<br><!--Device-OH_VIDEO_HDR_HDR10--><!--Device-OH_VIDEO_HDR_HDR10-End--> |
| OH_VIDEO_HDR_VIVID | Video HDR VIVID.<br><!--Device-OH_VIDEO_HDR_VIVID--><!--Device-OH_VIDEO_HDR_VIVID-End--> |
| OH_IMAGE_HDR_VIVID_DUAL | Picture HDR VIVID DUAL.<br>**Since**: 22<br><!--Device-OH_IMAGE_HDR_VIVID_DUAL--><!--Device-OH_IMAGE_HDR_VIVID_DUAL-End--> |
| OH_IMAGE_HDR_VIVID_SINGLE | Picture HDR VIVID SINGLE.<br>**Since**: 22<br><!--Device-OH_IMAGE_HDR_VIVID_SINGLE--><!--Device-OH_IMAGE_HDR_VIVID_SINGLE-End--> |
| OH_IMAGE_HDR_ISO_DUAL | Picture HDR ISO DUAL.<br>**Since**: 23<br><!--Device-OH_IMAGE_HDR_ISO_DUAL--><!--Device-OH_IMAGE_HDR_ISO_DUAL-End--> |
| OH_IMAGE_HDR_ISO_SINGLE | Image HDR ISO SINGLE.<br>**Since**: 23<br><!--Device-OH_IMAGE_HDR_ISO_SINGLE--><!--Device-OH_IMAGE_HDR_ISO_SINGLE-End--> |
| OH_VIDEO_NONE = -1 | No metadata.<br>**Since**: 13<br><!--Device-OH_VIDEO_NONE = -1--><!--Device-OH_VIDEO_NONE = -1-End--> |

### OH_NativeBuffer_MetadataKey

```c
enum OH_NativeBuffer_MetadataKey
```

**Description**

Key value of the OH_NativeBuffer description, such as HDR metadata and ROI metadata.

<!--Device-enum OH_NativeBuffer_MetadataKey--><!--Device-enum OH_NativeBuffer_MetadataKey-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 12

| Enum item | Description |
| -- | -- |
| OH_HDR_METADATA_TYPE | Metadata type. For details about the value, see [OH_NativeBuffer_MetadataType](capi-buffer-common-h.md#oh_nativebuffer_metadatatype). The size is the size of OH_NativeBuffer_MetadataType.<br><!--Device-OH_HDR_METADATA_TYPE--><!--Device-OH_HDR_METADATA_TYPE-End--> |
| OH_HDR_STATIC_METADATA | Static metadata. For details about the value, see [OH_NativeBuffer_StaticMetadata](capi-oh-nativebuffer-oh-nativebuffer-staticmetadata.md). The size is the size of OH_NativeBuffer_StaticMetadata.<br><!--Device-OH_HDR_STATIC_METADATA--><!--Device-OH_HDR_STATIC_METADATA-End--> |
| OH_HDR_DYNAMIC_METADATA | Dynamic metadata. For details about the value, see the SEI byte stream in the video stream. The value of size ranges from 1 to 3000.<br><!--Device-OH_HDR_DYNAMIC_METADATA--><!--Device-OH_HDR_DYNAMIC_METADATA-End--> |
| OH_REGION_OF_INTEREST_METADATA | Region of interest(ROI) metadata, which is used to configure the ROI features of video encoding and also includes the ROI information identified by the camera system obtained from the camera preview. The value is a character string in the format of "Top1,Left1-Bottom1,Right1[=Params1];Top2,Left2-Bottom2,Right2[=Params2];". Each "Top,Left-Bottom,Right" represents the coordinate information of an ROI. "[=Params]" is optional. The format of "[=Params]" varies with release: - Prior to API version 26.0.0: Only a single int32_t value representing the offset of the quantization parameter(e.g., "=QpOffset") is supported. - Starting from API version 26.0.0: The key-value format is additionally supported and recommended. Use commas to separate key-value pairs for arguments( for example, "=dqp:-6,slb:1"). Supported keys include: - "dqp": Quantization parameter offset. - "slb": semantic label. The value must correspond to [OH_VideoMetadataRoiSemanticLabel](../../apis-avcodec-kit/c-apis/capi-native-avcodec-videobase-h.md#oh_videometadataroisemanticlabel). If "=Params" is omitted completely, for example, "Top1,Left1-Bottom1,Right1;Top2,Left2-Bottom2,Right2=dqp:-6;", the encoder encodes the first ROI using the default parameters and encodes the second ROI using the specified parameters. Note that the number of ROIs that can be applied at the same time cannot exceed six, and the total area cannot exceed one fifth of the image area. For details, see(docroot://media/avcodec/video-encoding-ROI.md).<br>**Since**: 22<br><!--Device-OH_REGION_OF_INTEREST_METADATA--><!--Device-OH_REGION_OF_INTEREST_METADATA-End--> |

### OH_NativeBuffer_Format

```c
enum OH_NativeBuffer_Format
```

**Description**

Indicates the format of a native buffer.

<!--Device-enum OH_NativeBuffer_Format--><!--Device-enum OH_NativeBuffer_Format-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 10

| Enum item | Description |
| -- | -- |
| NATIVEBUFFER_PIXEL_FMT_CLUT8 = 0 | CLUT8 format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_CLUT8 = 0--><!--Device-NATIVEBUFFER_PIXEL_FMT_CLUT8 = 0-End--> |
| NATIVEBUFFER_PIXEL_FMT_CLUT1 | CLUT1 format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_CLUT1--><!--Device-NATIVEBUFFER_PIXEL_FMT_CLUT1-End--> |
| NATIVEBUFFER_PIXEL_FMT_CLUT4 | CLUT4 format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_CLUT4--><!--Device-NATIVEBUFFER_PIXEL_FMT_CLUT4-End--> |
| NATIVEBUFFER_PIXEL_FMT_RGB_565 = 3 | RGB565 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_RGB_565 = 3--><!--Device-NATIVEBUFFER_PIXEL_FMT_RGB_565 = 3-End--> |
| NATIVEBUFFER_PIXEL_FMT_RGBA_5658 | RGBA5658 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBA_5658--><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBA_5658-End--> |
| NATIVEBUFFER_PIXEL_FMT_RGBX_4444 | RGBX4444 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBX_4444--><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBX_4444-End--> |
| NATIVEBUFFER_PIXEL_FMT_RGBA_4444 | RGBA4444 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBA_4444--><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBA_4444-End--> |
| NATIVEBUFFER_PIXEL_FMT_RGB_444 | RGB444 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_RGB_444--><!--Device-NATIVEBUFFER_PIXEL_FMT_RGB_444-End--> |
| NATIVEBUFFER_PIXEL_FMT_RGBX_5551 | RGBX5551 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBX_5551--><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBX_5551-End--> |
| NATIVEBUFFER_PIXEL_FMT_RGBA_5551 | RGBA5551 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBA_5551--><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBA_5551-End--> |
| NATIVEBUFFER_PIXEL_FMT_RGB_555 | RGB555 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_RGB_555--><!--Device-NATIVEBUFFER_PIXEL_FMT_RGB_555-End--> |
| NATIVEBUFFER_PIXEL_FMT_RGBX_8888 | RGBX8888 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBX_8888--><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBX_8888-End--> |
| NATIVEBUFFER_PIXEL_FMT_RGBA_8888 | RGBA8888 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBA_8888--><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBA_8888-End--> |
| NATIVEBUFFER_PIXEL_FMT_RGB_888 | RGB888 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_RGB_888--><!--Device-NATIVEBUFFER_PIXEL_FMT_RGB_888-End--> |
| NATIVEBUFFER_PIXEL_FMT_BGR_565 | BGR565 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_BGR_565--><!--Device-NATIVEBUFFER_PIXEL_FMT_BGR_565-End--> |
| NATIVEBUFFER_PIXEL_FMT_BGRX_4444 | BGRX4444 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_BGRX_4444--><!--Device-NATIVEBUFFER_PIXEL_FMT_BGRX_4444-End--> |
| NATIVEBUFFER_PIXEL_FMT_BGRA_4444 | BGRA4444 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_BGRA_4444--><!--Device-NATIVEBUFFER_PIXEL_FMT_BGRA_4444-End--> |
| NATIVEBUFFER_PIXEL_FMT_BGRX_5551 | BGRX5551 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_BGRX_5551--><!--Device-NATIVEBUFFER_PIXEL_FMT_BGRX_5551-End--> |
| NATIVEBUFFER_PIXEL_FMT_BGRA_5551 | BGRA5551 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_BGRA_5551--><!--Device-NATIVEBUFFER_PIXEL_FMT_BGRA_5551-End--> |
| NATIVEBUFFER_PIXEL_FMT_BGRX_8888 | BGRX8888 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_BGRX_8888--><!--Device-NATIVEBUFFER_PIXEL_FMT_BGRX_8888-End--> |
| NATIVEBUFFER_PIXEL_FMT_BGRA_8888 | BGRA8888 format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_BGRA_8888--><!--Device-NATIVEBUFFER_PIXEL_FMT_BGRA_8888-End--> |
| NATIVEBUFFER_PIXEL_FMT_YUV_422_I | YUV422 interleaved format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_YUV_422_I--><!--Device-NATIVEBUFFER_PIXEL_FMT_YUV_422_I-End--> |
| NATIVEBUFFER_PIXEL_FMT_YCBCR_422_SP | YCBCR422 semi-plannar format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_YCBCR_422_SP--><!--Device-NATIVEBUFFER_PIXEL_FMT_YCBCR_422_SP-End--> |
| NATIVEBUFFER_PIXEL_FMT_YCRCB_422_SP | YCRCB422 semi-plannar format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_YCRCB_422_SP--><!--Device-NATIVEBUFFER_PIXEL_FMT_YCRCB_422_SP-End--> |
| NATIVEBUFFER_PIXEL_FMT_YCBCR_420_SP | YCBCR420 semi-plannar format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_YCBCR_420_SP--><!--Device-NATIVEBUFFER_PIXEL_FMT_YCBCR_420_SP-End--> |
| NATIVEBUFFER_PIXEL_FMT_YCRCB_420_SP | YCRCB420 semi-plannar format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_YCRCB_420_SP--><!--Device-NATIVEBUFFER_PIXEL_FMT_YCRCB_420_SP-End--> |
| NATIVEBUFFER_PIXEL_FMT_YCBCR_422_P | YCBCR422 plannar format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_YCBCR_422_P--><!--Device-NATIVEBUFFER_PIXEL_FMT_YCBCR_422_P-End--> |
| NATIVEBUFFER_PIXEL_FMT_YCRCB_422_P | YCRCB422 plannar format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_YCRCB_422_P--><!--Device-NATIVEBUFFER_PIXEL_FMT_YCRCB_422_P-End--> |
| NATIVEBUFFER_PIXEL_FMT_YCBCR_420_P | YCBCR420 plannar format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_YCBCR_420_P--><!--Device-NATIVEBUFFER_PIXEL_FMT_YCBCR_420_P-End--> |
| NATIVEBUFFER_PIXEL_FMT_YCRCB_420_P | YCRCB420 plannar format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_YCRCB_420_P--><!--Device-NATIVEBUFFER_PIXEL_FMT_YCRCB_420_P-End--> |
| NATIVEBUFFER_PIXEL_FMT_YUYV_422_PKG | YUYV422 packed format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_YUYV_422_PKG--><!--Device-NATIVEBUFFER_PIXEL_FMT_YUYV_422_PKG-End--> |
| NATIVEBUFFER_PIXEL_FMT_UYVY_422_PKG | UYVY422 packed format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_UYVY_422_PKG--><!--Device-NATIVEBUFFER_PIXEL_FMT_UYVY_422_PKG-End--> |
| NATIVEBUFFER_PIXEL_FMT_YVYU_422_PKG | YVYU422 packed format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_YVYU_422_PKG--><!--Device-NATIVEBUFFER_PIXEL_FMT_YVYU_422_PKG-End--> |
| NATIVEBUFFER_PIXEL_FMT_VYUY_422_PKG | VYUY422 packed format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_VYUY_422_PKG--><!--Device-NATIVEBUFFER_PIXEL_FMT_VYUY_422_PKG-End--> |
| NATIVEBUFFER_PIXEL_FMT_RGBA_1010102 | RGBA_1010102 packed format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBA_1010102--><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBA_1010102-End--> |
| NATIVEBUFFER_PIXEL_FMT_YCBCR_P010 | YCBCR420 semi-planar 10bit packed format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_YCBCR_P010--><!--Device-NATIVEBUFFER_PIXEL_FMT_YCBCR_P010-End--> |
| NATIVEBUFFER_PIXEL_FMT_YCRCB_P010 | YCRCB420 semi-planar 10bit packed format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_YCRCB_P010--><!--Device-NATIVEBUFFER_PIXEL_FMT_YCRCB_P010-End--> |
| NATIVEBUFFER_PIXEL_FMT_RAW10 | Raw 10bit packed format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_RAW10--><!--Device-NATIVEBUFFER_PIXEL_FMT_RAW10-End--> |
| NATIVEBUFFER_PIXEL_FMT_BLOB | BLOB format<br>**Since**: 15<br><!--Device-NATIVEBUFFER_PIXEL_FMT_BLOB--><!--Device-NATIVEBUFFER_PIXEL_FMT_BLOB-End--> |
| NATIVEBUFFER_PIXEL_FMT_RGBA16_FLOAT | RGBA16 float format<br>**Since**: 15<br><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBA16_FLOAT--><!--Device-NATIVEBUFFER_PIXEL_FMT_RGBA16_FLOAT-End--> |
| NATIVEBUFFER_PIXEL_FMT_Y8 = 40 | Y8 format<br>**Since**: 20<br><!--Device-NATIVEBUFFER_PIXEL_FMT_Y8 = 40--><!--Device-NATIVEBUFFER_PIXEL_FMT_Y8 = 40-End--> |
| NATIVEBUFFER_PIXEL_FMT_Y16 = 41 | Y16 format<br>**Since**: 20<br><!--Device-NATIVEBUFFER_PIXEL_FMT_Y16 = 41--><!--Device-NATIVEBUFFER_PIXEL_FMT_Y16 = 41-End--> |
| NATIVEBUFFER_PIXEL_FMT_VENDER_MASK = 0X7FFF0000 | vender mask format<br>**Since**: 12<br><!--Device-NATIVEBUFFER_PIXEL_FMT_VENDER_MASK = 0X7FFF0000--><!--Device-NATIVEBUFFER_PIXEL_FMT_VENDER_MASK = 0X7FFF0000-End--> |
| NATIVEBUFFER_PIXEL_FMT_BUTT = 0X7FFFFFFF | Invalid pixel format<br><!--Device-NATIVEBUFFER_PIXEL_FMT_BUTT = 0X7FFFFFFF--><!--Device-NATIVEBUFFER_PIXEL_FMT_BUTT = 0X7FFFFFFF-End--> |

### OH_NativeBuffer_TransformType

```c
enum OH_NativeBuffer_TransformType
```

**Description**

Enumeration of the OH_NativeBuffer conversion type. Starting from API version 22, this enumeration is moved from native_buffer.h to this header file. Before API version 22, reference the native_buffer.h header file to use this enumeration. Since API version 22, this enumeration can be used when native_buffer.h or buffer_common.h is referenced.

<!--Device-enum OH_NativeBuffer_TransformType--><!--Device-enum OH_NativeBuffer_TransformType-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 12

| Enum item | Description |
| -- | -- |
| NATIVEBUFFER_ROTATE_NONE = 0 | Doesn't spin.<br><!--Device-NATIVEBUFFER_ROTATE_NONE = 0--><!--Device-NATIVEBUFFER_ROTATE_NONE = 0-End--> |
| NATIVEBUFFER_ROTATE_90 | Rotate 90 degrees.<br><!--Device-NATIVEBUFFER_ROTATE_90--><!--Device-NATIVEBUFFER_ROTATE_90-End--> |
| NATIVEBUFFER_ROTATE_180 | Rotate 180 degrees.<br><!--Device-NATIVEBUFFER_ROTATE_180--><!--Device-NATIVEBUFFER_ROTATE_180-End--> |
| NATIVEBUFFER_ROTATE_270 | Rotate 270 degrees.<br><!--Device-NATIVEBUFFER_ROTATE_270--><!--Device-NATIVEBUFFER_ROTATE_270-End--> |
| NATIVEBUFFER_FLIP_H | Flip horizontally.<br><!--Device-NATIVEBUFFER_FLIP_H--><!--Device-NATIVEBUFFER_FLIP_H-End--> |
| NATIVEBUFFER_FLIP_V | Flip vertically.<br><!--Device-NATIVEBUFFER_FLIP_V--><!--Device-NATIVEBUFFER_FLIP_V-End--> |
| NATIVEBUFFER_FLIP_H_ROT90 | Flip horizontally and rotate 90 degrees.<br><!--Device-NATIVEBUFFER_FLIP_H_ROT90--><!--Device-NATIVEBUFFER_FLIP_H_ROT90-End--> |
| NATIVEBUFFER_FLIP_V_ROT90 | Flip vertically and rotate 90 degrees.<br><!--Device-NATIVEBUFFER_FLIP_V_ROT90--><!--Device-NATIVEBUFFER_FLIP_V_ROT90-End--> |
| NATIVEBUFFER_FLIP_H_ROT180 | Flip horizontally and rotate 180 degrees.<br><!--Device-NATIVEBUFFER_FLIP_H_ROT180--><!--Device-NATIVEBUFFER_FLIP_H_ROT180-End--> |
| NATIVEBUFFER_FLIP_V_ROT180 | Flip vertically and rotate 180 degrees.<br><!--Device-NATIVEBUFFER_FLIP_V_ROT180--><!--Device-NATIVEBUFFER_FLIP_V_ROT180-End--> |
| NATIVEBUFFER_FLIP_H_ROT270 | Flip horizontally and rotate 270 degrees.<br><!--Device-NATIVEBUFFER_FLIP_H_ROT270--><!--Device-NATIVEBUFFER_FLIP_H_ROT270-End--> |
| NATIVEBUFFER_FLIP_V_ROT270 | Flip vertically and rotate 270 degrees.<br><!--Device-NATIVEBUFFER_FLIP_V_ROT270--><!--Device-NATIVEBUFFER_FLIP_V_ROT270-End--> |

### OH_NativeBuffer_VideoDimensionType

```c
enum OH_NativeBuffer_VideoDimensionType
```

**Description**

Video dimension type enumeration.

<!--Device-enum OH_NativeBuffer_VideoDimensionType--><!--Device-enum OH_NativeBuffer_VideoDimensionType-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 26.0.0

| Enum item | Description |
| -- | -- |
| OH_VIDEO_DIM_TYPE_2D = 0 | Two-dimensional video.<br><!--Device-OH_VIDEO_DIM_TYPE_2D = 0--><!--Device-OH_VIDEO_DIM_TYPE_2D = 0-End--> |
| OH_VIDEO_DIM_TYPE_3D_SBS | Three-dimensional video, format: left and right.<br><!--Device-OH_VIDEO_DIM_TYPE_3D_SBS--><!--Device-OH_VIDEO_DIM_TYPE_3D_SBS-End--> |
| OH_VIDEO_DIM_TYPE_3D_TAB | Three-dimensional video, format: up and down.<br><!--Device-OH_VIDEO_DIM_TYPE_3D_TAB--><!--Device-OH_VIDEO_DIM_TYPE_3D_TAB-End--> |
| OH_VIDEO_DIM_TYPE_BUTT | Invalid video dimension type.<br><!--Device-OH_VIDEO_DIM_TYPE_BUTT--><!--Device-OH_VIDEO_DIM_TYPE_BUTT-End--> |

### OH_NativeBuffer_3D_MetadataKey

```c
enum OH_NativeBuffer_3D_MetadataKey
```

**Description**

3D metadata attribute enumeration of the NativeBuffer.

<!--Device-enum OH_NativeBuffer_3D_MetadataKey--><!--Device-enum OH_NativeBuffer_3D_MetadataKey-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 26.0.0

| Enum item | Description |
| -- | -- |
| OH_VIDEO_DIM_TYPE | NativeBuffer video dimension type. For details about the value range, see OH_NativeBuffer_VideoDimensionType.<br><!--Device-OH_VIDEO_DIM_TYPE--><!--Device-OH_VIDEO_DIM_TYPE-End--> |


