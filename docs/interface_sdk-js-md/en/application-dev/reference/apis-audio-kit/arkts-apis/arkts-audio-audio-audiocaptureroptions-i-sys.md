# AudioCapturerOptions (System API)

```TypeScript
interface AudioCapturerOptions
```

Describes audio capturer configurations.

**Since:** 8

<!--Device-audio-interface AudioCapturerOptions--><!--Device-audio-interface AudioCapturerOptions-End-->

**System capability:** SystemCapability.Multimedia.Audio.Capturer

## Modules to Import

```TypeScript
import { audio } from '@kit.AudioKit';
```

## actualUsingAppTokenId

```TypeScript
actualUsingAppTokenId?: number
```

The token ID of the application that actually uses the audio capturer stream, used to display the correct application information when the microphone privacy indicator is turned on. If this field is not specified, the caller application's token ID is used by default. When this field is set, the caller must have the ohos.permission.AUDIO_USER_MICROPHONE_INDICATOR permission; otherwise [createAudioCapturer](arkts-audio-audio-createaudiocapturer-f.md) fails.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioCapturerOptions-actualUsingAppTokenId?: int--><!--Device-AudioCapturerOptions-actualUsingAppTokenId?: int-End-->

**System capability:** SystemCapability.Multimedia.Audio.Capturer

**System API:** This is a system API.

## playbackCaptureUid

```TypeScript
playbackCaptureUid?: number
```

The target application uid for voice/video communication playback capture. This parameter takes effect only when [MODE_ONLY_VOIP](arkts-audio-audio-audioplaybackcapturemode-e-sys.md#mode_only_voip) is set in [playbackCaptureMode](arkts-audio-audio-audiocaptureroptions-i.md#playbackcapturemode). In other playback capture modes, this parameter is ignored. The value should be an integer.

**Type:** number

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioCapturerOptions-playbackCaptureUid?: int--><!--Device-AudioCapturerOptions-playbackCaptureUid?: int-End-->

**System capability:** SystemCapability.Multimedia.Audio.PlaybackCapture

**System API:** This is a system API.

## preferredInputDevice

```TypeScript
preferredInputDevice?: AudioDeviceDescriptor
```

Indicates the preferred input device of the current audio collector. The preference device must be an input device, and the recording source type of the audio collector must be [SourceType.SOURCE_TYPE_VOICE_RECOGNITION](arkts-audio-audio-sourcetype-e.md#source_type_voice_recognition) or [SourceType.SOURCE_TYPE_VOICE_TRANSCRIPTION](arkts-audio-audio-sourcetype-e-sys.md#source_type_voice_transcription). Otherwise, this parameter is ignored. In API 26.1.0, the [SourceType.SOURCE_TYPE_AI_CONVERSATION](arkts-audio-audio-sourcetype-e.md#source_type_ai_conversation) recording source type is supported. If the caller does not specify a device, the system automatically selects a recording device for the audio collector. When the caller specifies a preferred device to create a recording stream: 1. If the device is online, the current audio collector can use the device to record. If the preferred device is offline during operation, the system automatically selects another recording device. 2. If the device is offline, the system will automatically select another recording device. If the preferred device goes online during operation, you can switch to the preferred device for recording. The caller can also use [AudioCapturer.getCurrentAudioCapturerChangeInfo](arkts-audio-audio-audiocapturer-i.md#getcurrentaudiocapturerchangeinfo) to query the device in use. /interface/sdk-js/api/@ohos.multimedia.audio.d.ts

**Type:** [AudioDeviceDescriptor](arkts-audio-audio-audiodevicedescriptor-i.md)

**Since:** 22

<!--Device-AudioCapturerOptions-preferredInputDevice?: AudioDeviceDescriptor--><!--Device-AudioCapturerOptions-preferredInputDevice?: AudioDeviceDescriptor-End-->

**System capability:** SystemCapability.Multimedia.Audio.Capturer

**System API:** This is a system API.
