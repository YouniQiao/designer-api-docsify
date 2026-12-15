# CodecInfo

```TypeScript
interface CodecInfo
```

Defines the codec used by the Bluetooth media audio.

**Since:** 11

<!--Device-a2dp-interface CodecInfo--><!--Device-a2dp-interface CodecInfo-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { a2dp } from '@kit.ConnectivityKit';
```

## codecBitRate

```TypeScript
codecBitRate?: CodecBitRate
```

Bit rate of the codec. The default value is **CODEC_BIT_RATE_ABR**.

**Type:** [CodecBitRate](arkts-connectivity-a2dp-codecbitrate-e.md)

**Since:** 19

<!--Device-CodecInfo-codecBitRate?: CodecBitRate--><!--Device-CodecInfo-codecBitRate?: CodecBitRate-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## codecBitsPerSample

```TypeScript
codecBitsPerSample: CodecBitsPerSample
```

Bit depth of each sampling point. The default value is **CODEC_BITS_PER_SAMPLE_NONE**.

**Type:** [CodecBitsPerSample](arkts-connectivity-a2dp-codecbitspersample-e.md)

**Since:** 11

<!--Device-CodecInfo-codecBitsPerSample: CodecBitsPerSample--><!--Device-CodecInfo-codecBitsPerSample: CodecBitsPerSample-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## codecChannelMode

```TypeScript
codecChannelMode: CodecChannelMode
```

Channel mode of the codec. The default value is **CODEC_CHANNEL_MODE_NONE**.

**Type:** [CodecChannelMode](arkts-connectivity-a2dp-codecchannelmode-e.md)

**Since:** 11

<!--Device-CodecInfo-codecChannelMode: CodecChannelMode--><!--Device-CodecInfo-codecChannelMode: CodecChannelMode-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## codecFrameLength

```TypeScript
codecFrameLength?: CodecFrameLength
```

Frame length of the codec. The default value is **CODEC_FRAME_LENGTH_10MS**.

**Type:** [CodecFrameLength](arkts-connectivity-a2dp-codecframelength-e.md)

**Since:** 19

<!--Device-CodecInfo-codecFrameLength?: CodecFrameLength--><!--Device-CodecInfo-codecFrameLength?: CodecFrameLength-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## codecSampleRate

```TypeScript
codecSampleRate: CodecSampleRate
```

Sampling rate of the codec. The default value is **CODEC_SAMPLE_RATE_NONE**.

**Type:** [CodecSampleRate](arkts-connectivity-a2dp-codecsamplerate-e.md)

**Since:** 11

<!--Device-CodecInfo-codecSampleRate: CodecSampleRate--><!--Device-CodecInfo-codecSampleRate: CodecSampleRate-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## codecType

```TypeScript
codecType: CodecType
```

Codec type. The default value is **CODEC_TYPE_SBC**.

**Type:** [CodecType](arkts-connectivity-a2dp-codectype-e.md)

**Since:** 11

<!--Device-CodecInfo-codecType: CodecType--><!--Device-CodecInfo-codecType: CodecType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
