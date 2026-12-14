# ScrollJankPolicy

```TypeScript
interface ScrollJankPolicy
```

Sliding frame freezing event configuration policy.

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

Threshold for reporting flicking and frame freezing detection. The unit is millisecond. Value range: [33, 500]. Default value: 50. If the value of this parameter exceeds the value range, the value of this parameter will be inherited. If there is no last time, the default value 50 is used.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-ScrollJankPolicy-scrollJankThreshold?: int--><!--Device-ScrollJankPolicy-scrollJankThreshold?: int-End-->

**System capability:** SystemCapability.HiviewDFX.HiAppEvent
