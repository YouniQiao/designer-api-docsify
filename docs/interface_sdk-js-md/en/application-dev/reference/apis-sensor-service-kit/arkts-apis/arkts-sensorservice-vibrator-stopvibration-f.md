# stopVibration

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## stopVibration

```TypeScript
function stopVibration(stopMode: VibratorStopMode): Promise<void>
```

Stops vibration in the specified mode. If the API is called successfully, the vibrator stops vibrating in the specified mode. This API returns the result asynchronously through a promise. Stops the vibration of the specified duration triggered by **VibrateTime** or the preset vibration triggered by **VibratePreset**. If the API is called successfully, the promise returns a value through **resolve**. If the API fails to be called, an error object is returned. If no vibration is in progress, a success message is returned. To stop custom vibration (**VibrateFromFile** and **VibrateFromPattern**, use **vibrator.stopVibration** (**#vibratorstopvibration10-1**). The value of **stopMode** must match the type of **VibrateEffect** used to start the vibration. Otherwise, the vibration cannot be stopped. **VibrateTime** corresponds to **VIBRATOR_STOP_MODE_TIME**, and **VibratePreset** corresponds to **VIBRATOR_STOP_MODE_PRESET**.

**Since:** 9

**Required permissions:** [ohos.permission.VIBRATE](../../../security/AccessToken/permissions-for-all.md#ohospermissionvibrate)

<!--Device-vibrator-function stopVibration(stopMode: VibratorStopMode): Promise<void>--><!--Device-vibrator-function stopVibration(stopMode: VibratorStopMode): Promise<void>-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| stopMode | [VibratorStopMode](arkts-sensorservice-vibrator-vibratorstopmode-e.md) | Yes | Specified vibration stop mode, which is used to stop vibration in the specified mode. The following modes are supported:<br>**VIBRATOR_STOP_MODE_TIME**: used to stop vibration of the [VibrateTime](arkts-sensorservice-vibrator-vibratetime-i.md) type with the specified duration.<br>**VIBRATOR_STOP_MODE_PRESET**: used to stop vibration of the [VibratePreset](arkts-sensorservice-vibrator-vibratepreset-i.md) type with the preset effect. <br>To stop custom vibration ([VibrateFromFile](arkts-sensorservice-vibrator-vibratefromfile-i.md) and [VibrateFromPattern](arkts-sensorservice-vibrator-vibratefrompattern-i.md)), use [vibrator.stopVibration<sup>10+</sup>](arkts-sensorservice-vibrator-stopvibration-f.md). The value of **stopMode** must match the **VibrateEffect** type used to start vibration. Otherwise, the stop operation may fail. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise used to return the result. If the API is called successfully, the promise returns a value through **resolve**, indicating that the vibration is stopped successfully. If the call fails, the promise returns an error object through **reject**. The error object contains the error code and error message, which can be used to locate the cause of the vibration stop failure. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission <br> required to call the API. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; <br> 2. Incorrect parameter types; 3. Parameter verification failed. |

**Examples**

Stop vibration of the specified duration.

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

// Use try catch to capture possible exceptions.
try {
  // Start vibration of the specified duration.
  vibrator.startVibration({
    type: 'time',
    duration: 1000,
  }, {
    id: 0,
    usage: 'alarm' // The switch control is subject to the selected type.
  }).then(() => {
    console.info('Succeed in starting vibration');
  }, (error: BusinessError) => {
    console.error(`Failed to start vibration. Code: ${error.code}, message: ${error.message}`);
  });
} catch (err) {
  let e: BusinessError = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}

try {
  // Stop vibration in VIBRATOR_STOP_MODE_TIME mode.
  vibrator.stopVibration(vibrator.VibratorStopMode.VIBRATOR_STOP_MODE_TIME).then(() => {
    console.info('Succeed in stopping vibration');
  }, (error: BusinessError) => {
    console.error(`Failed to stop vibration. Code: ${error.code}, message: ${error.message}`);
  });
} catch (err) {
  let e: BusinessError = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```

Stop preset vibration.

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  // Start vibration based on a preset effect.
  vibrator.startVibration({
    type: 'preset',
    effectId: 'haptic.notice.success',
    count: 1,
  }, {
    id: 0,
    usage: 'notification' // The switch control is subject to the selected type.
  }).then(() => {
    console.info('Succeed in starting vibration');
  }, (error: BusinessError) => {
    console.error(`Failed to start vibration. Code: ${error.code}, message: ${error.message}`);
  });
} catch (err) {
  let e: BusinessError = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}

try {
  // Stop vibration in VIBRATOR_STOP_MODE_PRESET mode.
  vibrator.stopVibration(vibrator.VibratorStopMode.VIBRATOR_STOP_MODE_PRESET).then(() => {
    console.info('Succeed in stopping vibration');
  }, (error: BusinessError) => {
    console.error(`Failed to stop vibration. Code: ${error.code}, message: ${error.message}`);
  });
} catch (err) {
  let e: BusinessError = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```


## stopVibration

```TypeScript
function stopVibration(stopMode: VibratorStopMode, callback: AsyncCallback<void>): void
```

Stops vibration in the specified mode. If the API is called successfully, the vibrator stops vibrating in the specified mode. This API uses an asynchronous callback to return the result. The value of **stopMode** must match the **VibrateEffect** type used to start vibration. **VIBRATOR_STOP_MODE_TIME** is used to stop vibration of the **VibrateTime** type, and **VIBRATOR_STOP_MODE_PRESET** is used to stop vibration of the **VibratePreset** type. Otherwise, the stop operation may be invalid. If the API is called successfully, the vibration in the specified mode stops. If no vibration is in progress, a success message is returned. This API cannot stop custom vibration (**VibrateFromFile** and **VibrateFromPattern**). To stop custom vibration or vibration in all modes, use **vibrator.stopVibration** (**#vibratorstopvibration10**).

**Since:** 9

**Required permissions:** [ohos.permission.VIBRATE](../../../security/AccessToken/permissions-for-all.md#ohospermissionvibrate)

<!--Device-vibrator-function stopVibration(stopMode: VibratorStopMode, callback: AsyncCallback<void>): void--><!--Device-vibrator-function stopVibration(stopMode: VibratorStopMode, callback: AsyncCallback<void>): void-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| stopMode | [VibratorStopMode](arkts-sensorservice-vibrator-vibratorstopmode-e.md) | Yes | Specified vibration stop mode, which is used to stop vibration in the specified mode. The following modes are supported:<br>**VIBRATOR_STOP_MODE_TIME**: used to stop vibration of the [VibrateTime](arkts-sensorservice-vibrator-vibratetime-i.md) type with the fixed duration.<br>**VIBRATOR_STOP_MODE_PRESET**: used to stop vibration of the [VibratePreset](arkts-sensorservice-vibrator-vibratepreset-i.md) type with the preset effect. <br>To stop custom vibration ([VibrateFromFile](arkts-sensorservice-vibrator-vibratefromfile-i.md) and [VibrateFromPattern](arkts-sensorservice-vibrator-vibratefrompattern-i.md)), use [vibrator.stopVibration<sup>10+</sup>](#stopvibration-3). The value of **stopMode** must match the **VibrateEffect** type used to start vibration. Otherwise, the stop operation may fail. |
| callback | [AsyncCallback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-asynccallback-i.md)&lt;void&gt; | Yes | Callback used to return the result. If the vibration stops, **err** is **undefined**; otherwise, **err** is an error object. The callback result can be used to check whether the vibration is stopped successfully. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission <br> required to call the API. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; <br> 2. Incorrect parameter types; 3. Parameter verification failed. |

**Examples**

Stop vibration of the specified duration.

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

// Use try catch to capture possible exceptions.
try {
  // Start vibration of the specified duration.
  vibrator.startVibration({
    type: 'time',
    duration: 1000,
  }, {
    id: 0,
    usage: 'alarm' // The switch control is subject to the selected type.
  }, (error: BusinessError) => {
    if (error) {
      console.error(`Failed to start vibration. Code: ${error.code}, message: ${error.message}`);
      return;
    }
    console.info('Succeed in starting vibration');
  });
} catch (err) {
  let e: BusinessError = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}

try {
  // Stop vibration in VIBRATOR_STOP_MODE_TIME mode.
  vibrator.stopVibration(vibrator.VibratorStopMode.VIBRATOR_STOP_MODE_TIME, (error: BusinessError) => {
    if (error) {
      console.error(`Failed to stop vibration. Code: ${error.code}, message: ${error.message}`);
      return;
    }
    console.info('Succeed in stopping vibration');
  })
} catch (err) {
  let e: BusinessError = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```

Stop preset vibration.

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  // Start vibration based on a preset effect.
  vibrator.startVibration({
    type: 'preset',
    effectId: 'haptic.notice.success',
    count: 1,
  }, {
    id: 0,
    usage: 'notification' // The switch control is subject to the selected type.
  }, (error: BusinessError) => {
    if (error) {
      console.error(`Failed to start vibration. Code: ${error.code}, message: ${error.message}`);
      return;
    }
    console.info('Succeed in starting vibration');
  });
} catch (err) {
  let e: BusinessError = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}

try {
  // Stop vibration in VIBRATOR_STOP_MODE_PRESET mode.
  vibrator.stopVibration(vibrator.VibratorStopMode.VIBRATOR_STOP_MODE_PRESET, (error: BusinessError) => {
    if (error) {
      console.error(`Failed to stop vibration. Code: ${error.code}, message: ${error.message}`);
      return;
    }
    console.info('Succeed in stopping vibration');
  })
} catch (err) {
  let e: BusinessError = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```


## stopVibration

```TypeScript
function stopVibration(callback: AsyncCallback<void>): void
```

Stops vibration in all modes. If the API is called successfully, the vibrator stops vibrating. This API uses an asynchronous callback to return the result. This method is used to stop all types of vibration on the device (including **VibrateTime**, **VibratePreset**, **VibrateFromFile**, and **VibrateFromPattern**). This API is applicable to scenarios where all types of vibration need to be stopped immediately, such as when an app exits or a page is switched. Unlike **vibrator.stopVibration** (**#vibratorstopvibration9**) which requires the stop mode to be specified, this method does not require the stop mode to be specified and can stop all types of vibration, including custom vibration.

**Since:** 10

**Required permissions:** [ohos.permission.VIBRATE](../../../security/AccessToken/permissions-for-all.md#ohospermissionvibrate)

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-vibrator-function stopVibration(callback: AsyncCallback<void>): void--><!--Device-vibrator-function stopVibration(callback: AsyncCallback<void>): void-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [AsyncCallback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-asynccallback-i.md)&lt;void&gt; | Yes | Callback used to return the result. If the vibrator stops vibration successfully, **err** is **undefined**; otherwise, **err** is an error object, which contains the error code and error information. The callback result can be used to check whether all types of vibration are stopped successfully. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission <br> required to call the API. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

// Use try catch to capture possible exceptions.
try {
  // Stop vibration in all modes.
  vibrator.stopVibration((error: BusinessError) => {
    if (error) {
      console.error(`Failed to stop vibration. Code: ${error.code}, message: ${error.message}`);
      return;
    }
    console.info('Succeed in stopping vibration');
  })
} catch (error) {
  let e: BusinessError = error as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```


## stopVibration

```TypeScript
function stopVibration(): Promise<void>
```

Stops vibration in all modes. If the API is called successfully, the vibrator stops vibrating. This API returns the result asynchronously through a promise. This method is used to stop all types of vibration on the device (including **VibrateTime**, **VibratePreset**, **VibrateFromFile**, and **VibrateFromPattern**). This API is applicable to scenarios where all types of vibration need to be stopped immediately, such as when an app exits or a page is switched. If the API is called successfully, the promise returns a value through **resolve**. If the operation fails, an error object is returned. Unlike **vibrator.stopVibration** (**#vibratorstopvibration9-1**) which requires the stop mode to be specified, this method does not require the stop mode to be specified and can stop all types of vibration, including custom vibration.

**Since:** 10

**Required permissions:** [ohos.permission.VIBRATE](../../../security/AccessToken/permissions-for-all.md#ohospermissionvibrate)

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-vibrator-function stopVibration(): Promise<void>--><!--Device-vibrator-function stopVibration(): Promise<void>-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise used to return the result. If the API is called successfully, the promise returns a value through **resolve**, indicating that all types of vibration are stopped successfully. If the call fails, the promise returns an error object through **reject**. The error object contains the error code and error message, which can be used to locate the cause of the vibration stop failure. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission <br> required to call the API. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

// Use try catch to capture possible exceptions.
try {
  // Stop vibration in all modes.
  vibrator.stopVibration().then(() => {
    console.info('Succeed in stopping vibration');
  }, (error: BusinessError) => {
    console.error(`Failed to stop vibration. Code: ${error.code}, message: ${error.message}`);
  });
} catch (error) {
  let e: BusinessError = error as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```


## stopVibration

```TypeScript
function stopVibration(param?: VibratorInfoParam): Promise<void>
```

Stops vibration of a specified device. If no parameters are passed, this API stops all vibrators of the local device by default. This API returns the result asynchronously through a promise. This method is used to stop vibration of a specified device or vibrator in a multi-device and multi-vibrator scenario. If no parameter is passed, this API stops all vibrators of the local device by default. If **VibratorInfoParam** is passed, a specific vibrator of a remote device can be specified. If the API is called successfully, the promise returns a value through **resolve**. If the operation fails, an error object is returned. Compared with **vibrator.stopVibration** (**#vibratorstopvibration10-1**) with no parameters passed, this API adds the optional parameter **VibratorInfoParam** to specify the vibrator to stop. **vibrator.stopVibration** stops all vibrators of the local device.

**Since:** 19

**Required permissions:** [ohos.permission.VIBRATE](../../../security/AccessToken/permissions-for-all.md#ohospermissionvibrate)

<!--Device-vibrator-function stopVibration(param?: VibratorInfoParam): Promise<void>--><!--Device-vibrator-function stopVibration(param?: VibratorInfoParam): Promise<void>-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| param | [VibratorInfoParam](arkts-sensorservice-vibrator-vibratorinfoparam-i.md) | No | Information about the device and vibrator whose vibration needs to be stopped. If no parameter is passed, all types of vibration on the local device is stopped by default. The default value of **deviceId** is **-1** (local device), and the default value of **vibratorId** is **0** (all vibrators on the device). You can obtain the values of **deviceId** and **vibratorId** by calling [vibrator.getVibratorInfoSync](arkts-sensorservice-vibrator-getvibratorinfosync-f.md) or vibrator.on. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise used to return the result. If the API is called successfully, the promise returns a value through **resolve**, indicating that the vibration of a specified device is stopped successfully. If the call fails, the promise returns an error object through **reject**. The error object contains the error code and error message, which can be used to locate the cause of the vibration stop failure. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission <br> required to call the API. |
| [14600101](../errorcode-vibrator.md#14600101-device-operation-failed) | Device operation failed. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

function vibratorDemo() {
  // Query information about all vibrators.
  const vibratorInfoList: vibrator.VibratorInfo[] = vibrator.getVibratorInfoSync();
  // Obtain the target vibrator based on the actual service logic. The following example shows how to obtain the local vibrator. You need to adjust the filtering logic as required.
  const targetVibrator = vibratorInfoList.find((vibrator: vibrator.VibratorInfo) => {
    return vibrator.isLocalVibrator;
  });
  if (!targetVibrator) {
    return;
  }
  // Call vibrator.startVibration to start vibration.
  // ...

  // Use try catch to capture possible exceptions.
  try {
    // Stop the vibration based on the actual service scenario.
    vibrator.stopVibration({ deviceId: targetVibrator.deviceId, vibratorId: targetVibrator.vibratorId }).then(() => {
      console.info('Succeed in stopping vibration');
    }, (error: BusinessError) => {
      console.error(`Failed to stop vibration. Code: ${error.code}, message: ${error.message}`);
    });
  } catch (error) {
    let e: BusinessError = error as BusinessError;
    console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
  }
}
```
