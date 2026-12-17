# isSupportEffectSync

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## isSupportEffectSync

```TypeScript
function isSupportEffectSync(effectId: string): boolean
```

Checks whether the current device supports the preset vibration effect. This API is a synchronous API. It blocks the main thread until the query is complete, which may affect UI interaction. Exercise caution when using this API. This API is used when you need to check whether the current device supports the specified preset vibration effect immediately before triggering the effect. This API is applicable to scenarios that have high requirements for real-time performance and simple query logic. The boolean result is returned. If **true** is returned, the device supports the effect ID and the effect ID can be used in [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1). If **false** is returned, the device does not support the effect ID, and using the effect ID to trigger vibration may result in poor effect or no vibration. Compared with the asynchronous version [vibrator.isSupportEffect](arkts-sensorservice-vibrator-issupporteffect-f.md#issupporteffect-1), this API is a synchronous API that directly returns the result without a callback, but it will block the main thread. You are advised to use this API in a non-UI thread or preferentially use the asynchronous version in the UI thread to avoid affecting interaction response.

**Since:** 12

<!--Device-vibrator-function isSupportEffectSync(effectId: string): boolean--><!--Device-vibrator-function isSupportEffectSync(effectId: string): boolean-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| effectId | string | Yes | ID of the preset vibration effect to be confirmed. The value can contain a maximum of 64 characters. If the length exceeds 64 characters, the first 64 characters are used. Use scenarios: The preset vibration effects may vary depending on the device. You need to pass the specific effect ID to check whether the effect is supported. For details about the values, see [EffectId](arkts-sensorservice-vibrator-effectid-e.md) and [HapticFeedback](arkts-sensorservice-vibrator-hapticfeedback-e.md). |

**Return value:**

| Type | Description |
| --- | --- |
| boolean | Boolean result. If **true** is returned, the device supports the effect ID and the effect ID can be used in [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1). If **false** is returned, the device does not support the effect ID, and using the effect ID to trigger vibration may result in poor effect or no vibration. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; <br> 2. Incorrect parameter types; 3. Parameter verification failed. |
| [14600101](../errorcode-vibrator.md#14600101-device-operation-failed) | Device operation failed. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

// Use try catch to capture possible exceptions.
try {
  // Check whether the preset 'haptic.notice.success' is supported.
  let ret = vibrator.isSupportEffectSync('haptic.notice.success');
  console.info(`The query result is ${ret}`);
  let imeRet = vibrator.isSupportEffectSync(vibrator.HapticFeedback.EFFECT_IME_STRENGTH1);
  console.info(`IME strength1 supported: ${imeRet}`);
} catch (error) {
  let e: BusinessError = error as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```
