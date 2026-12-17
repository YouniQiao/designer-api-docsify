# VibratorStopMode

```TypeScript
enum VibratorStopMode
```

Enumerates vibration stop modes. This type is used to specify the vibration stop mode when [vibrator.stopVibration<sup>9+</sup>](arkts-sensorservice-vibrator-stopvibration-f.md#stopvibration-2) or [vibrator.stopVibration<sup>9+</sup>](arkts-sensorservice-vibrator-stopvibration-f.md#stopvibration-1) is called. The stop mode must correspond to the mode delivered in [VibrateEffect<sup>9+</sup>](arkts-sensorservice-vibrator-vibrateeffect-t.md). **VIBRATOR_STOP_MODE_TIME** corresponds to the **VibrateTime** type, and **VIBRATOR_STOP_MODE_PRESET** corresponds to the **VibratePreset** type.

**Since:** 8

<!--Device-vibrator-enum VibratorStopMode--><!--Device-vibrator-enum VibratorStopMode-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## VIBRATOR_STOP_MODE_PRESET

```TypeScript
VIBRATOR_STOP_MODE_PRESET = 'preset'
```

Vibration of the [VibratePreset](arkts-sensorservice-vibrator-vibratepreset-i.md) type (preset **EffectId** mode). The value must correspond to the **VibratePreset** type used in **startVibration**.

**Since:** 8

<!--Device-VibratorStopMode-VIBRATOR_STOP_MODE_PRESET = 'preset'--><!--Device-VibratorStopMode-VIBRATOR_STOP_MODE_PRESET = 'preset'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## VIBRATOR_STOP_MODE_TIME

```TypeScript
VIBRATOR_STOP_MODE_TIME = 'time'
```

Vibration of the [VibrateTime](arkts-sensorservice-vibrator-vibratetime-i.md) type (duration mode). The value must correspond to the **VibrateTime** type used in **startVibration**.

**Since:** 8

<!--Device-VibratorStopMode-VIBRATOR_STOP_MODE_TIME = 'time'--><!--Device-VibratorStopMode-VIBRATOR_STOP_MODE_TIME = 'time'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
