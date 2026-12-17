# VibrateEffect

```TypeScript
type VibrateEffect = VibrateTime | VibratePreset | VibrateFromFile | VibrateFromPattern
```

Defines the vibration effect. This parameter is required for [vibrator.startVibration<sup>9+</sup>](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1) or [vibrator.startVibration<sup>9+</sup>](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-2).

**Since:** 9

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-vibrator-type VibrateEffect = VibrateTime | VibratePreset | VibrateFromFile | VibrateFromPattern--><!--Device-vibrator-type VibrateEffect = VibrateTime | VibratePreset | VibrateFromFile | VibrateFromPattern-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

| Type | Description |
| --- | --- |
| [VibrateTime](arkts-sensorservice-vibrator-vibratetime-i.md) | Triggers vibration based on a specified duration. This effect is applicable to basic scenarios where only the vibration duration needs to be controlled. |
| [VibratePreset](arkts-sensorservice-vibrator-vibratepreset-i.md) | Triggers vibration based on a preset effect. This effect is applicable to short vibration scenarios in interactive feedback. You are advised to use this effect to maintain consistent style with the overall vibration feedback experience of the system. |
| [VibrateFromFile](arkts-sensorservice-vibrator-vibratefromfile-i.md) | Triggers vibration based on a custom vibration configuration file. This effect is applicable to complex scenarios that require fine-grained vibration control. |
| [VibrateFromPattern](arkts-sensorservice-vibrator-vibratefrompattern-i.md) | Triggers vibration based on a custom effect. This effect is applicable to scenarios that require flexible combination of vibration events. |
