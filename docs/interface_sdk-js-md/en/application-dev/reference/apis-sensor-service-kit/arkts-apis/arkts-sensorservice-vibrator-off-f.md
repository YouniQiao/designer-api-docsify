# off

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## off('vibratorStateChange')

```TypeScript
function off(type: 'vibratorStateChange', callback?: Callback<VibratorStatusEvent>): void
```

Disables listening for vibrator status changes. Use this API to unregister the callback when you no longer need to listen for vibrator status changes. If a **callback** value is passed, the specified callback is unregistered. If no **callback** value is passed, all registered callbacks of the specified type are unregistered. After the callback is unregistered, the corresponding callback function will not be triggered. If the passed **callback** has not been registered, the unregistration operation is invalid but no error is reported. The callback can be unregistered only after being registered using vibrator.on. If the same callback is repeatedly registered for the same type, the callback will not be overwritten. You need to call **vibrator.off** first, and then **vibrator.on**.

**Since:** 19

<!--Device-vibrator-function off(type: 'vibratorStateChange', callback?: Callback<VibratorStatusEvent>): void--><!--Device-vibrator-function off(type: 'vibratorStateChange', callback?: Callback<VibratorStatusEvent>): void-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | 'vibratorStateChange' | Yes | Event type. The value is fixed at **vibratorStateChange**, indicating the vibrator status change event. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[VibratorStatusEvent](arkts-sensorservice-vibrator-vibratorstatusevent-i.md)&gt; | No | Callback to be unregistered. If this parameter is not passed, all callbacks of the **vibratorStateChange** type are unregistered. Use scenarios: If only a specific callback needs to be unregistered, pass the corresponding **callback**. If all callbacks need to be unregistered, do not pass this parameter. |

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
  // Unsubscribe from specified vibratorStateChange events.
  vibrator.off('vibratorStateChange', vibratorStateChangeCallback);
  // Unsubscribe from all vibratorStateChange events.
  // vibrator.off('vibratorStateChange');
} catch (error) {
  let e: BusinessError = error as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```
