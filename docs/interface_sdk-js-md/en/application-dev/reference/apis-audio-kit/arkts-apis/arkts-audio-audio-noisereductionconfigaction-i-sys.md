# NoiseReductionConfigAction (System API)

```TypeScript
interface NoiseReductionConfigAction
```

Noise reduction config action.

**Since:** 26.0.0

<!--Device-audio-interface NoiseReductionConfigAction--><!--Device-audio-interface NoiseReductionConfigAction-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { audio } from '@kit.AudioKit';
```

## appName

```TypeScript
appName: string
```

The name of the app that configures noise reduction.

**Type:** string

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NoiseReductionConfigAction-appName: string--><!--Device-NoiseReductionConfigAction-appName: string-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

## device

```TypeScript
device: AudioDeviceDescriptor
```

Device descriptor that configures noise reduction.

**Type:** [AudioDeviceDescriptor](arkts-audio-audio-audiodevicedescriptor-i.md)

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NoiseReductionConfigAction-device: AudioDeviceDescriptor--><!--Device-NoiseReductionConfigAction-device: AudioDeviceDescriptor-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

## noiseReductionMode

```TypeScript
noiseReductionMode: NoiseReductionMode
```

Mode that used to configure noise reduction.

**Type:** [NoiseReductionMode](arkts-audio-audio-noisereductionmode-e.md)

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NoiseReductionConfigAction-noiseReductionMode: NoiseReductionMode--><!--Device-NoiseReductionConfigAction-noiseReductionMode: NoiseReductionMode-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.
