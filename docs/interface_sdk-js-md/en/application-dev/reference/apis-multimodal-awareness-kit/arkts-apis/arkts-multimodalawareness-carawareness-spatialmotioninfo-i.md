# SpatialMotionInfo

```TypeScript
export interface SpatialMotionInfo
```

Interface for spatial motion response info.

**Since:** 26.0.1

<!--Device-carAwareness-export interface SpatialMotionInfo--><!--Device-carAwareness-export interface SpatialMotionInfo-End-->

**System capability:** SystemCapability.MultimodalAwareness.CarAwareness

## Modules to Import

```TypeScript
import { carAwareness } from '@kit.MultimodalAwarenessKit';
```

## event

```TypeScript
event: number
```

Gesture event type. <br>-1: Invalid. <br>0: Ready. <br>1: Move. <br>2: Tap.

**Type:** number

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

<!--Device-SpatialMotionInfo-event: number--><!--Device-SpatialMotionInfo-event: number-End-->

**System capability:** SystemCapability.MultimodalAwareness.CarAwareness

## handId

```TypeScript
handId: number
```

Recognizes the arm ID of the air gesture, which can be used to distinguish different arms.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SpatialMotionInfo-handId: number--><!--Device-SpatialMotionInfo-handId: number-End-->

**System capability:** SystemCapability.MultimodalAwareness.CarAwareness

## pointX

```TypeScript
pointX: number
```

X-axis coordinate of the hand on the screen.

**Type:** number

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

<!--Device-SpatialMotionInfo-pointX: number--><!--Device-SpatialMotionInfo-pointX: number-End-->

**System capability:** SystemCapability.MultimodalAwareness.CarAwareness

## pointY

```TypeScript
pointY: number
```

Y-axis coordinate of the hand on the screen.

**Type:** number

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

<!--Device-SpatialMotionInfo-pointY: number--><!--Device-SpatialMotionInfo-pointY: number-End-->

**System capability:** SystemCapability.MultimodalAwareness.CarAwareness

## timestamp

```TypeScript
timestamp: number
```

Timestamp of the recognition result. Unit: ms.

**Type:** number

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

<!--Device-SpatialMotionInfo-timestamp: number--><!--Device-SpatialMotionInfo-timestamp: number-End-->

**System capability:** SystemCapability.MultimodalAwareness.CarAwareness
