# ContinuousParam

```TypeScript
interface ContinuousParam
```

Defines the parameters for continuous vibration. This API defines the **options** parameter used in [VibratorPatternBuilder.addContinuousEvent](arkts-sensorservice-vibrator-vibratorpatternbuilder-c.md#addcontinuousevent), which specifies the vibration intensity, frequency, vibration adjustment curve, and channel ID of a long vibration event.

**Since:** 18

<!--Device-vibrator-interface ContinuousParam--><!--Device-vibrator-interface ContinuousParam-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## frequency

```TypeScript
frequency?: number
```

Vibration frequency. This is an optional parameter. The value must be an integer within the range of [0,100]. The default value is **50**. If this parameter is not specified, the medium frequency is used by default.

**Type:** number

**Since:** 18

<!--Device-ContinuousParam-frequency?: int--><!--Device-ContinuousParam-frequency?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## index

```TypeScript
index?: number
```

Vibrator channel ID. This is an optional parameter. The value must be an integer within the range of [0,2]. The default value is **0**. Use scenarios: Different channels correspond to different vibrator components. This parameter is applicable to fine-grained control of multi-vibrator devices. If this parameter is not specified, channel 0 is used by default.

**Type:** number

**Since:** 18

<!--Device-ContinuousParam-index?: int--><!--Device-ContinuousParam-index?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## intensity

```TypeScript
intensity?: number
```

Vibration intensity. This is an optional parameter. The value must be an integer within the range of [0,100]. The default value is **100**. If this parameter is not specified, the maximum intensity is used by default.

**Type:** number

**Since:** 18

<!--Device-ContinuousParam-intensity?: int--><!--Device-ContinuousParam-intensity?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## points

```TypeScript
points?: VibratorCurvePoint[]
```

Adjustment points of the vibration curve. Use scenarios: This method is applicable to interaction feedback scenarios where fine-grained control over the vibration intensity and frequency change trend is required. The array must contain four to 16 elements.

**Type:** [VibratorCurvePoint](arkts-sensorservice-vibrator-vibratorcurvepoint-i.md)[]

**Since:** 18

<!--Device-ContinuousParam-points?: VibratorCurvePoint[]--><!--Device-ContinuousParam-points?: VibratorCurvePoint[]-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
