# AudioCapturerOptions（系统接口）

```TypeScript
interface AudioCapturerOptions
```

音频采集器选项信息。

**起始版本：** 8

<!--Device-audio-interface AudioCapturerOptions--><!--Device-audio-interface AudioCapturerOptions-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

## 导入模块

```TypeScript
import { audio } from '@kit.AudioKit';
```

## actualUsingAppTokenId

```TypeScript
actualUsingAppTokenId?: number
```

实际使用该录音流的应用TokenId，用于在点亮麦克风隐私指示器时，显示正确的应用信息。如果未指定该字段，默认使用调用方应用的TokenId。设置该字段时，调用方必须具有ohos.permission.AUDIO_USER_MICROPHONE_INDICATOR权限，否则[createAudioCapturer](arkts-audio-audio-createaudiocapturer-f.md)失败。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AudioCapturerOptions-actualUsingAppTokenId?: int--><!--Device-AudioCapturerOptions-actualUsingAppTokenId?: int-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**系统接口：** 此接口为系统接口。

## playbackCaptureUid

```TypeScript
playbackCaptureUid?: number
```

应用UID，用于音视频通话播放采集。

此参数仅在[AudioCapturerOptions](./arkts-apis-audio-i.md#audiocaptureroptions).playbackCaptureMode设置为[AudioPlaybackCaptureMode](arkts-audio-audio-audioplaybackcapturemode-e.md).MODE_ONLY_VOIP时生效。在其他模式下，此参数将被忽略。

SystemCapability.Multimedia.Audio.PlaybackCapture

**类型：** number

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AudioCapturerOptions-playbackCaptureUid?: int--><!--Device-AudioCapturerOptions-playbackCaptureUid?: int-End-->

**系统能力：** SystemCapability.Multimedia.Audio.PlaybackCapture

**系统接口：** 此接口为系统接口。

## preferredInputDevice

```TypeScript
preferredInputDevice?: AudioDeviceDescriptor
```

当前音频采集器的偏好输入设备。偏好设备必须为输入设备，且音频采集器的录音源类型必须为[SourceType.SOURCE_TYPE_VOICE_RECOGNITION](arkts-audio-audio-sourcetype-e.md#source_type_voice_recognition)或[SourceType.SOURCE_TYPE_VOICE_TRANSCRIPTION](arkts-audio-audio-sourcetype-e-sys.md#source_type_voice_transcription)，否则此参数将被忽略。在API26.1.0版本，新增支持[SourceType.SOURCE_TYPE_AI_CONVERSATION](arkts-audio-audio-sourcetype-e.md#source_type_ai_conversation)录音源类型。若调用者未指定设备，系统会自动为音频采集器选择录音设备。当调用者指定偏好设备创建录音流时：
1. 若设备在线，当前音频采集器可使用该设备录音；若运行过程中偏好设备离线，系统会自动选择一个其他录音设备。
2. 若设备离线，系统会自动选择一个其他录音设备；若运行过程中偏好设备上线，可以切换到该偏好设备进行录音。
调用者还可通过[AudioCapturer.getCurrentAudioCapturerChangeInfo](arkts-audio-audio-audiocapturer-i.md#getcurrentaudiocapturerchangeinfo)查询当前正在使用的设备。

**类型：** [AudioDeviceDescriptor](arkts-audio-audio-audiodevicedescriptor-i.md)

**起始版本：** 22

<!--Device-AudioCapturerOptions-preferredInputDevice?: AudioDeviceDescriptor--><!--Device-AudioCapturerOptions-preferredInputDevice?: AudioDeviceDescriptor-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**系统接口：** 此接口为系统接口。
