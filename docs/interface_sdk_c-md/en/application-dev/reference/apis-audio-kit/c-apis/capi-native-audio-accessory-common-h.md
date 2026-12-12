# native_audio_accessory_common.h

## Overview

Declare common types for external audio accessory device interfaces.

**Library**: libohaudio.so

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.0.0

**Related module**: [OHAudio](capi-audio-kit-ohaudio.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AudioAccessoryInfo](capi-ohaudio-oh-audioaccessoryinfo.md) | OH_AudioAccessoryInfo | Defines the basic information of an audio accessory.<br> <b>Version Control:</b> Callers MUST set structSize to sizeof(OH_AudioAccessoryInfo) before passing this structure to the framework. |
| [OH_AudioAccessoryNoiseReductionCapability](capi-ohaudio-oh-audioaccessorynoisereductioncapability.md) | OH_AudioAccessoryNoiseReductionCapability | Defines the noise reduction capability of an audio accessory. |
| [OH_AudioAccessoryCapabilities](capi-ohaudio-oh-audioaccessorycapabilities.md) | OH_AudioAccessoryCapabilities | Defines the capabilities of an audio accessory.<br> <b>Version Control:</b> Callers MUST set structSize to sizeof(OH_AudioAccessoryCapabilities). |
| [OH_AudioAccessoryManager](capi-ohaudio-oh-audioaccessorymanager.md) | OH_AudioAccessoryManager | Declare the audio accessory manager. |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) | OH_AudioAccessory | Declare the audio accessory. |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) | OH_AudioAccessoryInputStream | Declare the audio accessory input stream. |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) | OH_Audio_AccessoryOutputStream | Declare the audio accessory output stream.<br> The output stream represents a virtual audio rendering sink. When an application plays audio that is routed to a connected virtual output accessory. The framework opens the output stream and passes the callbacks declared in [native_audio_accessory_output_stream_manager.h](capi-native-audio-accessory-output-stream-manager-h.md) to push the playback frames to the accessory. The callback declared in pushes the playback frame to the accessory. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AudioAccessoryType](#oh_audioaccessorytype) | OH_AudioAccessoryType | Enumerates audio accessory connection types. |
| [OH_Audio_AccessoryDmDeviceType](#oh_audio_accessorydmdevicetype) | OH_Audio_AccessoryDmDeviceType | Enumerates the Distributed Device Management (DM) device types for audio accessories.<br> Use this type when an accessory is associated with a Distributed Device Management (DM) device to help the framework with audio routing and accessory management in a distributed scenario. |

## Enum type description

### OH_AudioAccessoryType

```c
enum OH_AudioAccessoryType
```

**Description**

Enumerates audio accessory connection types.

<!--Device-enum OH_AudioAccessoryType--><!--Device-enum OH_AudioAccessoryType-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.0.0

| Enum item | Description |
| -- | -- |
| AUDIO_ACCESSORY_TYPE_BT_SPP = 1 | Connection of the Bluetooth Serial Port Profile (SPP).<br>**Since**: 26.0.0<br><!--Device-AUDIO_ACCESSORY_TYPE_BT_SPP = 1--><!--Device-AUDIO_ACCESSORY_TYPE_BT_SPP = 1-End--> |
| AUDIO_ACCESSORY_TYPE_WLAN = 2 | WLAN (Wi-Fi) connection.<br>**Since**: 26.1.0<br><!--Device-AUDIO_ACCESSORY_TYPE_WLAN = 2--><!--Device-AUDIO_ACCESSORY_TYPE_WLAN = 2-End--> |

### OH_Audio_AccessoryDmDeviceType

```c
enum OH_Audio_AccessoryDmDeviceType
```

**Description**

Enumerates the Distributed Device Management (DM) device types for audio accessories.<br> Use this type when an accessory is associated with a Distributed Device Management (DM) device to help the framework with audio routing and accessory management in a distributed scenario.

<!--Device-enum OH_Audio_AccessoryDmDeviceType--><!--Device-enum OH_Audio_AccessoryDmDeviceType-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_AUDIO_ACCESSORY_DM_DEVICE_TYPE_INVALID = 0 | Invalid device type. The accessory is not associated with any distributed devices.<br>**Since**: 26.1.0<br><!--Device-OH_AUDIO_ACCESSORY_DM_DEVICE_TYPE_INVALID = 0--><!--Device-OH_AUDIO_ACCESSORY_DM_DEVICE_TYPE_INVALID = 0-End--> |
| OH_AUDIO_ACCESSORY_DM_DEVICE_TYPE_SMART_DISPLAY = 1 | A smart screen device, such as a TV or tablet that displays output.<br>**Since**: 26.1.0<br><!--Device-OH_AUDIO_ACCESSORY_DM_DEVICE_TYPE_SMART_DISPLAY = 1--><!--Device-OH_AUDIO_ACCESSORY_DM_DEVICE_TYPE_SMART_DISPLAY = 1-End--> |


