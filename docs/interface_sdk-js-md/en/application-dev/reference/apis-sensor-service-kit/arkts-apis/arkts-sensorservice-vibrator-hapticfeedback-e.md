# HapticFeedback

```TypeScript
enum HapticFeedback
```

Defines the vibration effect. The frequency of the same vibration effect may vary depending on the vibrator, but the frequency trend remains consistent. These vibration effects are specific values of the **EffectId** parameter. For details about how to use them, see the sample code for delivering the [VibratePreset](arkts-sensorservice-vibrator-vibratepreset-i.md) vibration effect using [vibrator.startVibration<sup>9+</sup>](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1) or [vibrator.stopVibration<sup>9+</sup>](arkts-sensorservice-vibrator-stopvibration-f.md#stopvibration-1).

> **NOTE:** 
> 
> Preset effects vary according to devices. You are advised to call
> [vibrator.isSupportEffect<sup>10+</sup>](arkts-sensorservice-vibrator-issupporteffect-f.md#issupporteffect-1)
> or [vibrator.isSupportEffectSync](arkts-sensorservice-vibrator-issupporteffectsync-f.md) to check whether the device supports the preset effect before use.

**Since:** 12

<!--Device-vibrator-enum HapticFeedback--><!--Device-vibrator-enum HapticFeedback-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## EFFECT_HARD

```TypeScript
EFFECT_HARD = 'haptic.effect.hard'
```

Hard vibration, medium frequency. This effect is applicable to firm haptic feedback scenarios.

**Since:** 12

<!--Device-HapticFeedback-EFFECT_HARD = 'haptic.effect.hard'--><!--Device-HapticFeedback-EFFECT_HARD = 'haptic.effect.hard'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## EFFECT_IME_STRENGTH1

```TypeScript
EFFECT_IME_STRENGTH1 = 'haptic.grade.normal.strength1'
```

Vibration effect of the input method keyboard. The intensity is 1 (minimum intensity).

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-HapticFeedback-EFFECT_IME_STRENGTH1 = 'haptic.grade.normal.strength1'--><!--Device-HapticFeedback-EFFECT_IME_STRENGTH1 = 'haptic.grade.normal.strength1'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## EFFECT_IME_STRENGTH2

```TypeScript
EFFECT_IME_STRENGTH2 = 'haptic.grade.normal.strength2'
```

Vibration effect of the input method keyboard. The intensity is 2.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-HapticFeedback-EFFECT_IME_STRENGTH2 = 'haptic.grade.normal.strength2'--><!--Device-HapticFeedback-EFFECT_IME_STRENGTH2 = 'haptic.grade.normal.strength2'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## EFFECT_IME_STRENGTH3

```TypeScript
EFFECT_IME_STRENGTH3 = 'haptic.grade.normal.strength3'
```

Vibration effect of the input method keyboard. The intensity is 3 (medium intensity).

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-HapticFeedback-EFFECT_IME_STRENGTH3 = 'haptic.grade.normal.strength3'--><!--Device-HapticFeedback-EFFECT_IME_STRENGTH3 = 'haptic.grade.normal.strength3'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## EFFECT_IME_STRENGTH4

```TypeScript
EFFECT_IME_STRENGTH4 = 'haptic.grade.normal.strength4'
```

Vibration effect of the input method keyboard. The intensity is 4.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-HapticFeedback-EFFECT_IME_STRENGTH4 = 'haptic.grade.normal.strength4'--><!--Device-HapticFeedback-EFFECT_IME_STRENGTH4 = 'haptic.grade.normal.strength4'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## EFFECT_IME_STRENGTH5

```TypeScript
EFFECT_IME_STRENGTH5 = 'haptic.grade.normal.strength5'
```

Vibration effect of the input method keyboard. The intensity is 5 (maximum intensity).

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-HapticFeedback-EFFECT_IME_STRENGTH5 = 'haptic.grade.normal.strength5'--><!--Device-HapticFeedback-EFFECT_IME_STRENGTH5 = 'haptic.grade.normal.strength5'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## EFFECT_NOTICE_FAILURE

```TypeScript
EFFECT_NOTICE_FAILURE = 'haptic.notice.fail'
```

Vibration for a failure notification. This effect is applicable to operation failure notification scenarios.

**Since:** 18

<!--Device-HapticFeedback-EFFECT_NOTICE_FAILURE = 'haptic.notice.fail'--><!--Device-HapticFeedback-EFFECT_NOTICE_FAILURE = 'haptic.notice.fail'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## EFFECT_NOTICE_SUCCESS

```TypeScript
EFFECT_NOTICE_SUCCESS = 'haptic.notice.success'
```

Vibration for a success notification. This effect is applicable to operation success notification scenarios.

**Since:** 18

<!--Device-HapticFeedback-EFFECT_NOTICE_SUCCESS = 'haptic.notice.success'--><!--Device-HapticFeedback-EFFECT_NOTICE_SUCCESS = 'haptic.notice.success'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## EFFECT_NOTICE_WARNING

```TypeScript
EFFECT_NOTICE_WARNING = 'haptic.notice.warning'
```

Vibration for an alert. This effect is applicable to risk warning notification scenarios.

**Since:** 18

<!--Device-HapticFeedback-EFFECT_NOTICE_WARNING = 'haptic.notice.warning'--><!--Device-HapticFeedback-EFFECT_NOTICE_WARNING = 'haptic.notice.warning'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## EFFECT_SHARP

```TypeScript
EFFECT_SHARP = 'haptic.effect.sharp'
```

Sharp vibration, high frequency. This effect is applicable to warning haptic feedback scenarios.

**Since:** 12

<!--Device-HapticFeedback-EFFECT_SHARP = 'haptic.effect.sharp'--><!--Device-HapticFeedback-EFFECT_SHARP = 'haptic.effect.sharp'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## EFFECT_SOFT

```TypeScript
EFFECT_SOFT = 'haptic.effect.soft'
```

Soft vibration, low frequency. This effect is applicable to soft haptic feedback scenarios.

**Since:** 12

<!--Device-HapticFeedback-EFFECT_SOFT = 'haptic.effect.soft'--><!--Device-HapticFeedback-EFFECT_SOFT = 'haptic.effect.soft'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
