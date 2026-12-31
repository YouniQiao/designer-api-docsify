# OH_AudioSuite_ConverterInputInfo(System API)

```c
typedef struct OH_AudioSuite_ConverterInputInfo {...} OH_AudioSuite_ConverterInputInfo
```

## Overview

Defines the input data struct of the audio converter.

<!--Device-struct OH_AudioSuite_ConverterInputInfo {...}--><!--Device-struct OH_AudioSuite_ConverterInputInfo {...}-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Related module**: [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

**Header file**: [native_audio_converter.h(System API)](capi-native-audio-converter-h-sys.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| const void \*data | Pointer to the input audio data buffer, which points to the original audio data and is allocated by the caller. The data type is determined by the sampling format [OH_Audio_SampleFormat](capi-native-audio-suite-base-h.md#oh_audio_sampleformat). Must remain valid during a call to [OH_AudioSuite_ConverterDirectProcess()](capi-native-audio-converter-h-sys.md#oh_audiosuite_converterdirectprocess). Cannot be NULL.<br>**Since**: 26.1.0<br><!--Device-const void *data--><!--Device-const void *data-End--> |
| uint32_t size | Number of bytes of the input audio data, that is, the length of the valid input data. Must be greater than 0 and must be an integer multiple of the minimum number of input bytes returned by [OH_AudioSuite_ConverterGetMinInOutSizes()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertergetmininoutsizes).<br>**Since**: 26.1.0<br><!--Device-uint32_t size--><!--Device-uint32_t size-End--> |


