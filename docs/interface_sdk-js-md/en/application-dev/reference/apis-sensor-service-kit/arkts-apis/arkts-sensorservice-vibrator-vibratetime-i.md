# VibrateTime

```TypeScript
interface VibrateTime
```

Represents vibration of the specified duration. This API provides basic control over the start and stop of vibration, but does not support customization of vibration intensity, frequency, or other parameters.

**Since:** 9

<!--Device-vibrator-interface VibrateTime--><!--Device-vibrator-interface VibrateTime-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## duration

```TypeScript
duration: number
```

Continuous vibration duration of the vibrator, in ms. The value must be an integer within the range of (0,1800000]. The maximum vibration duration varies with devices due to different component protection design specifications of drivers provided by different vendors. It is recommended that a single vibration duration be less than or equal to 10,000 ms (10s) to maximize user experience.

**Type:** number

**Since:** 9

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-VibrateTime-duration: int--><!--Device-VibrateTime-duration: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## type

```TypeScript
type: 'time'
```

The value is **'time'**, indicating vibration of the specified duration. The value is fixed and cannot be changed.

**Type:** 'time'

**Since:** 9

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-VibrateTime-type: 'time'--><!--Device-VibrateTime-type: 'time'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
