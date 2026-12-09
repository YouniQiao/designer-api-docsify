# AudioCapturerMicInConfig (System API)

```TypeScript
interface AudioCapturerMicInConfig
```

Describes audio capturer configuration that can capture microphone input (mic-in) audio data before any processing.

**Since:** 23

<!--Device-audio-interface AudioCapturerMicInConfig--><!--Device-audio-interface AudioCapturerMicInConfig-End-->

**System capability:** SystemCapability.Multimedia.Audio.Capturer

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { audio } from '@kit.AudioKit';
```

## actualUsingAppTokenId

```TypeScript
actualUsingAppTokenId?: number
```

The token ID of the application that actually uses the audio capturer stream, used to display the correct application information when the microphone privacy indicator is turned on. If this field is not specified, the caller application's token ID is used by default. When this field is set, the caller must have the ohos.permission.AUDIO_USER_MICROPHONE_INDICATOR permission; otherwise [createMicInAudioCapturer](arkts-audio-audio-createmicinaudiocapturer-f-sys.md) fails.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioCapturerMicInConfig-actualUsingAppTokenId?: int--><!--Device-AudioCapturerMicInConfig-actualUsingAppTokenId?: int-End-->

**System capability:** SystemCapability.Multimedia.Audio.Capturer

**System API:** This is a system API.

## capturerInfo

```TypeScript
capturerInfo: AudioCapturerInfo
```

Capturer attribute information.

**Type:** [AudioCapturerInfo](arkts-audio-audio-audiocapturerinfo-i.md)

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioCapturerMicInConfig-capturerInfo: AudioCapturerInfo--><!--Device-AudioCapturerMicInConfig-capturerInfo: AudioCapturerInfo-End-->

**System capability:** SystemCapability.Multimedia.Audio.Capturer

**System API:** This is a system API.

## ecStreamInfo

```TypeScript
ecStreamInfo?: AudioStreamInfo
```

Stream information that describes echo reference signal. If not set this attribute, the capturer will only record Mic-In audio stream.

**Type:** [AudioStreamInfo](arkts-audio-audio-audiostreaminfo-i.md)

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioCapturerMicInConfig-ecStreamInfo?: AudioStreamInfo--><!--Device-AudioCapturerMicInConfig-ecStreamInfo?: AudioStreamInfo-End-->

**System capability:** SystemCapability.Multimedia.Audio.Capturer

**System API:** This is a system API.

## micInStreamInfo

```TypeScript
micInStreamInfo: AudioStreamInfo
```

Stream information that describes Mic-In audio stream.

**Type:** [AudioStreamInfo](arkts-audio-audio-audiostreaminfo-i.md)

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioCapturerMicInConfig-micInStreamInfo: AudioStreamInfo--><!--Device-AudioCapturerMicInConfig-micInStreamInfo: AudioStreamInfo-End-->

**System capability:** SystemCapability.Multimedia.Audio.Capturer

**System API:** This is a system API.

## preferredInputDevice

```TypeScript
preferredInputDevice?: AudioDeviceDescriptor
```

Indicates the preferred input device of the current audio collector. The preferred device must be an input device, and the recording source type of the audio collector must be [SourceType.SOURCE_TYPE_VOICE_RECOGNITION](arkts-audio-audio-sourcetype-e.md#source_type_voice_recognition), [SourceType.SOURCE_TYPE_VOICE_TRANSCRIPTION](arkts-audio-audio-sourcetype-e-sys.md#source_type_voice_transcription), or [SourceType.SOURCE_TYPE_UNPROCESSED_VOICE_ASSISTANT](arkts-audio-audio-sourcetype-e-sys.md#source_type_unprocessed_voice_assistant). Otherwise, this parameter is ignored. In API 26.1.0, the [SourceType.SOURCE_TYPE_AI_CONVERSATION](arkts-audio-audio-sourcetype-e.md#source_type_ai_conversation) recording source type is supported. If the caller does not specify a device, the system automatically selects a recording device for the audio collector. When the caller specifies a preferred device to create a recording stream: 1. If the device is online, the current audio collector can use the device to record. If the preferred device is offline during operation, the system automatically selects another recording device. 2. If the device is offline, the system will automatically select another recording device. If the preferred device goes online during operation, you can switch to the preferred device for recording. The caller can also use [AudioCapturer.getCurrentAudioCapturerChangeInfo](arkts-audio-audio-audiocapturer-i.md#getcurrentaudiocapturerchangeinfo) to query the device in use.

**Type:** [AudioDeviceDescriptor](arkts-audio-audio-audiodevicedescriptor-i.md)

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioCapturerMicInConfig-preferredInputDevice?: AudioDeviceDescriptor--><!--Device-AudioCapturerMicInConfig-preferredInputDevice?: AudioDeviceDescriptor-End-->

**System capability:** SystemCapability.Multimedia.Audio.Capturer

**System API:** This is a system API.

## processedStreamInfo

```TypeScript
processedStreamInfo?: AudioStreamInfo
```

Stream information that describes the processed audio stream.

**Type:** [AudioStreamInfo](arkts-audio-audio-audiostreaminfo-i.md)

**Since:** 24

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioCapturerMicInConfig-processedStreamInfo?: AudioStreamInfo--><!--Device-AudioCapturerMicInConfig-processedStreamInfo?: AudioStreamInfo-End-->

**System capability:** SystemCapability.Multimedia.Audio.Capturer

**System API:** This is a system API.
