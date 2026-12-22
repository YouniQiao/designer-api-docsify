# offMultiSpatialMotion

## Modules to Import

```TypeScript
import { carAwareness } from '@kit.MultimodalAwarenessKit';
```

## offMultiSpatialMotion

```TypeScript
function offMultiSpatialMotion(callback?: Callback<SpatialMotionInfo[]>): void
```

This interface is used to unsubscribe from the result of space gestures.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.vehicle.MMA_SPATIALACTION](../../../security/AccessToken/restricted-permissions.md#ohospermissionvehiclemma_spatialaction)

**Model restriction:** This API can be used only in the stage model.

<!--Device-carAwareness-function offMultiSpatialMotion(callback?: Callback<SpatialMotionInfo[]>): void--><!--Device-carAwareness-function offMultiSpatialMotion(callback?: Callback<SpatialMotionInfo[]>): void-End-->

**System capability:** SystemCapability.MultimodalAwareness.CarAwareness

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[SpatialMotionInfo](arkts-multimodalawareness-carawareness-spatialmotioninfo-i.md)[]&gt; | No | Callback function. If the specified callback is transferred, the corresponding listener is deregistered. If the specified callback is not transferred, all listeners are deregistered. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [34000001](../errorcode-carAwareness.md#34000001-service-exception) | Service exception. |
