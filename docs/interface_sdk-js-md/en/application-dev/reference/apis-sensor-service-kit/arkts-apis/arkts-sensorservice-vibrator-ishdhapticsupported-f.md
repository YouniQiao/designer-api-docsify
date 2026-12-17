# isHdHapticSupported

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## isHdHapticSupported

```TypeScript
function isHdHapticSupported(): boolean
```

Checks whether the device supports HD vibration. This method is used to check whether the device supports HD vibration before triggering it, preventing poor vibration effects or error code 801 when **VibrateFromFile** or **VibrateFromPattern** is called on a device that does not support HD vibration. If **true** is returned, the device supports HD vibration, and you can use **VibrateFromFile** or **VibrateFromPattern** to trigger vibration. If **false** is returned, the device does not support HD vibration, and using a custom vibration type will return error code 801 or result in poor vibration effects.

**Since:** 12

<!--Device-vibrator-function isHdHapticSupported(): boolean--><!--Device-vibrator-function isHdHapticSupported(): boolean-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Return value:**

| Type | Description |
| --- | --- |
| boolean | Whether HD vibration is supported. The value **true** indicates that HD vibration is supported, and the **VibrateFromFile** and **VibrateFromPattern** types can be used. **false** indicates that HD vibration is not supported. If a custom vibration type is used, error code 801 may be returned or the effect may be poor. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [14600101](../errorcode-vibrator.md#14600101-device-operation-failed) | Device operation failed. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

// Use try catch to capture possible exceptions.
try {
  // Check whether HD vibration is supported.
  let ret = vibrator.isHdHapticSupported();
  console.info(`The query result is ${ret}`);
} catch (error) {
  let e: BusinessError = error as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```
