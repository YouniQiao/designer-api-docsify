# CodecInfoList

```TypeScript
interface CodecInfoList
```

Defines the capabilities supported by the Bluetooth media audio codec. The bit depth, channel mode, sampling rate, bit rate, and frame length supported by different codecs are related to the capabilities of the audio receiver device.

**Since:** 19

<!--Device-a2dp-interface CodecInfoList--><!--Device-a2dp-interface CodecInfoList-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { a2dp } from '@kit.ConnectivityKit';
```

## codecBitRateArray

```TypeScript
codecBitRateArray: CodecBitRate[]
```

Bit rate capabilities supported by the codec.

**Type:** [CodecBitRate](arkts-connectivity-a2dp-codecbitrate-e.md)[]

**Since:** 19

<!--Device-CodecInfoList-codecBitRateArray: CodecBitRate[]--><!--Device-CodecInfoList-codecBitRateArray: CodecBitRate[]-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## codecBitsPerSampleArray

```TypeScript
codecBitsPerSampleArray: CodecBitsPerSample[]
```

Bit depth capability set supported by the codec.

**Type:** [CodecBitsPerSample](arkts-connectivity-a2dp-codecbitspersample-e.md)[]

**Since:** 19

<!--Device-CodecInfoList-codecBitsPerSampleArray: CodecBitsPerSample[]--><!--Device-CodecInfoList-codecBitsPerSampleArray: CodecBitsPerSample[]-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## codecChannelModeArray

```TypeScript
codecChannelModeArray: CodecChannelMode[]
```

Audio channel mode capabilities supported by the codec.

**Type:** [CodecChannelMode](arkts-connectivity-a2dp-codecchannelmode-e.md)[]

**Since:** 19

<!--Device-CodecInfoList-codecChannelModeArray: CodecChannelMode[]--><!--Device-CodecInfoList-codecChannelModeArray: CodecChannelMode[]-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## codecFrameLengthArray

```TypeScript
codecFrameLengthArray: CodecFrameLength[]
```

Frame length capabilities supported by the codec.

**Type:** [CodecFrameLength](arkts-connectivity-a2dp-codecframelength-e.md)[]

**Since:** 19

<!--Device-CodecInfoList-codecFrameLengthArray: CodecFrameLength[]--><!--Device-CodecInfoList-codecFrameLengthArray: CodecFrameLength[]-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## codecSampleRateArray

```TypeScript
codecSampleRateArray: CodecSampleRate[]
```

Sampling rate capabilities supported by the codec.

**Type:** [CodecSampleRate](arkts-connectivity-a2dp-codecsamplerate-e.md)[]

**Since:** 19

<!--Device-CodecInfoList-codecSampleRateArray: CodecSampleRate[]--><!--Device-CodecInfoList-codecSampleRateArray: CodecSampleRate[]-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## codecType

```TypeScript
codecType: CodecType
```

Codec type.

**Type:** [CodecType](arkts-connectivity-a2dp-codectype-e.md)

**Since:** 19

<!--Device-CodecInfoList-codecType: CodecType--><!--Device-CodecInfoList-codecType: CodecType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
