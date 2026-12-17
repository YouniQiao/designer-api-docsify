# VibratorEvent

```TypeScript
interface VibratorEvent
```

Enumerates vibration events. This API defines specific vibration events in the **events** array of [VibratorPattern](arkts-sensorservice-vibrator-vibratorpattern-i.md).

**Since:** 18

<!--Device-vibrator-interface VibratorEvent--><!--Device-vibrator-interface VibratorEvent-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## duration

```TypeScript
duration?: number
```

Vibration duration, in ms. This is an optional parameter. in ms. The value must be an integer within the range of (0,5000]. The default value is **48** for short vibration and **1000** for long vibration. Use scenarios: This parameter is used for interactive feedback of long and short vibration. If this parameter is not specified, the default duration of the corresponding type is used.

**Type:** number

**Since:** 18

<!--Device-VibratorEvent-duration?: int--><!--Device-VibratorEvent-duration?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## eventType

```TypeScript
eventType: VibratorEventType
```

Enumerates vibration event types. **CONTINUOUS (0)** indicates long vibration, and **TRANSIENT (1)** indicates short vibration.

**Type:** [VibratorEventType](arkts-sensorservice-vibrator-vibratoreventtype-e.md)

**Since:** 18

<!--Device-VibratorEvent-eventType: VibratorEventType--><!--Device-VibratorEvent-eventType: VibratorEventType-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## frequency

```TypeScript
frequency?: number
```

Vibration frequency. This is an optional parameter. The value must be an integer within the range of [0,100]. The default value is **50**. If this parameter is not specified, the medium frequency is used by default.

**Type:** number

**Since:** 18

<!--Device-VibratorEvent-frequency?: int--><!--Device-VibratorEvent-frequency?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## index

```TypeScript
index?: number
```

Vibrator channel ID. This is an optional parameter. The value must be an integer within the range of [0,2]. The default value is **0**. Use scenarios: Different channels correspond to different vibrator components. This parameter is applicable to fine-grained control of multi-vibrator devices. If this parameter is not specified, channel 0 is used by default.

**Type:** number

**Since:** 18

<!--Device-VibratorEvent-index?: int--><!--Device-VibratorEvent-index?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## intensity

```TypeScript
intensity?: number
```

Vibration intensity. This is an optional parameter. The value must be an integer within the range of [0,100]. The default value is **100**. If this parameter is not specified, the maximum intensity is used by default.

**Type:** number

**Since:** 18

<!--Device-VibratorEvent-intensity?: int--><!--Device-VibratorEvent-intensity?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## points

```TypeScript
points?: Array<VibratorCurvePoint>
```

Adjustment points of the vibration curve. Use scenarios: This method is applicable to interaction feedback scenarios where fine-grained control over the vibration intensity and frequency change trend is required. The array must contain four to 16 elements.

**Type:** Array&lt;[VibratorCurvePoint](arkts-sensorservice-vibrator-vibratorcurvepoint-i.md)&gt;

**Since:** 18

<!--Device-VibratorEvent-points?: Array<VibratorCurvePoint>--><!--Device-VibratorEvent-points?: Array<VibratorCurvePoint>-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## time

```TypeScript
time: number
```

Vibration start time, in ms. The value must be an integer within the range of (0,1800000]. This parameter is used to specify the start time of a vibration event in the sequence. The time values of multiple events cannot overlap.

**Type:** number

**Since:** 18

<!--Device-VibratorEvent-time: int--><!--Device-VibratorEvent-time: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
