# AVScreenCaptureRecordConfig (System API)

```TypeScript
interface AVScreenCaptureRecordConfig
```

Defines the screen capture parameters.

**Since:** 12

<!--Device-media-interface AVScreenCaptureRecordConfig--><!--Device-media-interface AVScreenCaptureRecordConfig-End-->

**System capability:** SystemCapability.Multimedia.Media.AVScreenCapture

## Modules to Import

```TypeScript
import { media } from '@kit.MediaKit';
```

## frameOrientation

```TypeScript
frameOrientation?: number
```

Initial orientation angle of the screen recording image. Valid values are 0, 90, 180, and 270. The unit is degree.<br> If this parameter is set to another value, a parameter error is returned.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AVScreenCaptureRecordConfig-frameOrientation?: int--><!--Device-AVScreenCaptureRecordConfig-frameOrientation?: int-End-->

**System capability:** SystemCapability.Multimedia.Media.AVScreenCapture

**System API:** This is a system API.
