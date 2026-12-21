# ActiveVolumeTypeAndDeviceInfo (System API)

```TypeScript
interface ActiveVolumeTypeAndDeviceInfo
```

Active volume type and corresponding device information.

**Since:** 26.1.0

<!--Device-audio-interface ActiveVolumeTypeAndDeviceInfo--><!--Device-audio-interface ActiveVolumeTypeAndDeviceInfo-End-->

**System capability:** SystemCapability.Multimedia.Audio.Volume

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { audio } from '@kit.AudioKit';
```

## activeStreamsVolumeInfo

```TypeScript
activeStreamsVolumeInfo?: ActiveStreamsVolumeInfoArray
```

ActiveStreamsVolumeInfo array, which contains information about active audio streams and is available only in the non-distribution state.

**Type:** [ActiveStreamsVolumeInfoArray](arkts-audio-audio-activestreamsvolumeinfoarray-t-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ActiveVolumeTypeAndDeviceInfo-activeStreamsVolumeInfo?: ActiveStreamsVolumeInfoArray--><!--Device-ActiveVolumeTypeAndDeviceInfo-activeStreamsVolumeInfo?: ActiveStreamsVolumeInfoArray-End-->

**System capability:** SystemCapability.Multimedia.Audio.Volume

**System API:** This is a system API.

## appUid

```TypeScript
appUid?: number
```

UID of the application, which is available only in the traffic distribution state.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ActiveVolumeTypeAndDeviceInfo-appUid?: int--><!--Device-ActiveVolumeTypeAndDeviceInfo-appUid?: int-End-->

**System capability:** SystemCapability.Multimedia.Audio.Volume

**System API:** This is a system API.

## isInSplitCastMode

```TypeScript
isInSplitCastMode: boolean
```

Indicates whether to enable audio distribution. The value true indicates that audio distribution is enabled. false indicates that audio splitting is not enabled.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ActiveVolumeTypeAndDeviceInfo-isInSplitCastMode: boolean--><!--Device-ActiveVolumeTypeAndDeviceInfo-isInSplitCastMode: boolean-End-->

**System capability:** SystemCapability.Multimedia.Audio.Volume

**System API:** This is a system API.

## minVolumePercentage

```TypeScript
minVolumePercentage: number
```

Minimum volume percentage (%). The value is an integer ranging from 0 to 100.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ActiveVolumeTypeAndDeviceInfo-minVolumePercentage: int--><!--Device-ActiveVolumeTypeAndDeviceInfo-minVolumePercentage: int-End-->

**System capability:** SystemCapability.Multimedia.Audio.Volume

**System API:** This is a system API.

## outputDevice

```TypeScript
outputDevice: AudioDeviceDescriptor
```

Output device information.

**Type:** [AudioDeviceDescriptor](arkts-audio-audio-audiodevicedescriptor-i.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ActiveVolumeTypeAndDeviceInfo-outputDevice: AudioDeviceDescriptor--><!--Device-ActiveVolumeTypeAndDeviceInfo-outputDevice: AudioDeviceDescriptor-End-->

**System capability:** SystemCapability.Multimedia.Audio.Device

**System API:** This is a system API.

## volumePercentage

```TypeScript
volumePercentage: number
```

Volume percentage (%). The value is an integer ranging from 0 to 100.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ActiveVolumeTypeAndDeviceInfo-volumePercentage: int--><!--Device-ActiveVolumeTypeAndDeviceInfo-volumePercentage: int-End-->

**System capability:** SystemCapability.Multimedia.Audio.Volume

**System API:** This is a system API.

## volumeType

```TypeScript
volumeType: AudioVolumeType
```

Audio volume type.

**Type:** [AudioVolumeType](arkts-audio-audio-audiovolumetype-e.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ActiveVolumeTypeAndDeviceInfo-volumeType: AudioVolumeType--><!--Device-ActiveVolumeTypeAndDeviceInfo-volumeType: AudioVolumeType-End-->

**System capability:** SystemCapability.Multimedia.Audio.Volume

**System API:** This is a system API.
