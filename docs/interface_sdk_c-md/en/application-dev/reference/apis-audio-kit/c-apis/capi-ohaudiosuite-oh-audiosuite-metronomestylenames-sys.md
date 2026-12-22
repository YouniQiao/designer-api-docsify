# OH_AudioSuite_MetronomeStyleNames(System API)

```c
typedef struct OH_AudioSuite_MetronomeStyleNames {...} OH_AudioSuite_MetronomeStyleNames
```

## Overview

Defines a list of metronome style names. The style name list is obtained through [OH_AudioSuite_GetSupportedMetronomeStyles()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_getsupportedmetronomestyles).

<!--Device-struct OH_AudioSuite_MetronomeStyleNames {...}--><!--Device-struct OH_AudioSuite_MetronomeStyleNames {...}-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Related module**: [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

**Header file**: [native_audio_suite_base.h(System API)](capi-native-audio-suite-base-h-sys.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| uint32_t styleCount | Actual number of styles, that is, the number of valid elements in styleNames. The value range is [0, OH_AUDIO_SUITE_METRONOME_STYLE_MAX_COUNT].<br>**Since**: 26.1.0<br><!--Device-uint32_t styleCount--><!--Device-uint32_t styleCount-End--> |
| char styleNames[OH_AUDIO_SUITE_METRONOME_STYLE_MAX_COUNT][OH_AUDIO_SUITE_METRONOME_STYLE_NAME_MAX_LEN] | Style name list. Each line contains a style name.<br>**Since**: 26.1.0<br><!--Device-char styleNames[OH_AUDIO_SUITE_METRONOME_STYLE_MAX_COUNT][OH_AUDIO_SUITE_METRONOME_STYLE_NAME_MAX_LEN]--><!--Device-char styleNames[OH_AUDIO_SUITE_METRONOME_STYLE_MAX_COUNT][OH_AUDIO_SUITE_METRONOME_STYLE_NAME_MAX_LEN]-End--> |


