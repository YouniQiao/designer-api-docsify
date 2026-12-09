# AudioCapturerMicInConfig（系统接口）

```TypeScript
interface AudioCapturerMicInConfig
```

音频采集器选项信息，可采集未经任何处理的麦克风输入（mic-in）音频数据。

**起始版本：** 23

<!--Device-audio-interface AudioCapturerMicInConfig--><!--Device-audio-interface AudioCapturerMicInConfig-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { audio } from '@kit.AudioKit';
```

## actualUsingAppTokenId

```TypeScript
actualUsingAppTokenId?: number
```

实际使用该录音流的应用TokenId，用于在点亮麦克风隐私指示器时，显示正确的应用信息。如果未指定该字段，默认使用调用方应用的TokenId。设置该字段时，调用方必须具有ohos.permission.AUDIO_USER_MICROPHONE_INDICATOR权限，否则[createMicInAudioCapturer](arkts-audio-audio-createmicinaudiocapturer-f-sys.md)失败。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AudioCapturerMicInConfig-actualUsingAppTokenId?: int--><!--Device-AudioCapturerMicInConfig-actualUsingAppTokenId?: int-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**系统接口：** 此接口为系统接口。

## capturerInfo

```TypeScript
capturerInfo: AudioCapturerInfo
```

音频采集器信息。

**类型：** [AudioCapturerInfo](arkts-audio-audio-audiocapturerinfo-i.md)

**起始版本：** 23

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AudioCapturerMicInConfig-capturerInfo: AudioCapturerInfo--><!--Device-AudioCapturerMicInConfig-capturerInfo: AudioCapturerInfo-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**系统接口：** 此接口为系统接口。

## ecStreamInfo

```TypeScript
ecStreamInfo?: AudioStreamInfo
```

回声消除音频流信息。

若未设置此属性，采集器将仅录制麦克风输入的音频流。

**类型：** [AudioStreamInfo](arkts-audio-audio-audiostreaminfo-i.md)

**起始版本：** 23

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AudioCapturerMicInConfig-ecStreamInfo?: AudioStreamInfo--><!--Device-AudioCapturerMicInConfig-ecStreamInfo?: AudioStreamInfo-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**系统接口：** 此接口为系统接口。

## micInStreamInfo

```TypeScript
micInStreamInfo: AudioStreamInfo
```

麦克风音频流信息。

**类型：** [AudioStreamInfo](arkts-audio-audio-audiostreaminfo-i.md)

**起始版本：** 23

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AudioCapturerMicInConfig-micInStreamInfo: AudioStreamInfo--><!--Device-AudioCapturerMicInConfig-micInStreamInfo: AudioStreamInfo-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**系统接口：** 此接口为系统接口。

## preferredInputDevice

```TypeScript
preferredInputDevice?: AudioDeviceDescriptor
```

当前音频采集器的偏好输入设备。偏好设备必须为输入设备，且音频采集器的录音源类型必须为[SourceType.SOURCE_TYPE_VOICE_RECOGNITION](arkts-audio-audio-sourcetype-e.md#source_type_voice_recognition)、[SourceType.SOURCE_TYPE_VOICE_TRANSCRIPTION](arkts-audio-audio-sourcetype-e-sys.md#source_type_voice_transcription)或[SourceType.SOURCE_TYPE_UNPROCESSED_VOICE_ASSISTANT](arkts-audio-audio-sourcetype-e-sys.md#source_type_unprocessed_voice_assistant)，否则此参数将被忽略。在API26.1.0版本，新增支持[SourceType.SOURCE_TYPE_AI_CONVERSATION](arkts-audio-audio-sourcetype-e.md#source_type_ai_conversation)录音源类型。若调用者未指定设备，系统会自动为音频采集器选择录音设备。当调用者指定偏好设备创建录音流时：
1. 若设备在线，当前音频采集器可使用该设备录音；若运行过程中偏好设备离线，系统会自动选择一个其他录音设备。
2. 若设备离线，系统会自动选择一个其他录音设备；若运行过程中偏好设备上线，可以切换到该偏好设备进行录音。
调用者还可通过[AudioCapturer.getCurrentAudioCapturerChangeInfo](arkts-audio-audio-audiocapturer-i.md#getcurrentaudiocapturerchangeinfo)查询当前正在使用的设备。

**类型：** [AudioDeviceDescriptor](arkts-audio-audio-audiodevicedescriptor-i.md)

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AudioCapturerMicInConfig-preferredInputDevice?: AudioDeviceDescriptor--><!--Device-AudioCapturerMicInConfig-preferredInputDevice?: AudioDeviceDescriptor-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**系统接口：** 此接口为系统接口。

## processedStreamInfo

```TypeScript
processedStreamInfo?: AudioStreamInfo
```

处理后的音频流信息。

**类型：** [AudioStreamInfo](arkts-audio-audio-audiostreaminfo-i.md)

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AudioCapturerMicInConfig-processedStreamInfo?: AudioStreamInfo--><!--Device-AudioCapturerMicInConfig-processedStreamInfo?: AudioStreamInfo-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**系统接口：** 此接口为系统接口。
