# OH_Audio_AccessoryOutputStream

```c
typedef struct OH_Audio_AccessoryOutputStream OH_Audio_AccessoryOutputStream
```

## 概述

声明音频配件输出流。<br> 输出流表示一个虚拟音频渲染 sink。当应用播放路由到已连接虚拟输出配件的音频时， 框架会打开输出流，并通过 [native_audio_accessory_output_stream_manager.h](capi-native-audio-accessory-output-stream-manager-h.md) 中声明的回调向配件推送播放帧。

<!--Device-typedef struct OH_Audio_AccessoryOutputStream OH_Audio_AccessoryOutputStream--><!--Device-typedef struct OH_Audio_AccessoryOutputStream OH_Audio_AccessoryOutputStream-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**相关模块：** [OHAudio](capi-audio-kit-ohaudio.md)

**所在头文件：** [native_audio_accessory_common.h](capi-native-audio-accessory-common-h.md)

