# OH_AudioSuite_ResourceFileInfo(System API)

```c
typedef struct OH_AudioSuite_ResourceFileInfo {...} OH_AudioSuite_ResourceFileInfo
```

## Overview

Define the resource file to be installed.

<!--Device-struct OH_AudioSuite_ResourceFileInfo {...}--><!--Device-struct OH_AudioSuite_ResourceFileInfo {...}-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Related module**: [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

**Header file**: [native_audio_suite_base.h(System API)](capi-native-audio-suite-base-h-sys.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| char fileName[OH_AUDIO_SUITE_RESOURCE_FILE_NAME_MAX_LEN] | Resource file name, which cannot contain the path separator.<br>**Since**: 26.1.0<br><!--Device-char fileName[OH_AUDIO_SUITE_RESOURCE_FILE_NAME_MAX_LEN]--><!--Device-char fileName[OH_AUDIO_SUITE_RESOURCE_FILE_NAME_MAX_LEN]-End--> |
| int32_t fd | File descriptor of the resource file.<br>**Since**: 26.1.0<br><!--Device-int32_t fd--><!--Device-int32_t fd-End--> |
| int64_t fileSize | Size of a resource file, in bytes.<br>**Since**: 26.1.0<br><!--Device-int64_t fileSize--><!--Device-int64_t fileSize-End--> |


