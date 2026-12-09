# SourceType

```TypeScript
enum SourceType
```

Enumerates the types of audio streams captured.

**Since:** 8

<!--Device-audio-enum SourceType--><!--Device-audio-enum SourceType-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_AI_CONVERSATION

```TypeScript
SOURCE_TYPE_AI_CONVERSATION = 23
```

Audio source of the AI conversation recording. For [SOURCE_TYPE_VOICE_RECOGNITION](#source_type_voice_recognition) of the same voice type, delay is considered first in the recording policy. When a wireless headset is used, the system preferentially selects the local microphone as the recording device. It is recommended that the microphone be used in half duplex scenarios for single speech recognition, such as voice input and voice translation. The recording policy of the AI dialog type preferentially considers the voice dialog interaction experience. The recording device preferentially follows the output device to ensure the echo cancellation effect. It is recommended that the recording policy be used in full duplex scenarios of continuous AI dialogs, such as the AI voice assistant.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-SourceType-SOURCE_TYPE_AI_CONVERSATION = 23--><!--Device-SourceType-SOURCE_TYPE_AI_CONVERSATION = 23-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_CAMCORDER

```TypeScript
SOURCE_TYPE_CAMCORDER = 13
```

Camcorder source type.

**Since:** 13

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-SourceType-SOURCE_TYPE_CAMCORDER = 13--><!--Device-SourceType-SOURCE_TYPE_CAMCORDER = 13-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_INVALID

```TypeScript
SOURCE_TYPE_INVALID = -1
```

Invalid audio source.

**Since:** 8

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-SourceType-SOURCE_TYPE_INVALID = -1--><!--Device-SourceType-SOURCE_TYPE_INVALID = -1-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_LIVE

```TypeScript
SOURCE_TYPE_LIVE = 17
```

Live broadcast source type.

**Since:** 20

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-SourceType-SOURCE_TYPE_LIVE = 17--><!--Device-SourceType-SOURCE_TYPE_LIVE = 17-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_MIC

```TypeScript
SOURCE_TYPE_MIC = 0
```

Mic source.

**Since:** 8

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-SourceType-SOURCE_TYPE_MIC = 0--><!--Device-SourceType-SOURCE_TYPE_MIC = 0-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_UNPROCESSED

```TypeScript
SOURCE_TYPE_UNPROCESSED = 14
```

Unprocessed source type.

**Since:** 14

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-SourceType-SOURCE_TYPE_UNPROCESSED = 14--><!--Device-SourceType-SOURCE_TYPE_UNPROCESSED = 14-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_VOICE_COMMUNICATION

```TypeScript
SOURCE_TYPE_VOICE_COMMUNICATION = 7
```

Voice communication source. (The 3A algorithm is not enabled if recording is started independently. It is enabled when the AudioRenderer of the [STREAM_USAGE_VOICE_COMMUNICATION](arkts-audio-audio-streamusage-e.md) or [STREAM_USAGE_VIDEO_COMMUNICATION](arkts-audio-audio-streamusage-e.md) type is also used to start playback.)

**Since:** 8

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-SourceType-SOURCE_TYPE_VOICE_COMMUNICATION = 7--><!--Device-SourceType-SOURCE_TYPE_VOICE_COMMUNICATION = 7-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_VOICE_MESSAGE

```TypeScript
SOURCE_TYPE_VOICE_MESSAGE = 10
```

Voice message source.

**Since:** 12

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-SourceType-SOURCE_TYPE_VOICE_MESSAGE = 10--><!--Device-SourceType-SOURCE_TYPE_VOICE_MESSAGE = 10-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_VOICE_RECOGNITION

```TypeScript
SOURCE_TYPE_VOICE_RECOGNITION = 1
```

Audio source of the speech recognition recording. This type of recording policy preferentially considers the delay. When a wireless headset is used, the system preferentially selects the local microphone as the recording device. It is recommended that the microphone be used in half duplex scenarios for single speech recognition, such as voice input and voice translation. Since API version 26.1.0, [SOURCE_TYPE_AI_CONVERSATION](#source_type_ai_conversation) is recommended for full duplex scenarios of continuous voice conversations, such as AI voice assistants. The recording device selection policy is preferentially based on the output device, which has better echo cancellation effect.

**Since:** 9

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-SourceType-SOURCE_TYPE_VOICE_RECOGNITION = 1--><!--Device-SourceType-SOURCE_TYPE_VOICE_RECOGNITION = 1-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

## SOURCE_TYPE_PLAYBACK_CAPTURE

```TypeScript
SOURCE_TYPE_PLAYBACK_CAPTURE = 2
```

Playback capture source type.

**Since:** 10

**Deprecated since:** 12

**Substitutes:** OH_AVScreenCapture in native interface.

<!--Device-SourceType-SOURCE_TYPE_PLAYBACK_CAPTURE = 2--><!--Device-SourceType-SOURCE_TYPE_PLAYBACK_CAPTURE = 2-End-->

**System capability:** SystemCapability.Multimedia.Audio.PlaybackCapture
