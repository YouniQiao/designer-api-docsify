# OH_AudioSuite_ConverterOutputInfo(System API)

```c
typedef struct OH_AudioSuite_ConverterOutputInfo {...} OH_AudioSuite_ConverterOutputInfo
```

## Overview

Defines the output data structure for receiving audio conversion results. This structure is used to receive audio data after format conversion in direct processing mode. The direct processing mode refers to the processing mode in which the input data is transferred directly(not in callback mode).

<!--Device-struct OH_AudioSuite_ConverterOutputInfo {...}--><!--Device-struct OH_AudioSuite_ConverterOutputInfo {...}-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Related module**: [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

**Header file**: [native_audio_converter.h(System API)](capi-native-audio-converter-h-sys.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| void \*data | Pointer to the output audio data buffer, which is allocated by the caller. The conversion results are written to this buffer. The specific data type is determined by the sampling format [OH_Audio_SampleFormat](capi-native-audio-suite-base-h.md#oh_audio_sampleformat). Must remain valid during a call to [OH_AudioSuite_ConverterDirectProcess()](capi-native-audio-converter-h-sys.md#oh_audiosuite_converterdirectprocess). Cannot be NULL.<br>**Since**: 26.1.0<br><!--Device-void *data--><!--Device-void *data-End--> |
| uint32_t size | Output buffer capacity, in bytes. The value must be greater than 0.<br>**Since**: 26.1.0<br><!--Device-uint32_t size--><!--Device-uint32_t size-End--> |
| uint32_t writeSize | [out] Size of data actually written to the output buffer, in bytes. No initialization is required before this API is called. If the call fails, no content is written.<br>**Since**: 26.1.0<br><!--Device-uint32_t writeSize--><!--Device-uint32_t writeSize-End--> |


