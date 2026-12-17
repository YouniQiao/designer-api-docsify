# VibrateAttribute

```TypeScript
interface VibrateAttribute
```

Describes the vibration attribute. This parameter is used as the **attribute** parameter in the [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1) API to specify the vibrator ID, device ID, and vibration use scenario.

**Since:** 9

<!--Device-vibrator-interface VibrateAttribute--><!--Device-vibrator-interface VibrateAttribute-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## deviceId

```TypeScript
deviceId?: number
```

Device ID. The default value is **-1**, which indicates the local device. Use scenarios: This parameter is used when a remote device needs to be specified in a multi-device scenario. If this parameter is not set, the local device is controlled by default. Since API version 19, the device ID can be obtained by calling [getVibratorInfoSync](arkts-sensorservice-vibrator-getvibratorinfosync-f.md) or on.

**Type:** number

**Since:** 19

**Atomic service API:** This API can be used in atomic services since API version 19.

<!--Device-VibrateAttribute-deviceId?: int--><!--Device-VibrateAttribute-deviceId?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## id

```TypeScript
id?: number
```

Vibrator ID. The default value is **0**. Use scenarios: When there are multiple vibrators on the device, you can select a specific vibrator by specifying the vibrator ID to trigger vibration. You can query the vibrator ID by calling [getVibratorInfoSync](arkts-sensorservice-vibrator-getvibratorinfosync-f.md). If this parameter is not specified, the vibrator whose ID is **0** is used by default.

**Type:** number

**Since:** 9

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-VibrateAttribute-id?: int--><!--Device-VibrateAttribute-id?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## usage

```TypeScript
usage: Usage
```

Vibration scenario. The default value is **'unknown'**. The value must be an enum defined in [Usage](arkts-sensorservice-vibrator-usage-t.md). Different **usage** values correspond to different system vibration control rules. You need to select a proper **usage** value based on the actual service scenario.

**Type:** [Usage](arkts-sensorservice-vibrator-usage-t.md)

**Since:** 9

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-VibrateAttribute-usage: Usage--><!--Device-VibrateAttribute-usage: Usage-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
