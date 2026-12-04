# AVRecorderProfile (System API)

```TypeScript
interface AVRecorderProfile
```

Describes the audio and video recording configuration parameters.

**Since:** 9

<!--Device-media-interface AVRecorderProfile--><!--Device-media-interface AVRecorderProfile-End-->

**System capability:** SystemCapability.Multimedia.Media.AVRecorder

## Modules to Import

```TypeScript
import { media } from '@kit.MediaKit';
```

## enableRoi

```TypeScript
enableRoi?: boolean
```

Indicates whether to enable ROI encoding in the video recording scenario. This parameter takes effect only when the input buffer carries the ROI information along with the frame. <br>1. true/No value is assigned. If ROI encoding is enabled, the encoder uses the ROI information in the buffer to optimize the bit rate. <br>2.false: ROI encoding is disabled. Even if the input buffer carries ROI information, the encoder ignores the ROI data and encodes the ROI data according to the common policy. <br>Default value: true

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AVRecorderProfile-enableRoi?: boolean--><!--Device-AVRecorderProfile-enableRoi?: boolean-End-->

**System capability:** SystemCapability.Multimedia.Media.AVRecorder

**System API:** This is a system API.
