# EffectInfo

```TypeScript
interface EffectInfo
```

Defines the preset effect. This object is returned through [vibrator.getEffectInfoSync](arkts-sensorservice-vibrator-geteffectinfosync-f.md), which is used to determine whether the preset vibration effect is supported by the specified vibrator of the specified device.

**Since:** 19

<!--Device-vibrator-interface EffectInfo--><!--Device-vibrator-interface EffectInfo-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## isEffectSupported

```TypeScript
isEffectSupported: boolean
```

Whether a preset effect is supported. If the value is **true**, the preset effect is supported and can be used in [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1). If the value is **false**, the effect is not supported and using the effect ID to trigger vibration may result in poor effect.

**Type:** boolean

**Since:** 19

<!--Device-EffectInfo-isEffectSupported: boolean--><!--Device-EffectInfo-isEffectSupported: boolean-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
