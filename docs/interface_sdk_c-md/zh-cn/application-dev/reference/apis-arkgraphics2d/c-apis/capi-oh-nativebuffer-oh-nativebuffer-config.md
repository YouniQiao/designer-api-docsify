# OH_NativeBuffer_Config

```c
typedef struct OH_NativeBuffer_Config {...} OH_NativeBuffer_Config
```

## 概述

OH_NativeBuffer的属性配置，用于申请新的OH_NativeBuffer实例或查询现有实例的相关属性。

<!--Device-typedef struct OH_NativeBuffer_Config {...} OH_NativeBuffer_Config--><!--Device-typedef struct OH_NativeBuffer_Config {...} OH_NativeBuffer_Config-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 9

**相关模块：** [OH_NativeBuffer](capi-arkgraphics2d-oh-nativebuffer.md)

**所在头文件：** [native_buffer.h](capi-native-buffer-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| int32_t width | 宽度（像素）。<br><!--Device-int32_t width--><!--Device-int32_t width-End--> |
| int32_t height | 高度（像素）。<br><!--Device-int32_t height--><!--Device-int32_t height-End--> |
| int32_t format | 像素格式，具体可参见[OH_NativeBuffer_Format](capi-buffer-common-h.md#oh_nativebuffer_format)枚举。<br><!--Device-int32_t format--><!--Device-int32_t format-End--> |
| int32_t usage | buffer的用途说明，具体可参见[OH_NativeBuffer_Usage](capi-native-buffer-h.md#oh_nativebuffer_usage)枚举。<br><!--Device-int32_t usage--><!--Device-int32_t usage-End--> |
| int32_t stride | 输出参数。本地窗口缓冲区步幅，单位为Byte。<br>**起始版本：** 10<br><!--Device-int32_t stride--><!--Device-int32_t stride-End--> |


