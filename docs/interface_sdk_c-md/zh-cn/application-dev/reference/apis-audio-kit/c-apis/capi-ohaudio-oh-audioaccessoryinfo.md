# OH_AudioAccessoryInfo

```c
typedef struct OH_AudioAccessoryInfo {...} OH_AudioAccessoryInfo
```

## 概述

定义音频配件的基本信息。<br>调用方在将此结构体传递给系统之前，需将structSize设置为sizeof(OH_AudioAccessoryInfo)。

<!--Device-typedef struct OH_AudioAccessoryInfo {...} OH_AudioAccessoryInfo--><!--Device-typedef struct OH_AudioAccessoryInfo {...} OH_AudioAccessoryInfo-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.0.0

**相关模块：** [OHAudio](capi-audio-kit-ohaudio.md)

**所在头文件：** [native_audio_accessory_common.h](capi-native-audio-accessory-common-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint32_t structSize | 结构体大小，单位为字节（Byte）。<br>调用方需初始化此字段。<br>系统通过此字段校验结构体大小。<br>**起始版本：** 26.0.0<br><!--Device-uint32_t structSize--><!--Device-uint32_t structSize-End--> |
| const char \*accessoryName | 配件名称（外部音频设备名称），用于UX展示。<br>系统会对此字段进行深拷贝。<br>**起始版本：** 26.0.0<br><!--Device-const char *accessoryName--><!--Device-const char *accessoryName-End--> |
| const char \*manufacturer | 制造商名称。<br>系统会对此字段进行深拷贝。<br>**起始版本：** 26.0.0<br><!--Device-const char *manufacturer--><!--Device-const char *manufacturer-End--> |
| const char \*modelNumber | 型号编号。<br>系统会对此字段进行深拷贝。<br>**起始版本：** 26.0.0<br><!--Device-const char *modelNumber--><!--Device-const char *modelNumber-End--> |
| const char \*macAddress | 配件MAC地址。<br>系统会对此字段进行深拷贝。<br>**起始版本：** 26.0.0<br><!--Device-const char *macAddress--><!--Device-const char *macAddress-End--> |
| [OH_AudioAccessoryType](capi-native-audio-accessory-common-h.md#oh_audioaccessorytype) type | 配件连接类型。<br>**起始版本：** 26.0.0<br><!--Device-OH_AudioAccessoryType type--><!--Device-OH_AudioAccessoryType type-End--> |
| bool isUnidirectional | 标识配件是否为单向音频设备。true表示单向设备，false表示双向设备。<br>**起始版本：** 26.0.0<br><!--Device-bool isUnidirectional--><!--Device-bool isUnidirectional-End--> |


