# onMultiSpatialMotion

## Modules to Import

```TypeScript
import { carAwareness } from '@kit.MultimodalAwarenessKit';
```

## onMultiSpatialMotion

```TypeScript
function onMultiSpatialMotion(callback: Callback<SpatialMotionInfo[]>): void
```

This API is used to subscribe to the gesture perception result. This API is used when multiple users are identified. If the device does not support the capability, the error code 34000002 is displayed. You can invoke the getAllCapabilityList interface to query the available capabilities of the device. Data is returned asynchronously through callback.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.vehicle.MMA_SPATIALACTION](../../../security/AccessToken/restricted-permissions.md#ohospermissionvehiclemma_spatialaction)

**Model restriction:** This API can be used only in the stage model.

<!--Device-carAwareness-function onMultiSpatialMotion(callback: Callback<SpatialMotionInfo[]>): void--><!--Device-carAwareness-function onMultiSpatialMotion(callback: Callback<SpatialMotionInfo[]>): void-End-->

**System capability:** SystemCapability.MultimodalAwareness.CarAwareness

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[SpatialMotionInfo](arkts-multimodalawareness-carawareness-spatialmotioninfo-i.md)[]&gt; | Yes | Callback function, which is used to return the space gesture perception data. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [34000001](../errorcode-carAwareness.md#34000001-service-exception) | Service exception. |
| [34000002](../errorcode-carAwareness.md#34000002-specified-capability-not-supported) | Specific capability not supported. |
