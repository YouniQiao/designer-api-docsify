# getEffectInfoSync

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## getEffectInfoSync

```TypeScript
function getEffectInfoSync(effectId: string, param?: VibratorInfoParam): EffectInfo
```

Obtains the preset vibration effect based on the device ID and vibrator ID to determine whether the preset vibration effect is supported by the specified vibrator of the specified device. <br>This method is used to check whether a specified vibrator of a specified device supports a preset vibration effect in a multi-device and multi-vibrator scenario. If **param** is not passed, the local device is queried by default. This method is used to check the availability of the effect before triggering vibration, preventing poor vibration effects on devices or vibrators that do not support the effect. The **EffectInfo** object is returned. The **isEffectSupported** field indicates whether the preset vibration effect is supported. If **true** is returned, the effect can be directly used in **startVibration** (**#vibratorstartvibration9**). If **false** is returned, using the effect ID to trigger vibration may result in poor effect. To query whether a preset vibration effect is supported across devices, use **getEffectInfoSync**. To query whether a preset vibration effect is supported on the local device, use **isSupportEffect**.

**Since:** 19

<!--Device-vibrator-function getEffectInfoSync(effectId: string, param?: VibratorInfoParam): EffectInfo--><!--Device-vibrator-function getEffectInfoSync(effectId: string, param?: VibratorInfoParam): EffectInfo-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| effectId | string | Yes | ID of the preset vibration effect to be confirmed. The value can contain a maximum of 64 characters. If the length exceeds 64 characters, the first 64 characters are used. Use scenarios: The preset vibration effects may vary depending on the device. You need to pass the specific effect ID to check whether the effect is supported. For details about the values, see [EffectId](arkts-sensorservice-vibrator-effectid-e.md) and [HapticFeedback](arkts-sensorservice-vibrator-hapticfeedback-e.md). |
| param | [VibratorInfoParam](arkts-sensorservice-vibrator-vibratorinfoparam-i.md) | No | Information about the device and vibrator to be queried. If **param** is not specified, the local device is queried by default. The default value of **deviceId** is **-1** (local device), and the default value of **vibratorId** is **0** (all vibrators on the device). You can obtain the values of **deviceId** and **vibratorId** by calling [vibrator.getVibratorInfoSync](arkts-sensorservice-vibrator-getvibratorinfosync-f.md) or vibrator.on. |

**Return value:**

| Type | Description |
| --- | --- |
| [EffectInfo](arkts-sensorservice-vibrator-effectinfo-i.md) | Preset vibration effect information. If the value of **isEffectSupported** is **true**, the effect is supported and can be used in [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1). If the value is **false**, the effect is not supported and using the effect ID to trigger vibration may result in poor effect. |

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
  const effectInfo: vibrator.EffectInfo = vibrator.getEffectInfoSync('haptic.clock.timer', { deviceId: 1, vibratorId: 3});
  console.info(`isEffectSupported: ${effectInfo.isEffectSupported}`);
} catch (error) {
  let e: BusinessError = error as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```
