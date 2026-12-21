# CollaborativeRecordingConfiguration (System API)

```TypeScript
interface CollaborativeRecordingConfiguration
```

Describes the collaborative recording configuration.

**Since:** 26.0.0

<!--Device-audio-interface CollaborativeRecordingConfiguration--><!--Device-audio-interface CollaborativeRecordingConfiguration-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { audio } from '@kit.AudioKit';
```

## devices

```TypeScript
devices?: AudioDeviceDescriptors
```

Collaborative recording audio devices.

**Type:** [AudioDeviceDescriptors](arkts-audio-audio-audiodevicedescriptors-t.md)

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-CollaborativeRecordingConfiguration-devices?: AudioDeviceDescriptors--><!--Device-CollaborativeRecordingConfiguration-devices?: AudioDeviceDescriptors-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

## enabled

```TypeScript
enabled: boolean
```

Collaborative recording enabled status.

**Type:** boolean

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-CollaborativeRecordingConfiguration-enabled: boolean--><!--Device-CollaborativeRecordingConfiguration-enabled: boolean-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.
