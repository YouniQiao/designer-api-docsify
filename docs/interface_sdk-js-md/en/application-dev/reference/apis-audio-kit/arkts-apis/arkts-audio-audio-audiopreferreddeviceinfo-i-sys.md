# AudioPreferredDeviceInfo (System API)

```TypeScript
interface AudioPreferredDeviceInfo
```

Information about the preferred audio device. Contains the preferred device descriptor and the audio distribution status information of the device.

**Since:** 26.1.0

<!--Device-audio-interface AudioPreferredDeviceInfo--><!--Device-audio-interface AudioPreferredDeviceInfo-End-->

**System capability:** SystemCapability.Multimedia.Audio.Device

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { audio } from '@kit.AudioKit';
```

## device

```TypeScript
device: AudioDeviceDescriptor
```

Preferred Device Descriptor.

**Type:** [AudioDeviceDescriptor](arkts-audio-audio-audiodevicedescriptor-i.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioPreferredDeviceInfo-device: AudioDeviceDescriptor--><!--Device-AudioPreferredDeviceInfo-device: AudioDeviceDescriptor-End-->

**System capability:** SystemCapability.Multimedia.Audio.Device

**System API:** This is a system API.

## isInSplitCastMode

```TypeScript
isInSplitCastMode?: boolean
```

Indicates whether the the device is in split playback mode. The value true indicates that device is in split playback mode. The value false indicates that the device is not in split playback mode. The default value is false.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioPreferredDeviceInfo-isInSplitCastMode?: boolean--><!--Device-AudioPreferredDeviceInfo-isInSplitCastMode?: boolean-End-->

**System capability:** SystemCapability.Multimedia.Audio.Device

**System API:** This is a system API.

## splitCastUid

```TypeScript
splitCastUid?: number
```

UID of the traffic distribution application.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioPreferredDeviceInfo-splitCastUid?: int--><!--Device-AudioPreferredDeviceInfo-splitCastUid?: int-End-->

**System capability:** SystemCapability.Multimedia.Audio.Device

**System API:** This is a system API.
