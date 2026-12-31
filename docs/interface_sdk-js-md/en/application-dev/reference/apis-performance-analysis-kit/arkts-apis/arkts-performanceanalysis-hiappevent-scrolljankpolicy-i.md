# ScrollJankPolicy

```TypeScript
interface ScrollJankPolicy
```

Defines the configuration policy for the scrolling jank event.

**Since:** 26.1.0

<!--Device-hiAppEvent-interface ScrollJankPolicy--><!--Device-hiAppEvent-interface ScrollJankPolicy-End-->

**System capability:** SystemCapability.HiviewDFX.HiAppEvent

## Modules to Import

```TypeScript
import { hiAppEvent } from '@kit.PerformanceAnalysisKit';
```

## scrollJankThreshold

```TypeScript
scrollJankThreshold?: number
```

Threshold for reporting the scrolling jank event. Unit: ms. The value range is [33, 500]. The default value is **50**. If the value is out of the range, the last configured value will be inherited. If there is no previous value, the default value **50** will be used.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-ScrollJankPolicy-scrollJankThreshold?: int--><!--Device-ScrollJankPolicy-scrollJankThreshold?: int-End-->

**System capability:** SystemCapability.HiviewDFX.HiAppEvent
