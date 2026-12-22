# RefuelingInfo

```TypeScript
export interface RefuelingInfo
```

Interface for refueling response info.

**Since:** 26.0.1

<!--Device-carAwareness-export interface RefuelingInfo--><!--Device-carAwareness-export interface RefuelingInfo-End-->

**System capability:** SystemCapability.MultimodalAwareness.CarAwareness

## Modules to Import

```TypeScript
import { carAwareness } from '@kit.MultimodalAwarenessKit';
```

## status

```TypeScript
status: number
```

Refueling status. <br>-1: Invalid. <br>0: Idle (refueling is not started). <br>1: Refueling started. <br>2: Refueling finished.

**Type:** number

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-RefuelingInfo-status: number--><!--Device-RefuelingInfo-status: number-End-->

**System capability:** SystemCapability.MultimodalAwareness.CarAwareness

## timestamp

```TypeScript
timestamp: number
```

Timestamp of the recognition result. Unit: ms.

**Type:** number

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-RefuelingInfo-timestamp: number--><!--Device-RefuelingInfo-timestamp: number-End-->

**System capability:** SystemCapability.MultimodalAwareness.CarAwareness
