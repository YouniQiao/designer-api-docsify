# SourceType

```TypeScript
enum SourceType
```

表示录制音频源类型的枚举。

**起始版本：** 8

<!--Device-audio-enum SourceType--><!--Device-audio-enum SourceType-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_AI_CONVERSATION

```TypeScript
SOURCE_TYPE_AI_CONVERSATION = 23
```

AI对话录音的音频源。

同为语音类型的[SOURCE_TYPE_VOICE_RECOGNITION](#source_type_voice_recognition)，录音策略优先考虑时延。在使用无线耳机的情况，系统优先选择本机麦克风作为录音设备，推荐用于语音输入法、语音翻译等单次语音识别的半双工（Half Duplex）场景。而本AI对话类型的录音策略优先考虑语音对话交互体验，录音设备选择优先跟随输出设备，以保障回声消除的效果，推荐用于AI语音助手等AI连续对话的全双工（Full Duplex）场景。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SourceType-SOURCE_TYPE_AI_CONVERSATION = 23--><!--Device-SourceType-SOURCE_TYPE_AI_CONVERSATION = 23-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_CAMCORDER

```TypeScript
SOURCE_TYPE_CAMCORDER = 13
```

录像的音频源。

SystemCapability.Multimedia.Audio.Core

**起始版本：** 13

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SourceType-SOURCE_TYPE_CAMCORDER = 13--><!--Device-SourceType-SOURCE_TYPE_CAMCORDER = 13-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_INVALID

```TypeScript
SOURCE_TYPE_INVALID = -1
```

无效的音频源。

SystemCapability.Multimedia.Audio.Core

**起始版本：** 8

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SourceType-SOURCE_TYPE_INVALID = -1--><!--Device-SourceType-SOURCE_TYPE_INVALID = -1-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_LIVE

```TypeScript
SOURCE_TYPE_LIVE = 17
```

直播场景的音频源，在支持的设备上会提供系统回声消除能力。

SystemCapability.Multimedia.Audio.Core

**起始版本：** 20

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SourceType-SOURCE_TYPE_LIVE = 17--><!--Device-SourceType-SOURCE_TYPE_LIVE = 17-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_MIC

```TypeScript
SOURCE_TYPE_MIC = 0
```

Mic音频源。

SystemCapability.Multimedia.Audio.Core

**起始版本：** 8

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SourceType-SOURCE_TYPE_MIC = 0--><!--Device-SourceType-SOURCE_TYPE_MIC = 0-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_UNPROCESSED

```TypeScript
SOURCE_TYPE_UNPROCESSED = 14
```

麦克风纯净录音的音频源（系统不做任何算法处理）。

SystemCapability.Multimedia.Audio.Core

**起始版本：** 14

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SourceType-SOURCE_TYPE_UNPROCESSED = 14--><!--Device-SourceType-SOURCE_TYPE_UNPROCESSED = 14-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_VOICE_COMMUNICATION

```TypeScript
SOURCE_TYPE_VOICE_COMMUNICATION = 7
```

语音通话场景的音频源。在API版本23之前，单独启动录制不会开启3A算法，需同时使用[STREAM_USAGE_VOICE_COMMUNICATION](arkts-audio-audio-streamusage-e.md#stream_usage_voice_communication)或[STREAM_USAGE_VIDEO_COMMUNICATION](arkts-audio-audio-streamusage-e.md#stream_usage_video_communication)类型播放才会触发开启3A算法。在API版本23及更高的版本中，单独启动此类型的录制，也会开启3A算法。SystemCapability.Multimedia.Audio.Core

**起始版本：** 8

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SourceType-SOURCE_TYPE_VOICE_COMMUNICATION = 7--><!--Device-SourceType-SOURCE_TYPE_VOICE_COMMUNICATION = 7-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_VOICE_MESSAGE

```TypeScript
SOURCE_TYPE_VOICE_MESSAGE = 10
```

短语音消息的音频源。

SystemCapability.Multimedia.Audio.Core

**起始版本：** 12

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SourceType-SOURCE_TYPE_VOICE_MESSAGE = 10--><!--Device-SourceType-SOURCE_TYPE_VOICE_MESSAGE = 10-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_VOICE_RECOGNITION

```TypeScript
SOURCE_TYPE_VOICE_RECOGNITION = 1
```

语音识别录音的音频源。

本类型的录音策略优先考虑时延。在使用无线耳机的情况，系统优先选择本机麦克风作为录音设备，推荐用于语音输入法、语音翻译等单次语音识别的半双工（Half Duplex）场景。从API版本26.1.0开始，对于AI语音助手等连续语音对话的全双工（Full Duplex）场景，更推荐使用[SOURCE_TYPE_AI_CONVERSATION](#source_type_ai_conversation)，其录音设备选择策略优先跟随输出设备，有更佳的回声消除效果。

**起始版本：** 9

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SourceType-SOURCE_TYPE_VOICE_RECOGNITION = 1--><!--Device-SourceType-SOURCE_TYPE_VOICE_RECOGNITION = 1-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_PLAYBACK_CAPTURE

```TypeScript
SOURCE_TYPE_PLAYBACK_CAPTURE = 2
```

播放音频流（内录）录制音频源。

SystemCapability.Multimedia.Audio.PlaybackCapture

从API version 10开始支持，从API version 12开始废弃，建议使用[录屏接口AVScreenCapture](../apis-media-kit/capi-avscreencapture.md)替代。

**起始版本：** 10

**废弃版本：** 12

**替代接口：** OH_AVScreenCapture in native interface.

<!--Device-SourceType-SOURCE_TYPE_PLAYBACK_CAPTURE = 2--><!--Device-SourceType-SOURCE_TYPE_PLAYBACK_CAPTURE = 2-End-->

**系统能力：** SystemCapability.Multimedia.Audio.PlaybackCapture
