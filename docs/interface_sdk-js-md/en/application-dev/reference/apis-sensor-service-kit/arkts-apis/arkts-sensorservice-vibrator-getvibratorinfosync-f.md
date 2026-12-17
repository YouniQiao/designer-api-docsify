# getVibratorInfoSync

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## getVibratorInfoSync

```TypeScript
function getVibratorInfoSync(param?: VibratorInfoParam): Array<VibratorInfo>
```

Queries the vibrator list of one or all devices. This method is used to query the vibrator capabilities of a device and the vibrator IDs of a multi-vibrator device before triggering vibration, so that a proper vibrator can be selected to trigger vibration. If **param** is not specified, the vibrator information of all devices is queried. If **VibratorInfoParam** is passed, the vibrator information of a specified device or vibrator is queried. A **VibratorInfo** array is returned, which contains attributes such as **deviceId**, **vibratorId**, **deviceName**, **isHdHapticSupported**, **isSupportIntensity**, and **isLocalVibrator**. This array can be used to specify the vibrator and device in **startVibration** (**#vibratorstartvibration9**) and **stopVibration** (**#vibratorstopvibration19**).

**Since:** 19

<!--Device-vibrator-function getVibratorInfoSync(param?: VibratorInfoParam): Array<VibratorInfo>--><!--Device-vibrator-function getVibratorInfoSync(param?: VibratorInfoParam): Array<VibratorInfo>-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| param | [VibratorInfoParam](arkts-sensorservice-vibrator-vibratorinfoparam-i.md) | No | Information about the device and vibrator to be queried. If **param** is not specified, information about all vibrators of all devices is queried by default. The default value of **deviceId** is **-1**, indicating all devices are queried. The default value of **vibratorId** is **0**, indicating all vibrators of the device are queried. |

**Return value:**

| Type | Description |
| --- | --- |
| Array&lt;[VibratorInfo](arkts-sensorservice-vibrator-vibratorinfo-i.md)&gt; | Array of vibrator information. Each element contains attributes such as **deviceId**, **vibratorId**, **deviceName**, **isHdHapticSupported**, **isSupportIntensity**, and **isLocalVibrator**, which can be used to select the appropriate vibrator to trigger vibration or determine the vibration capability of the device. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  const vibratorInfoList: vibrator.VibratorInfo[] = vibrator.getVibratorInfoSync({ deviceId: 1, vibratorId: 3 });
  console.info(`vibratorInfoList: ${JSON.stringify(vibratorInfoList)}`);
  if (vibratorInfoList.length > 0 && vibratorInfoList[0].isSupportIntensity) {
    console.info('intensity adjustment is supported');
  }
} catch (error) {
  let e: BusinessError = error as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```
