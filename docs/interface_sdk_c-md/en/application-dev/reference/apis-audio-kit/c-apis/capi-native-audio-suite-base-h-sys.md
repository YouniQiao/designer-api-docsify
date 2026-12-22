# native_audio_suite_base.h(System API)

## Overview

Declare underlying data structure.

**Library**: libohaudiosuite.so

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 22

**System API:** This is a system API.

**Related module**: [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AudioSuite_SystemNodeFormat(System API)](capi-ohaudiosuite-oh-audiosuite-systemnodeformat-sys.md) | OH_AudioSuite_SystemNodeFormat | Define the audio format info structure, used to describe basic audio format for system node.<br>**System API:** This is a system API. |
| [OH_AudioSuite_MetaFrame(System API)](capi-ohaudiosuite-oh-audiosuite-metaframe-sys.md) | OH_AudioSuite_MetaFrame | Define the audio meta data frame structure. This structure is used to pass audio data and meta data together.<br>**System API:** This is a system API. |
| [OH_AudioSuite_MetronomeStyleNames(System API)](capi-ohaudiosuite-oh-audiosuite-metronomestylenames-sys.md) | OH_AudioSuite_MetronomeStyleNames | Defines a list of metronome style names. The style name list is obtained through [OH_AudioSuite_GetSupportedMetronomeStyles()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_getsupportedmetronomestyles).<br>**System API:** This is a system API. |
| [OH_AudioSuite_ResourceFileInfo(System API)](capi-ohaudiosuite-oh-audiosuite-resourcefileinfo-sys.md) | OH_AudioSuite_ResourceFileInfo | Define the resource file to be installed.<br>**System API:** This is a system API. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AudioSuite_SystemNodeType(System API)](#oh_audiosuite_systemnodetype) | OH_AudioSuite_SystemNodeType | Define audio node system type.<br>**System API:** This is a system API. |
| [OH_AudioSuite_ResourceType(System API)](#oh_audiosuite_resourcetype) | OH_AudioSuite_ResourceType | Defines the types of resources that can be installed on the audio editing node.<br>**System API:** This is a system API. |

### Macros

| Name | Description |
| -- | -- |
| OH_AUDIO_SUITE_METRONOME_STYLE_NAME_MAX_LEN 128(System API) | Maximum length of a metronome style name, including the terminator, in bytes.<br>**Since**: 26.1.0<br>**System API:** This is a system API. |
| OH_AUDIO_SUITE_METRONOME_STYLE_MAX_COUNT 128(System API) | Maximum number of metronome styles.<br>**Since**: 26.1.0<br>**System API:** This is a system API. |
| OH_AUDIO_SUITE_RESOURCE_FILE_NAME_MAX_LEN 256(System API) | Maximum length of a resource file name, including the terminator. The unit is byte.<br>**Since**: 26.1.0<br>**System API:** This is a system API. |

## Enum type description

### OH_AudioSuite_SystemNodeType

```c
enum OH_AudioSuite_SystemNodeType
```

**Description**

Define audio node system type.

<!--Device-enum OH_AudioSuite_SystemNodeType--><!--Device-enum OH_AudioSuite_SystemNodeType-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

| Enum item | Description |
| -- | -- |
| OH_AUDIOSUITE_EFFECT_NODE_SYSTEM_TYPE_DIALOGUE_ENHANCE = 301 | Dialogue Algo System Effect Node.<br>**Since**: 26.0.0<br><!--Device-OH_AUDIOSUITE_EFFECT_NODE_SYSTEM_TYPE_DIALOGUE_ENHANCE = 301--><!--Device-OH_AUDIOSUITE_EFFECT_NODE_SYSTEM_TYPE_DIALOGUE_ENHANCE = 301-End--> |
| OH_AUDIOSUITE_EFFECT_NODE_SYSTEM_TYPE_VOICE_BEAUTIFIER = 302 | Voice Beautifier System Effect Node.<br>**Since**: 26.0.0<br><!--Device-OH_AUDIOSUITE_EFFECT_NODE_SYSTEM_TYPE_VOICE_BEAUTIFIER = 302--><!--Device-OH_AUDIOSUITE_EFFECT_NODE_SYSTEM_TYPE_VOICE_BEAUTIFIER = 302-End--> |
| OH_AUDIOSUITE_EFFECT_NODE_SYSTEM_TYPE_METRONOME = 303 | The metronome effect node.<br>**Since**: 26.1.0<br><!--Device-OH_AUDIOSUITE_EFFECT_NODE_SYSTEM_TYPE_METRONOME = 303--><!--Device-OH_AUDIOSUITE_EFFECT_NODE_SYSTEM_TYPE_METRONOME = 303-End--> |

### OH_AudioSuite_ResourceType

```c
enum OH_AudioSuite_ResourceType
```

**Description**

Defines the types of resources that can be installed on the audio editing node.

<!--Device-enum OH_AudioSuite_ResourceType--><!--Device-enum OH_AudioSuite_ResourceType-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

| Enum item | Description |
| -- | -- |
| OH_AUDIO_SUITE_RESOURCE_TYPE_METRONOME_DEFAULT = 0 | The metronome default style resource.<br>**Since**: 26.1.0<br><!--Device-OH_AUDIO_SUITE_RESOURCE_TYPE_METRONOME_DEFAULT = 0--><!--Device-OH_AUDIO_SUITE_RESOURCE_TYPE_METRONOME_DEFAULT = 0-End--> |
| OH_AUDIO_SUITE_RESOURCE_TYPE_METRONOME_CUSTOM = 1 | A metronome custom style resource.<br>**Since**: 26.1.0<br><!--Device-OH_AUDIO_SUITE_RESOURCE_TYPE_METRONOME_CUSTOM = 1--><!--Device-OH_AUDIO_SUITE_RESOURCE_TYPE_METRONOME_CUSTOM = 1-End--> |


