# VibratePreset

```TypeScript
interface VibratePreset
```

Represents the preset vibration effect. When [vibrator.startVibration<sup>9+</sup>](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1) or [vibrator.startVibration<sup>9+</sup>](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-2) is called, the value of [VibrateEffect<sup>9+</sup>](arkts-sensorservice-vibrator-vibrateeffect-t.md) can be **VibratePreset**, indicating that the preset vibration effect is triggered. This mode is suitable for short vibration scenarios in interactive feedback (such as tapping, long-pressing, sliding, and dragging). You are advised to use this vibration type to maintain consistency with the system's overall vibration feedback experience.

**Since:** 9

<!--Device-vibrator-interface VibratePreset--><!--Device-vibrator-interface VibratePreset-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## count

```TypeScript
count?: number
```

Number of repeated vibrations. This parameter is optional. The default value is **1**. The value must be a positive integer. Use scenarios: This parameter is applicable to interaction feedback scenarios where the same vibration effect needs to be repeated for multiple times, for example, reminders for continuous tapping. If this parameter is not specified, the vibration is repeated once by default.

**Type:** number

**Since:** 9

<!--Device-VibratePreset-count?: int--><!--Device-VibratePreset-count?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## effectId

```TypeScript
effectId: string
```

Preset vibration effect ID. The value can contain a maximum of 64 characters. If the length exceeds 64 characters, the first 64 characters are used. Use scenarios: The preset vibration effects may vary depending on the device. You are advised to call [vibrator.isSupportEffect](arkts-sensorservice-vibrator-issupporteffect-f.md#issupporteffect-1) or [vibrator.isSupportEffectSync](arkts-sensorservice-vibrator-issupporteffectsync-f.md) to check whether the effect is supported. For details about the values, see [EffectId](arkts-sensorservice-vibrator-effectid-e.md) and [HapticFeedback](arkts-sensorservice-vibrator-hapticfeedback-e.md).

**Type:** string

**Since:** 9

<!--Device-VibratePreset-effectId: string--><!--Device-VibratePreset-effectId: string-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## intensity

```TypeScript
intensity?: number
```

Vibration adjustment strength. This is an optional parameter. The value must be an integer within the range of (0,100]. The default value is **100**. Use scenarios: This parameter is applicable to interactive feedback scenarios where the vibration intensity needs to be adjusted. If this parameter is not specified, the maximum intensity is used by default. If vibration intensity adjustment is not supported, the default vibration intensity will be used.

**Type:** number

**Since:** 12

<!--Device-VibratePreset-intensity?: int--><!--Device-VibratePreset-intensity?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## type

```TypeScript
type: 'preset'
```

The value **'preset'** means that vibration is triggered based on the specified effect. The value is fixed and cannot be changed.

**Type:** 'preset'

**Since:** 9

<!--Device-VibratePreset-type: 'preset'--><!--Device-VibratePreset-type: 'preset'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
