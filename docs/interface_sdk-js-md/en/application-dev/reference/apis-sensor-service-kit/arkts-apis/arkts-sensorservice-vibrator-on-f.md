# on

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## on('vibratorStateChange')

```TypeScript
function on(type: 'vibratorStateChange', callback: Callback<VibratorStatusEvent>): void
```

Enables listening for vibrator status changes. The callback is triggered when a vibrator goes online or offline. Use this API when you need to detect vibrator status changes in real time. This API is used to dynamically obtain vibrator information in distributed multi-device scenarios, so that vibration can be triggered in a timely manner when a vibrator goes online or stopped when it goes offline. After the callback is successfully registered, when a vibrator goes online or offline, the system calls back the **VibratorStatusEvent** object, which contains information such as the device ID, number of vibrators, and online/offline status. The device ID obtained in the callback can be used in APIs such as [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1) and [stopVibration](arkts-sensorservice-vibrator-stopvibration-f.md#stopvibration-5) to specify the target device. After the callback is registered, call [vibrator.off](arkts-sensorservice-vibrator-off-f.md#offvibratorstatechange) at a proper time to unregister the callback to avoid memory leaks. If the same callback is repeatedly registered for the same type, the callback will not be overwritten. You need to call **vibrator.off** first, and then **vibrator.on**.

**Since:** 19

<!--Device-vibrator-function on(type: 'vibratorStateChange', callback: Callback<VibratorStatusEvent>): void--><!--Device-vibrator-function on(type: 'vibratorStateChange', callback: Callback<VibratorStatusEvent>): void-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | 'vibratorStateChange' | Yes | Event type. The value is fixed at **vibratorStateChange**, indicating the vibrator status change event. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[VibratorStatusEvent](arkts-sensorservice-vibrator-vibratorstatusevent-i.md)&gt; | Yes | Callback used to return the result. This callback is triggered when a vibrator goes online or offline. The callback parameter is a **VibratorStatusEvent** object, which contains information such as **timestamp**, **deviceId**, **vibratorCount**, and **isVibratorOnline**. The device ID obtained in the callback can be used in APIs such as [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1) and [stopVibration](arkts-sensorservice-vibrator-stopvibration-f.md#stopvibration-5) to specify the target device. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [14600101](../errorcode-vibrator.md#14600101-device-operation-failed) | Device operation failed. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

// Callback
const vibratorStateChangeCallback = (data: vibrator.VibratorStatusEvent) => {
  console.info('vibrator state callback info:', JSON.stringify(data));
}

// Use try catch to capture possible exceptions.
try {
  // Subscribe to vibratorStateChange events.
  vibrator.on('vibratorStateChange', vibratorStateChangeCallback);
} catch (error) {
  let e: BusinessError = error as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```
