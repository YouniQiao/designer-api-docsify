# VibrateAttribute (System API)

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

## systemUsage

```TypeScript
systemUsage?: boolean
```

Indicates whether to bypass system management switches.

**Type:** boolean

**Since:** 12

<!--Device-VibrateAttribute-systemUsage?: boolean--><!--Device-VibrateAttribute-systemUsage?: boolean-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**System API:** This is a system API.
