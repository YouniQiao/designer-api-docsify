# VibratorStatusEvent

```TypeScript
interface VibratorStatusEvent
```

Defines the vibrator status change event. This object is passed through the [vibrator.on callback when a vibrator goes online or offline.

**Since:** 19

<!--Device-vibrator-interface VibratorStatusEvent--><!--Device-vibrator-interface VibratorStatusEvent-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## deviceId

```TypeScript
deviceId: number
```

Device ID. It can be used in APIs such as [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1). and [stopVibration](arkts-sensorservice-vibrator-stopvibration-f.md#stopvibration-5) to specify the target device.

**Type:** number

**Since:** 19

<!--Device-VibratorStatusEvent-deviceId: int--><!--Device-VibratorStatusEvent-deviceId: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## isVibratorOnline

```TypeScript
isVibratorOnline: boolean
```

Whether a vibrator is online. The value **true** indicates that the vibrator is online and can be used to trigger vibration. The value **false** indicates that the vibrator is offline and cannot be used.

**Type:** boolean

**Since:** 19

<!--Device-VibratorStatusEvent-isVibratorOnline: boolean--><!--Device-VibratorStatusEvent-isVibratorOnline: boolean-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## timestamp

```TypeScript
timestamp: number
```

Event timestamp, in ms.

**Type:** number

**Since:** 19

<!--Device-VibratorStatusEvent-timestamp: long--><!--Device-VibratorStatusEvent-timestamp: long-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## vibratorCount

```TypeScript
vibratorCount: number
```

Number of vibrators on the device.

**Type:** number

**Since:** 19

<!--Device-VibratorStatusEvent-vibratorCount: int--><!--Device-VibratorStatusEvent-vibratorCount: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
