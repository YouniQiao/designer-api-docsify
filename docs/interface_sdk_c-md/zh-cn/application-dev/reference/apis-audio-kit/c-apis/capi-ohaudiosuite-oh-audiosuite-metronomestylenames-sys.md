# OH_AudioSuite_MetronomeStyleNames（系统接口）

```c
typedef struct OH_AudioSuite_MetronomeStyleNames {...} OH_AudioSuite_MetronomeStyleNames
```

## 概述

定义节拍器风格名列表。风格名列表通过[OH_AudioSuite_GetSupportedMetronomeStyles()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_getsupportedmetronomestyles)获取。

<!--Device-struct OH_AudioSuite_MetronomeStyleNames {...}--><!--Device-struct OH_AudioSuite_MetronomeStyleNames {...}-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**相关模块：** [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

**所在头文件：** [native_audio_suite_base.h（系统接口）](capi-native-audio-suite-base-h-sys.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint32_t styleCount | 实际风格数，即styleNames中的有效元素个数。取值范围为[0, OH_AUDIO_SUITE_METRONOME_STYLE_MAX_COUNT]。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t styleCount--><!--Device-uint32_t styleCount-End--> |
| char styleNames[OH_AUDIO_SUITE_METRONOME_STYLE_MAX_COUNT][OH_AUDIO_SUITE_METRONOME_STYLE_NAME_MAX_LEN] | 风格名列表，每行一个风格名。<br>**起始版本：** 26.1.0<br><!--Device-char styleNames[OH_AUDIO_SUITE_METRONOME_STYLE_MAX_COUNT][OH_AUDIO_SUITE_METRONOME_STYLE_NAME_MAX_LEN]--><!--Device-char styleNames[OH_AUDIO_SUITE_METRONOME_STYLE_MAX_COUNT][OH_AUDIO_SUITE_METRONOME_STYLE_NAME_MAX_LEN]-End--> |


