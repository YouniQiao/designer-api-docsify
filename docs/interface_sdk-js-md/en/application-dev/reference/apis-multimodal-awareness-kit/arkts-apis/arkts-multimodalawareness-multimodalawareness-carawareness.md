# @ohos.multimodalAwareness.carAwareness(Car Awareness)

This module provides car awareness capabilities, including spatial motion interaction, real-time weather recognition, and refueling status recognition.

**Since:** 26.0.1

<!--Device-unnamed-declare namespace carAwareness--><!--Device-unnamed-declare namespace carAwareness-End-->

**System capability:** SystemCapability.MultimodalAwareness.CarAwareness

## Modules to Import

```TypeScript
import { carAwareness } from '@kit.MultimodalAwarenessKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [getAllCapabilityList](arkts-multimodalawareness-carawareness-getallcapabilitylist-f.md#getallcapabilitylist-1) | Obtains the list of all car awareness capabilities supported by the current device. |
| [offMultiSpatialMotion](arkts-multimodalawareness-carawareness-offmultispatialmotion-f.md#offmultispatialmotion-1) | This interface is used to unsubscribe from the result of space gestures. |
| [offRealTimeWeather](arkts-multimodalawareness-carawareness-offrealtimeweather-f.md#offrealtimeweather-1) | Unsubscribes from real-time weather results. |
| [offRefueling](arkts-multimodalawareness-carawareness-offrefueling-f.md#offrefueling-1) | Unsubscribes from the refueling status result. |
| [offSpatialMotion](arkts-multimodalawareness-carawareness-offspatialmotion-f.md#offspatialmotion-1) | Unsubscribes from spatial motion results. |
| [onMultiSpatialMotion](arkts-multimodalawareness-carawareness-onmultispatialmotion-f.md#onmultispatialmotion-1) | This API is used to subscribe to the gesture perception result. This API is used when multiple users are identified. If the device does not support the capability, the error code 34000002 is displayed. You can invoke the getAllCapabilityList interface to query the available capabilities of the device. Data is returned asynchronously through callback. |
| [onRealTimeWeather](arkts-multimodalawareness-carawareness-onrealtimeweather-f.md#onrealtimeweather-1) | Subscribes to real-time weather awareness results. If the device does not support this capability, error code 34000002 is thrown. You can obtain the supported capabilities by calling the getAllCapabilityList method. The data is returned asynchronously through the callback. |
| [onRefueling](arkts-multimodalawareness-carawareness-onrefueling-f.md#onrefueling-1) | Subscribes to the refueling status awareness result. If the device does not support this capability, error code 34000002 is thrown. You can obtain the supported capabilities by calling the getAllCapabilityList method. The data is returned asynchronously through the callback. |
| [onSpatialMotion](arkts-multimodalawareness-carawareness-onspatialmotion-f.md#onspatialmotion-1) | This API is used to subscribe to the gesture perception result. This API is used when the scenario is to recognize a single person. If the device does not support the capability, the 34000002 error code is displayed. You can invoke the getAllCapabilityList interface to query the available capabilities of the device. Data is returned asynchronously through callback. |

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [getCarAwareness](arkts-multimodalawareness-carawareness-getcarawareness-f-sys.md#getcarawareness-1) | Obtains the car awareness result of the specified type once. |
| [offCarAwareness](arkts-multimodalawareness-carawareness-offcarawareness-f-sys.md#offcarawareness-1) | Unsubscribes from the specific car awareness capability result. |
| [onCarAwareness](arkts-multimodalawareness-carawareness-oncarawareness-f-sys.md#oncarawareness-1) | Subscribes to car awareness results. If the device does not support the capability, error code 34000002 is thrown. You can obtain the supported capabilities by calling the getAllCapabilityList method. The data is returned asynchronously through the callback. |
| [updateSpatialActionEnableStatus](arkts-multimodalawareness-carawareness-updatespatialactionenablestatus-f-sys.md#updatespatialactionenablestatus-1) | Updates the start/stop status of spatial action awareness. |
| [updateSpatialActionZone](arkts-multimodalawareness-carawareness-updatespatialactionzone-f-sys.md#updatespatialactionzone-1) | Updates the voice zone information for spatial action awareness. |
<!--DelEnd-->

### Interfaces

| Name | Description |
| --- | --- |
| [RealTimeWeatherInfo](arkts-multimodalawareness-carawareness-realtimeweatherinfo-i.md) | Interface for real-time weather response info. |
| [RefuelingInfo](arkts-multimodalawareness-carawareness-refuelinginfo-i.md) | Interface for refueling response info. |
| [SpatialMotionInfo](arkts-multimodalawareness-carawareness-spatialmotioninfo-i.md) | Interface for spatial motion response info. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [CarAwarenessInfo](arkts-multimodalawareness-carawareness-carawarenessinfo-i-sys.md) | Interface for general car awareness response info. |
| [CarAwarenessOptions](arkts-multimodalawareness-carawareness-carawarenessoptions-i-sys.md) | Interface for car awareness subscription options. |
<!--DelEnd-->

### Enums

| Name | Description |
| --- | --- |
| [Capability](arkts-multimodalawareness-carawareness-capability-e.md) | Enumerates the capability types supported by car awareness. |

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [Capability](arkts-multimodalawareness-carawareness-capability-e-sys.md) | Enumerates the capability types supported by car awareness. |
<!--DelEnd-->
