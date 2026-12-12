# OH_Audio_AccessoryOutputStream

```c
typedef struct OH_Audio_AccessoryOutputStream OH_Audio_AccessoryOutputStream
```

## Overview

Declare the audio accessory output stream.<br> The output stream represents a virtual audio rendering sink. When an application plays audio that is routed to a connected virtual output accessory. The framework opens the output stream and passes the callbacks declared in [native_audio_accessory_output_stream_manager.h](capi-native-audio-accessory-output-stream-manager-h.md) to push the playback frames to the accessory. The callback declared in pushes the playback frame to the accessory.

<!--Device-typedef struct OH_Audio_AccessoryOutputStream OH_Audio_AccessoryOutputStream--><!--Device-typedef struct OH_Audio_AccessoryOutputStream OH_Audio_AccessoryOutputStream-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Related module**: [OHAudio](capi-audio-kit-ohaudio.md)

**Header file**: [native_audio_accessory_common.h](capi-native-audio-accessory-common-h.md)

