# OH_Audio_NoiseReductionModeChangeInfo

```c
typedef struct OH_Audio_NoiseReductionModeChangeInfo {...} OH_Audio_NoiseReductionModeChangeInfo
```

## 概述

降噪模式变更信息。 该结构体作为[OH_AudioCapturer_OnNoiseReductionModeChangeCallback](capi-native-audiocapturer-h.md#oh_audiocapturer_onnoisereductionmodechangecallback)回调的参数。<br> <b>版本控制：</b> 调用者必须将structSize设置为sizeof(OH_Audio_NoiseReductionModeChangeInfo)后，再将该结构体传递给框架。<br> 使用场景：当录音流的降噪模式发生变更时，该结构体携带最新的降噪模式和变更原因。

<!--Device-struct OH_Audio_NoiseReductionModeChangeInfo {...}--><!--Device-struct OH_Audio_NoiseReductionModeChangeInfo {...}-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**相关模块：** [OHAudio](capi-audio-kit-ohaudio.md)

**所在头文件：** [native_audiocapturer.h](capi-native-audiocapturer-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint32_t structSize | 结构体大小（字节）。调用者必须初始化该字段（如：info.structSize = sizeof(OH_Audio_NoiseReductionModeChangeInfo)）。 框架通过该字段判断调用者使用的结构体版本。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t structSize--><!--Device-uint32_t structSize-End--> |
| OH_AudioNoiseReductionMode noiseReductionMode | 当前降噪模式。默认值为[AUDIO_NOISE_REDUCTION_MODE_FIDELITY](capi-native-audio-common-h.md#oh_audionoisereductionmode)。<br>**起始版本：** 26.1.0<br><!--Device-OH_AudioNoiseReductionMode noiseReductionMode--><!--Device-OH_AudioNoiseReductionMode noiseReductionMode-End--> |
| OH_Audio_NoiseReductionModeChangeReason reason | 降噪模式变更原因。<br>**起始版本：** 26.1.0<br><!--Device-OH_Audio_NoiseReductionModeChangeReason reason--><!--Device-OH_Audio_NoiseReductionModeChangeReason reason-End--> |


