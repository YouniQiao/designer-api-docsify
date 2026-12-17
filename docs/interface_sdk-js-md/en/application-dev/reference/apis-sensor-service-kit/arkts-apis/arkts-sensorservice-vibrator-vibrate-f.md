# vibrate

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## vibrate

```TypeScript
function vibrate(duration: number, callback?: AsyncCallback<void>): void
```

Starts vibration with the specified effect and attribute.

> **NOTE:** 
> 
> This API is supported since API version 8 and deprecated since API version 9. You are advised to use
> [vibrator.startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1)
> instead.

**Since:** 8

**Deprecated since:** 9

**Substitutes:** [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1)(effect: VibrateEffect, attribute: VibrateAttribute, callback: AsyncCallback&lt;void&gt;)

**Required permissions:** [ohos.permission.VIBRATE](../../../security/AccessToken/permissions-for-all.md#ohospermissionvibrate)

<!--Device-vibrator-function vibrate(duration: number, callback?: AsyncCallback<void>): void--><!--Device-vibrator-function vibrate(duration: number, callback?: AsyncCallback<void>): void-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| duration | number | Yes | Vibration duration, in ms. The value must be an integer within the range of (0,1800000]. The maximum vibration duration varies with devices due to different component protection design specifications of drivers provided by different vendors. It is recommended that a single vibration duration be less than or equal to 10,000 ms (10s) to maximize user experience. |
| callback | [AsyncCallback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-asynccallback-i.md)&lt;void&gt; | No | Callback used to return the result. If the vibration starts, **err** is **undefined**; otherwise, **err** is an error object. Use scenarios: If this parameter is not specified, only the vibration is triggered and the callback result is not obtained. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

vibrator.vibrate(1000, (error: BusinessError) => {
  if (error) {
    console.error(`Failed to vibrate. Code: ${error.code}, message: ${error.message}`);
  } else {
    console.info('Succeed in vibrating');
  }
})
```


## vibrate

```TypeScript
function vibrate(duration: number): Promise<void>
```

Starts vibration with the specified effect and attribute.

> **NOTE:** 
> 
> This API is supported since API version 8 and deprecated since API version 9. You are advised to use
> [vibrator.startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-2) instead.

**Since:** 8

**Deprecated since:** 9

**Substitutes:** [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-2)(effect: VibrateEffect, attribute: VibrateAttribute)

**Required permissions:** [ohos.permission.VIBRATE](../../../security/AccessToken/permissions-for-all.md#ohospermissionvibrate)

<!--Device-vibrator-function vibrate(duration: number): Promise<void>--><!--Device-vibrator-function vibrate(duration: number): Promise<void>-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| duration | number | Yes | Vibration duration, in ms. The value must be an integer within the range of (0,1800000]. The maximum vibration duration varies with devices due to different component protection design specifications of drivers provided by different vendors. It is recommended that a single vibration duration be less than or equal to 10,000 ms (10s) to maximize user experience. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise used to return the result. If the API is called successfully, the promise returns a value through **resolve**, indicating that the vibration is started successfully. If the call fails, the promise returns an error object through **reject**. The error object contains the error code and error message. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

vibrator.vibrate(1000).then(() => {
  console.info('Succeed in vibrating');
}, (error: BusinessError) => {
  console.error(`Failed to vibrate. Code: ${error.code}, message: ${error.message}`);
});
```


## vibrate

```TypeScript
function vibrate(effectId: EffectId): Promise<void>
```

Starts vibration with the preset effect and attribute.

> **NOTE:** 
> 
> This API is supported since API version 8 and deprecated since API version 9. You are advised to use
> [vibrator.startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-2) instead.

**Since:** 8

**Deprecated since:** 9

**Substitutes:** [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-2)(effect: VibrateEffect, attribute: VibrateAttribute)

**Required permissions:** [ohos.permission.VIBRATE](../../../security/AccessToken/permissions-for-all.md#ohospermissionvibrate)

<!--Device-vibrator-function vibrate(effectId: EffectId): Promise<void>--><!--Device-vibrator-function vibrate(effectId: EffectId): Promise<void>-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| effectId | [EffectId](arkts-sensorservice-vibrator-effectid-e.md) | Yes | Preset vibration effect ID. The value can contain a maximum of 64 characters. If the length exceeds 64 characters, the first 64 characters are used. You are advised to use [vibrator.isSupportEffect](arkts-sensorservice-vibrator-issupporteffect-f.md#issupporteffect-1) or [vibrator.isSupportEffectSync](arkts-sensorservice-vibrator-issupporteffectsync-f.md) to check whether the effect is supported. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise used to return the result. If the API is called successfully, the promise returns a value through **resolve**, indicating that the vibration is started successfully. If the call fails, the promise returns an error object through **reject**. The error object contains the error code and error message. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

vibrator.vibrate(vibrator.EffectId.EFFECT_CLOCK_TIMER).then(() => {
  console.info('Succeed in vibrating');
}, (error: BusinessError) => {
  console.error(`Failed to vibrate. Code: ${error.code}, message: ${error.message}`);
});
```


## vibrate

```TypeScript
function vibrate(effectId: EffectId, callback?: AsyncCallback<void>): void
```

Starts vibration with the specified effect and attribute.

> **NOTE:** 
> 
> This API is supported since API version 8 and deprecated since API version 9. You are advised to use
> [vibrator.startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1)
> instead.

**Since:** 8

**Deprecated since:** 9

**Substitutes:** [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1)(effect: VibrateEffect, attribute: VibrateAttribute, callback: AsyncCallback&lt;void&gt;)

**Required permissions:** [ohos.permission.VIBRATE](../../../security/AccessToken/permissions-for-all.md#ohospermissionvibrate)

<!--Device-vibrator-function vibrate(effectId: EffectId, callback?: AsyncCallback<void>): void--><!--Device-vibrator-function vibrate(effectId: EffectId, callback?: AsyncCallback<void>): void-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| effectId | [EffectId](arkts-sensorservice-vibrator-effectid-e.md) | Yes | Preset vibration effect ID. The value can contain a maximum of 64 characters. If the length exceeds 64 characters, the first 64 characters are used. You are advised to use [vibrator.isSupportEffect](arkts-sensorservice-vibrator-issupporteffect-f.md#issupporteffect-1) or [vibrator.isSupportEffectSync](arkts-sensorservice-vibrator-issupporteffectsync-f.md) to check whether the effect is supported. |
| callback | [AsyncCallback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-asynccallback-i.md)&lt;void&gt; | No | Callback used to return the result. If the vibration starts, **err** is **undefined**; otherwise, **err** is an error object. Use scenarios: If this parameter is not specified, only the vibration is triggered and the callback result is not obtained. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

vibrator.vibrate(vibrator.EffectId.EFFECT_CLOCK_TIMER, (error: BusinessError) => {
  if (error) {
    console.error(`Failed to vibrate. Code: ${error.code}, message: ${error.message}`);
  } else {
    console.info('Succeed in vibrating');
  }
})
```
