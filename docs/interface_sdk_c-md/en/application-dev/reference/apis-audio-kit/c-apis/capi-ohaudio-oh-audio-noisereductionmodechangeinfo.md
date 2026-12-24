# OH_Audio_NoiseReductionModeChangeInfo

```c
typedef struct OH_Audio_NoiseReductionModeChangeInfo {...} OH_Audio_NoiseReductionModeChangeInfo
```

## Overview

Describes the information of noise reduction mode changes. This struct is used as the parameter of [OH_AudioCapturer_OnNoiseReductionModeChangeCallback](capi-native-audiocapturer-h.md#oh_audiocapturer_onnoisereductionmodechangecallback).<br> Version control: The caller must set **structSize** to **sizeof(OH_Audio_NoiseReductionModeChangeInfo)** before passing the struct to the framework.<br> Use case: When the noise reduction mode of a recording stream changes, this struct carries the new noise reduction mode and the change reason.

<!--Device-struct OH_Audio_NoiseReductionModeChangeInfo {...}--><!--Device-struct OH_Audio_NoiseReductionModeChangeInfo {...}-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Related module**: [OHAudio](capi-audio-kit-ohaudio.md)

**Header file**: [native_audiocapturer.h](capi-native-audiocapturer-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| uint32_t structSize | Structure size (bytes). The caller must initialize this field, for example, info.structSize = sizeof(OH_Audio_NoiseReductionModeChangeInfo). The framework uses this field to determine the structure version used by the invoker.<br>**Since**: 26.1.0<br><!--Device-uint32_t structSize--><!--Device-uint32_t structSize-End--> |
| OH_AudioNoiseReductionMode noiseReductionMode | Indicates the current noise reduction mode. The default value is [AUDIO_NOISE_REDUCTION_MODE_FIDELITY](capi-native-audio-common-h.md#oh_audionoisereductionmode).<br>**Since**: 26.1.0<br><!--Device-OH_AudioNoiseReductionMode noiseReductionMode--><!--Device-OH_AudioNoiseReductionMode noiseReductionMode-End--> |
| OH_Audio_NoiseReductionModeChangeReason reason | Indicates the reason for changing the noise reduction mode.<br>**Since**: 26.1.0<br><!--Device-OH_Audio_NoiseReductionModeChangeReason reason--><!--Device-OH_Audio_NoiseReductionModeChangeReason reason-End--> |


