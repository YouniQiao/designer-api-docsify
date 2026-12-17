# VibrateFromPattern

```TypeScript
interface VibrateFromPattern
```

Defines the custom vibration effect. This mode is suitable for interactive feedback scenarios that require flexible combination of vibration events (such as realistic effects triggered by emoji packs, or feedback for in-game actions/mechanics). Compared with **VibrateFromFile**, which is designed for effects pre-defined in files and transfers vibration events as file descriptors, **VibrateFromPattern** offers more flexible arrangement and combination of vibration events, transferring them as an array of vibration events.

**Since:** 18

<!--Device-vibrator-interface VibrateFromPattern--><!--Device-vibrator-interface VibrateFromPattern-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## pattern

```TypeScript
pattern: VibratorPattern
```

A [VibratorPattern](arkts-sensorservice-vibrator-vibratorpattern-i.md) object returned by the [build](arkts-sensorservice-vibrator-vibratorpatternbuilder-c.md#build) method. You need to add vibration events using [VibratorPatternBuilder](arkts-sensorservice-vibrator-vibratorpatternbuilder-c.md) before calling the **build** method to generate a **VibratorPattern** object.

**Type:** [VibratorPattern](arkts-sensorservice-vibrator-vibratorpattern-i.md)

**Since:** 18

<!--Device-VibrateFromPattern-pattern: VibratorPattern--><!--Device-VibrateFromPattern-pattern: VibratorPattern-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## type

```TypeScript
type: 'pattern'
```

If the value is **'pattern'**, the vibrator vibrates based on the specified pattern. The value is fixed and cannot be changed.

**Type:** 'pattern'

**Since:** 18

<!--Device-VibrateFromPattern-type: 'pattern'--><!--Device-VibrateFromPattern-type: 'pattern'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
