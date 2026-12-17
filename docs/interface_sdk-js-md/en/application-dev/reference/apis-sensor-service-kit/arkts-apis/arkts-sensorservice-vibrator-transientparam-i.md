# TransientParam

```TypeScript
interface TransientParam
```

Defines the parameters for transient vibration. This API defines the **options** parameter used in [VibratorPatternBuilder.addContinuousEvent](arkts-sensorservice-vibrator-vibratorpatternbuilder-c.md#addcontinuousevent), which specifies the vibration intensity, frequency, and channel ID of a short vibration event.

**Since:** 18

<!--Device-vibrator-interface TransientParam--><!--Device-vibrator-interface TransientParam-End-->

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

<!--Device-TransientParam-frequency?: int--><!--Device-TransientParam-frequency?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## index

```TypeScript
index?: number
```

Vibrator channel ID. This is an optional parameter. The value must be an integer within the range of [0,2]. The default value is **0**. Use scenarios: Different channels correspond to different vibrator components. This parameter is applicable to fine-grained control of multi-vibrator devices. If this parameter is not specified, channel 0 is used by default.

**Type:** number

**Since:** 18

<!--Device-TransientParam-index?: int--><!--Device-TransientParam-index?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## intensity

```TypeScript
intensity?: number
```

Vibration intensity. This is an optional parameter. The value must be an integer within the range of [0,100]. The default value is **100**. If this parameter is not specified, the maximum intensity is used by default.

**Type:** number

**Since:** 18

<!--Device-TransientParam-intensity?: int--><!--Device-TransientParam-intensity?: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
