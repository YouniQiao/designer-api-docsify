# stopVibrationSync

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## stopVibrationSync

```TypeScript
function stopVibrationSync(): void
```

Stops any form of vibrator vibration. If the API is called successfully, the vibrator stops vibrating. This API is a synchronous API. It blocks the main thread until the vibration stops, which may affect UI interaction. Exercise caution when using this API. Use this API when you need to stop all types of vibration immediately and do not care about the asynchronous callback result. This API is suitable for scenarios that require high real-time performance (for example, emergency vibration interruption). After the API is called successfully, all ongoing vibrator vibration on the device stops immediately. If the call fails, an exception will be thrown. You need to use **try catch** to catch the exception. Compared with the asynchronous version [vibrator.stopVibration](arkts-sensorservice-vibrator-stopvibration-f.md), this API is a synchronous API that directly returns the result without a callback, but it will block the main thread. You are advised to use this API in a non-UI thread or preferentially use the asynchronous version in the UI thread to avoid affecting interaction response.

**Since:** 12

**Required permissions:** [ohos.permission.VIBRATE](../../../security/AccessToken/permissions-for-all.md#ohospermissionvibrate)

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-vibrator-function stopVibrationSync(): void--><!--Device-vibrator-function stopVibrationSync(): void-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission <br> required to call the API. |
| [14600101](../errorcode-vibrator.md#14600101-device-operation-failed) | Device operation failed. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

// Use try catch to capture possible exceptions.
try {
  // Stop any form of vibration.
  vibrator.stopVibrationSync()
  console.info('Succeed in stopping vibration');
} catch (error) {
  let e: BusinessError = error as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```
