# ActiveVolumeTypeAndDeviceInfo（系统接口）

```TypeScript
interface ActiveVolumeTypeAndDeviceInfo
```

活跃音量类型及其对应的设备信息。

**起始版本：** 26.1.0

<!--Device-audio-interface ActiveVolumeTypeAndDeviceInfo--><!--Device-audio-interface ActiveVolumeTypeAndDeviceInfo-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { audio } from '@kit.AudioKit';
```

## activeStreamsVolumeInfo

```TypeScript
activeStreamsVolumeInfo?: ActiveStreamsVolumeInfoArray
```

ActiveStreamsVolumeInfo数组，包含活跃音频流的信息，仅在非分流状态可用。

**类型：** [ActiveStreamsVolumeInfoArray](arkts-audio-audio-activestreamsvolumeinfoarray-t-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ActiveVolumeTypeAndDeviceInfo-activeStreamsVolumeInfo?: ActiveStreamsVolumeInfoArray--><!--Device-ActiveVolumeTypeAndDeviceInfo-activeStreamsVolumeInfo?: ActiveStreamsVolumeInfoArray-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**系统接口：** 此接口为系统接口。

## appUid

```TypeScript
appUid?: number
```

应用的UID，仅在分流状态可用。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ActiveVolumeTypeAndDeviceInfo-appUid?: int--><!--Device-ActiveVolumeTypeAndDeviceInfo-appUid?: int-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**系统接口：** 此接口为系统接口。

## isInSplitCastMode

```TypeScript
isInSplitCastMode: boolean
```

标识是否开启音频分流，true表示当前已开启音频分流；false表示当前未开启音频分流。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ActiveVolumeTypeAndDeviceInfo-isInSplitCastMode: boolean--><!--Device-ActiveVolumeTypeAndDeviceInfo-isInSplitCastMode: boolean-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**系统接口：** 此接口为系统接口。

## minVolumePercentage

```TypeScript
minVolumePercentage: number
```

最小音量百分比（%），取值为整数，取值范围为[0, 100]。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ActiveVolumeTypeAndDeviceInfo-minVolumePercentage: int--><!--Device-ActiveVolumeTypeAndDeviceInfo-minVolumePercentage: int-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**系统接口：** 此接口为系统接口。

## outputDevice

```TypeScript
outputDevice: AudioDeviceDescriptor
```

输出设备信息。

**类型：** [AudioDeviceDescriptor](arkts-audio-audio-audiodevicedescriptor-i.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ActiveVolumeTypeAndDeviceInfo-outputDevice: AudioDeviceDescriptor--><!--Device-ActiveVolumeTypeAndDeviceInfo-outputDevice: AudioDeviceDescriptor-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Device

**系统接口：** 此接口为系统接口。

## volumePercentage

```TypeScript
volumePercentage: number
```

音量百分比（%），取值为整数，取值范围为[0, 100]。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ActiveVolumeTypeAndDeviceInfo-volumePercentage: int--><!--Device-ActiveVolumeTypeAndDeviceInfo-volumePercentage: int-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**系统接口：** 此接口为系统接口。

## volumeType

```TypeScript
volumeType: AudioVolumeType
```

音频音量类型。

**类型：** [AudioVolumeType](arkts-audio-audio-audiovolumetype-e.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ActiveVolumeTypeAndDeviceInfo-volumeType: AudioVolumeType--><!--Device-ActiveVolumeTypeAndDeviceInfo-volumeType: AudioVolumeType-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**系统接口：** 此接口为系统接口。
