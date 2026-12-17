# VibratorEventType

```TypeScript
enum VibratorEventType
```

Enumerates vibration event types. This parameter is used to specify the type of a vibration event in the **eventType** field of [VibratorEvent](arkts-sensorservice-vibrator-vibratorevent-i.md).

**Since:** 18

<!--Device-vibrator-enum VibratorEventType--><!--Device-vibrator-enum VibratorEventType-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## CONTINUOUS

```TypeScript
CONTINUOUS = 0
```

Long vibration. This method is applicable to scenarios where continuous vibration feedback is required, such as engine vibration and haptic vibration.

**Since:** 18

<!--Device-VibratorEventType-CONTINUOUS = 0--><!--Device-VibratorEventType-CONTINUOUS = 0-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## TRANSIENT

```TypeScript
TRANSIENT = 1
```

Short vibration. This method is applicable to scenarios where short vibration feedback is required, such as tapping and key feedback.

**Since:** 18

<!--Device-VibratorEventType-TRANSIENT = 1--><!--Device-VibratorEventType-TRANSIENT = 1-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
