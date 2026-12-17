# isSupportEffect

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## isSupportEffect

```TypeScript
function isSupportEffect(effectId: string, callback: AsyncCallback<boolean>): void
```

Checks whether the current device supports the preset vibration effect specified by the effect ID. This API uses an asynchronous callback to return the result. This API is used when you need to check whether the current device supports the specified preset vibration effect before triggering the effect. Different devices may have different preset vibration effects. Therefore, you are advised to call this API to query the preset vibration effect before using the **VibratePreset** type of [vibrator.startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1) to avoid poor vibration effect on unsupported devices. After the API is successfully called, a boolean value is returned through the callback. If **true** is returned, the device supports the effect ID and can directly use it in **startVibration**. If **false** is returned, the device does not support the effect ID. In this case, using the effect ID to trigger vibration may result in poor effect or no vibration.

**Since:** 10

<!--Device-vibrator-function isSupportEffect(effectId: string, callback: AsyncCallback<boolean>): void--><!--Device-vibrator-function isSupportEffect(effectId: string, callback: AsyncCallback<boolean>): void-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| effectId | string | Yes | ID of the preset vibration effect to be confirmed. The value can contain a maximum of 64 characters. If the length exceeds 64 characters, the first 64 characters are used. Use scenarios: The preset vibration effects may vary depending on the device. You need to pass the specific effect ID to check whether the effect is supported. For details about the values, see [EffectId](arkts-sensorservice-vibrator-effectid-e.md) and [HapticFeedback](arkts-sensorservice-vibrator-hapticfeedback-e.md). |
| callback | [AsyncCallback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-asynccallback-i.md)&lt;boolean&gt; | Yes | Callback used to return the result. If **true** is returned, the device supports the effect ID and the effect ID can be used in [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1). If **false** is returned, the device does not support the effect ID, and using the effect ID to trigger vibration may result in poor effect. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission <br> required to call the API. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; <br> 2. Incorrect parameter types; 3. Parameter verification failed. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

// Use try catch to capture possible exceptions.
try {
  // Check whether 'haptic.notice.success' is supported.
  vibrator.isSupportEffect('haptic.notice.success', (err: BusinessError, state: boolean) => {
    if (err) {
      console.error(`Failed to query effect. Code: ${err.code}, message: ${err.message}`);
      return;
    }
    console.info('Succeed in querying effect');
    if (state) {
      try {
        // To use startVibration, you must configure the ohos.permission.VIBRATE permission.
        vibrator.startVibration({
          type: 'preset',
          effectId: 'haptic.notice.success',
          count: 1,
        }, {
          usage: 'unknown' // The switch control is subject to the selected type.
        }, (error: BusinessError) => {
          if (error) {
            console.error(`Failed to start vibration. Code: ${error.code}, message: ${error.message}`);
          } else {
            console.info('Succeed in starting vibration');
          }
        });
      } catch (error) {
        let e: BusinessError = error as BusinessError;
        console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
      }
    }
  })
} catch (error) {
  let e: BusinessError = error as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```


## isSupportEffect

```TypeScript
function isSupportEffect(effectId: string): Promise<boolean>
```

Checks whether the current device supports the preset vibration effect specified by the effect ID. This API returns the result asynchronously through a promise. This API is used when you need to check whether the current device supports the specified preset vibration effect before triggering the effect. The functionality is the same as the callback version. You can choose either based on your preference for the asynchronous callback style. If the API is called successfully, the promise returns a boolean value through **resolve**. The value **true** indicates that the device supports the specified effect ID, while the value **false** indicates the opposite. In this case, using the effect ID to trigger vibration may result in poor effect or no vibration.

**Since:** 10

<!--Device-vibrator-function isSupportEffect(effectId: string): Promise<boolean>--><!--Device-vibrator-function isSupportEffect(effectId: string): Promise<boolean>-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| effectId | string | Yes | ID of the preset vibration effect to be confirmed. The value can contain a maximum of 64 characters. If the length exceeds 64 characters, the first 64 characters are used. Use scenarios: The preset vibration effects may vary depending on the device. You need to pass the specific effect ID to check whether the effect is supported. For details about the values, see [EffectId](arkts-sensorservice-vibrator-effectid-e.md) and [HapticFeedback](arkts-sensorservice-vibrator-hapticfeedback-e.md). |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;boolean&gt; | Promise used to return the result. If **true** is returned, the device supports the effect ID and the effect ID can be used in [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-2). If **false** is returned, the device does not support the effect ID, and using the effect ID to trigger vibration may result in poor effect. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission <br> required to call the API. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; <br> 2. Incorrect parameter types; 3. Parameter verification failed. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

// Use try catch to capture possible exceptions.
try {
  // Check whether 'haptic.notice.success' is supported.
  vibrator.isSupportEffect('haptic.notice.success').then((state: boolean) => {
    console.info(`The query result is ${state}`);
    if (state) {
      try {
        vibrator.startVibration({
          type: 'preset',
          effectId: 'haptic.notice.success',
          count: 1,
        }, {
          usage: 'unknown' // The switch control is subject to the selected type.
        }).then(() => {
          console.info('Succeed in starting vibration');
        }).catch((error: BusinessError) => {
          console.error(`Failed to start vibration. Code: ${error.code}, message: ${error.message}`);
        });
      } catch (error) {
        let e: BusinessError = error as BusinessError;
        console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
      }
    }
  }, (error: BusinessError) => {
    console.error(`Failed to query effect. Code: ${error.code}, message: ${error.message}`);
  })
} catch (error) {
  let e: BusinessError = error as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```
