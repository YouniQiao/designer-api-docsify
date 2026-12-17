# VibratorCurvePoint

```TypeScript
interface VibratorCurvePoint
```

Defines the gain relative to the vibration intensity. This parameter is used in the **points** field of [ContinuousParam](arkts-sensorservice-vibrator-continuousparam-i.md) and [VibratorEvent](arkts-sensorservice-vibrator-vibratorevent-i.md) to precisely control the change trend of vibration intensity and frequency.

**Since:** 18

<!--Device-vibrator-interface VibratorCurvePoint--><!--Device-vibrator-interface VibratorCurvePoint-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## frequency

```TypeScript
frequency?: number
```

Change relative to the vibration frequency. This is an optional parameter. The value must be an integer within the range of [-100,100]. The default value is **0**. Use scenarios: This parameter is used for fine-tuning the vibration frequency in interactive feedback scenarios. A positive value indicates an increase in frequency, while a negative value indicates a decrease. If this parameter is not specified, the frequency remains unchanged by default.

**Type:** number

**Since:** 18

<!--Device-VibratorCurvePoint-frequency?: int--><!--Device-VibratorCurvePoint-frequency?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## intensity

```TypeScript
intensity?: number
```

Gain relative to the vibration intensity. This is an optional parameter. The value range is [0,1]. The default value is **1**. Use scenarios: This parameter is used for fine-tuning the vibration intensity in interactive feedback scenarios. A larger value indicates stronger vibration. If this parameter is not set, the maximum gain is used by default.

**Type:** number

**Since:** 18

<!--Device-VibratorCurvePoint-intensity?: double--><!--Device-VibratorCurvePoint-intensity?: double-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## time

```TypeScript
time: number
```

Start time offset, in ms. This parameter indicates the time position of the adjustment point in the vibration adjustment curve.

**Type:** number

**Since:** 18

<!--Device-VibratorCurvePoint-time: int--><!--Device-VibratorCurvePoint-time: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
