# on

## Modules to Import

```TypeScript
import { mechanicManager } from '@kit.MechanicKit';
```

## on('attachStateChange')

```TypeScript
function on(type: 'attachStateChange', callback: Callback<AttachStateChangeInfo>): void
```

Subscribes to device attachment state change events.

**Since:** 20

<!--Device-mechanicManager-function on(type: 'attachStateChange', callback: Callback<AttachStateChangeInfo>): void--><!--Device-mechanicManager-function on(type: 'attachStateChange', callback: Callback<AttachStateChangeInfo>): void-End-->

**System capability:** SystemCapability.Mechanic.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | 'attachStateChange' | Yes | Event type. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[AttachStateChangeInfo](arkts-mechanic-mechanicmanager-attachstatechangeinfo-i.md)&gt; | Yes | Callback used to return the state change. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [33300001](../errorcode-mechanic.md#33300001-system-error) | Service exception. |

**Examples**

```TypeScript
// Define the callback for device connection state changes. The result parameter carries the device connection state change information.
let callback = (result: mechanicManager.AttachStateChangeInfo) => {
  console.info(`'callback result:' ${result}`);
};

// Print a log indicating the listener registration starts.
console.info('Register');
// Register the attachStateChange event listener. The callback is triggered when the device connection state changes.
mechanicManager.on("attachStateChange", callback);
// Print a log indicating that the listener is registered successfully.
console.info('Succeeded in registering callback.');
```


## on('trackingStateChange')

```TypeScript
function on(type: 'trackingStateChange', callback: Callback<TrackingEventInfo>): void
```

Registers the callback listener of the camera tracing status change event. When the camera tracking status changes(For example, if the user enables camera tracing, the value is TrackingEvent.CAMERA_TRACKING_USER_ENABLED. If the user disables camera tracing, the value is TrackingEvent.CAMERA_TRACKING_USER_DISABLED. If the image composition is changed, the value is TrackingEvent.CAMERA_TRACKING_LAYOUT_CHANGED.) After the status change is complete, the callback function is executed to return the tracing event information. Use the callback asynchronous callback.

**Since:** 20

<!--Device-mechanicManager-function on(type: 'trackingStateChange', callback: Callback<TrackingEventInfo>): void--><!--Device-mechanicManager-function on(type: 'trackingStateChange', callback: Callback<TrackingEventInfo>): void-End-->

**System capability:** SystemCapability.Mechanic.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | 'trackingStateChange' | Yes | Register the type of the listening event. The value is'trackingStateChange'. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[TrackingEventInfo](arkts-mechanic-mechanicmanager-trackingeventinfo-i.md)&gt; | Yes | Callback function, which is invoked after the camera tracing status changes to return tracing event information. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [33300001](../errorcode-mechanic.md#33300001-system-error) | Service exception. |

**Examples**

```TypeScript
// Define the callback for tracking state changes. The result is the tracking event information.
let callback = (result: mechanicManager.TrackingEventInfo) => {
  console.info(`'callback result:' ${result}`);
};

console.info('Register');
// Register the trackingStateChange event listener. The callback is triggered when the tracking state changes.
mechanicManager.on("trackingStateChange", callback);
console.info('Succeeded in registering callback.');
```
