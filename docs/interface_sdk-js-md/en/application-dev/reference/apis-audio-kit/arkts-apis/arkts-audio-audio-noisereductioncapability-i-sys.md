# NoiseReductionCapability (System API)

```TypeScript
interface NoiseReductionCapability
```

Info of External device supporting noise reduction ability.

**Since:** 26.0.0

<!--Device-audio-interface NoiseReductionCapability--><!--Device-audio-interface NoiseReductionCapability-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { audio } from '@kit.AudioKit';
```

## device

```TypeScript
device: AudioDeviceDescriptor
```

External audio device info.

**Type:** [AudioDeviceDescriptor](arkts-audio-audio-audiodevicedescriptor-i.md)

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NoiseReductionCapability-device: AudioDeviceDescriptor--><!--Device-NoiseReductionCapability-device: AudioDeviceDescriptor-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

## supportedModes

```TypeScript
supportedModes: Array<NoiseReductionMode>
```

The noise reduction modes that the external device supports.

**Type:** Array&lt;[NoiseReductionMode](arkts-audio-audio-noisereductionmode-e.md)&gt;

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NoiseReductionCapability-supportedModes: Array<NoiseReductionMode>--><!--Device-NoiseReductionCapability-supportedModes: Array<NoiseReductionMode>-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.
