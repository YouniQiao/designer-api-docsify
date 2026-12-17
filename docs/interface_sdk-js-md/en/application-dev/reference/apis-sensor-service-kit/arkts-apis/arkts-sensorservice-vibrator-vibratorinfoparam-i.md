# VibratorInfoParam

```TypeScript
interface VibratorInfoParam
```

Defines the vibrator parameters. This API defines information about the device and vibrator to be queried or controlled. If **VibratorInfoParam** is left unspecified, an API applies to all vibrators of the local device by default.

**Since:** 19

<!--Device-vibrator-interface VibratorInfoParam--><!--Device-vibrator-interface VibratorInfoParam-End-->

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

<!--Device-VibratorInfoParam-deviceId?: int--><!--Device-VibratorInfoParam-deviceId?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## vibratorId

```TypeScript
vibratorId?: number
```

Vibrator ID. The default value is **0**, indicating all vibrators on the device. Use scenarios: This parameter is used when a vibrator needs to be specified on a device with multiple vibrators. If this parameter is not specified, all vibrators on the device are controlled by default. Since API version 19, the vibrator ID can be obtained by calling [getVibratorInfoSync](arkts-sensorservice-vibrator-getvibratorinfosync-f.md) or on.

**Type:** number

**Since:** 19

<!--Device-VibratorInfoParam-vibratorId?: int--><!--Device-VibratorInfoParam-vibratorId?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
