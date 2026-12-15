# @ohos.bluetooth.a2dp(Bluetooth A2DP Module)

The **a2dp** module provides Bluetooth media audio capabilities based on the Advanced Audio Distribution Profile ([A2DP](../../../connectivity/bluetooth/terminology.md#a2dp)), such as obtaining the media playback status and connection status.

**Since:** 10

<!--Device-unnamed-declare namespace a2dp--><!--Device-unnamed-declare namespace a2dp-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { a2dp } from '@kit.ConnectivityKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [createA2dpSnkProfile](arkts-connectivity-a2dp-createa2dpsnkprofile-f.md#createa2dpsnkprofile-1) | Creates an [A2DP Sink](../../../connectivity/bluetooth/terminology.md#a2dp-sink) instance. Through this instance, you can call the methods required when the local device functions as an A2DP Sink device. |
| [createA2dpSrcProfile](arkts-connectivity-a2dp-createa2dpsrcprofile-f.md#createa2dpsrcprofile-1) | Creates an [A2DP Source](../../../connectivity/bluetooth/terminology.md#a2dp-source) instance. Through this instance, you can use the methods provided by the local device when it functions as the A2DP Source device, such as obtaining the audio playback state based on the Bluetooth protocol between the local device and other devices. |

### Interfaces

| Name | Description |
| --- | --- |
| [A2dpSourceProfile](arkts-connectivity-a2dp-a2dpsourceprofile-i.md) | Represents the [A2DP Source](../../../connectivity/bluetooth/terminology.md#a2dp-source) role in A2DP. |
| [CodecInfo](arkts-connectivity-a2dp-codecinfo-i.md) | Defines the codec used by the Bluetooth media audio. |
| [CodecInfoList](arkts-connectivity-a2dp-codecinfolist-i.md) | Defines the capabilities supported by the Bluetooth media audio codec. The bit depth, channel mode, sampling rate, bit rate, and frame length supported by different codecs are related to the capabilities of the audio receiver device. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [A2dpSinkProfile](arkts-connectivity-a2dp-a2dpsinkprofile-i-sys.md) | Represents the [A2DP Sink](../../../connectivity/bluetooth/terminology.md#a2dp-sink) role in A2DP. |
| [A2dpSourceProfile](arkts-connectivity-a2dp-a2dpsourceprofile-i-sys.md) | Represents the [A2DP Source](../../../connectivity/bluetooth/terminology.md#a2dp-source) role in A2DP. |
<!--DelEnd-->

### Types

| Name | Description |
| --- | --- |
| [BaseProfile](arkts-connectivity-a2dp-baseprofile-t.md) | **BaseProfile** class, which provides public capabilities such as obtaining the connection status and listening for connection status changes. |

### Enums

| Name | Description |
| --- | --- |
| [CodecBitRate](arkts-connectivity-a2dp-codecbitrate-e.md) | Enumerates the bit rates of the Bluetooth media audio codec. A bit rate indicates the amount of audio data transmitted per unit time, in units of kbit/s. The bit rate affects the audio quality and transmission bandwidth. |
| [CodecBitsPerSample](arkts-connectivity-a2dp-codecbitspersample-e.md) | Enumerates the bit depths of the Bluetooth media codec. A bit depth indicates the number of bits used by the Bluetooth audio signal in the digital representation, in units of bit. It determines the dynamic range and precision that can be represented by each sampling point. |
| [CodecChannelMode](arkts-connectivity-a2dp-codecchannelmode-e.md) | Enumerates the audio channel modes of Bluetooth media audio codec. A channel mode indicates the number of independent spatial signal paths during audio playback. It affects the stereo effect and spatial positioning of the audio. |
| [CodecFrameLength](arkts-connectivity-a2dp-codecframelength-e.md) | Enumerates frame lengths of the Bluetooth media audio codec. A frame length indicates the playback duration of an audio frame, in ms. The frame length affects the audio transmission delay and efficiency. |
| [CodecSampleRate](arkts-connectivity-a2dp-codecsamplerate-e.md) | Enumerates the sampling rates of the Bluetooth media audio codec. A sampling rate indicates the number of times that Bluetooth audio is sampled per second, in units of Hz. It affects the audio quality and transmission efficiency. |
| [CodecType](arkts-connectivity-a2dp-codectype-e.md) | Enumerates the Bluetooth media audio codec types. |
| [PlayingState](arkts-connectivity-a2dp-playingstate-e.md) | Enumerates the Bluetooth media audio playback states. |
