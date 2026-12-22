# OH_AudioSuite_ResourceFileInfo（系统接口）

```c
typedef struct OH_AudioSuite_ResourceFileInfo {...} OH_AudioSuite_ResourceFileInfo
```

## 概述

定义待安装的资源文件。

<!--Device-struct OH_AudioSuite_ResourceFileInfo {...}--><!--Device-struct OH_AudioSuite_ResourceFileInfo {...}-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**相关模块：** [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

**所在头文件：** [native_audio_suite_base.h（系统接口）](capi-native-audio-suite-base-h-sys.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| char fileName[OH_AUDIO_SUITE_RESOURCE_FILE_NAME_MAX_LEN] | 资源文件名，不得包含路径分隔符。<br>**起始版本：** 26.1.0<br><!--Device-char fileName[OH_AUDIO_SUITE_RESOURCE_FILE_NAME_MAX_LEN]--><!--Device-char fileName[OH_AUDIO_SUITE_RESOURCE_FILE_NAME_MAX_LEN]-End--> |
| int32_t fd | 资源文件的文件描述符。<br>**起始版本：** 26.1.0<br><!--Device-int32_t fd--><!--Device-int32_t fd-End--> |
| int64_t fileSize | 资源文件的大小，单位为字节（Byte）。<br>**起始版本：** 26.1.0<br><!--Device-int64_t fileSize--><!--Device-int64_t fileSize-End--> |


