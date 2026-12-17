# Usage

```TypeScript
type Usage = 'unknown' | 'alarm' | 'ring' | 'notification' | 'communication' | 'touch' | 'media' | 'physicalFeedback' | 'simulateReality'
```

Enumerates the vibration scenarios. Different **usage** values correspond to different system vibration control rules. You need to select a proper **usage** value based on the actual service scenario.

<!--RP1End-->

**Since:** 9

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-vibrator-type Usage = 'unknown' | 'alarm' | 'ring' | 'notification' | 'communication' |  'touch' | 'media' | 'physicalFeedback' | 'simulateReality'--><!--Device-vibrator-type Usage = 'unknown' | 'alarm' | 'ring' | 'notification' | 'communication' |  'touch' | 'media' | 'physicalFeedback' | 'simulateReality'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

| Type | Description |
| --- | --- |
| 'unknown' | Unknown vibration scenario, lowest priority. This parameter has a fixed value of **unknown**. It is not controlled by any specific vibration switch. |
| 'alarm' | Alarm vibration scenario. This parameter has a fixed value of **alarm**. It is controlled by the alarm vibration switch. |
| 'ring' | Ringing vibration scenario. This parameter has a fixed value of **ring**. It is controlled by the ring vibration switch. |
| 'notification' | Notification vibration scenario. This parameter has a fixed value of **notification**. It is controlled by the notification vibration switch. |
| 'communication' | Communication vibration scenario. This parameter has a fixed value of **communication**. It is controlled by the communication vibration switch. |
| 'touch' | Touch vibration scenario. This parameter has a fixed value of **touch**. It is controlled by the haptic vibration switch. |
| 'media' | Multimedia vibration scenario. This parameter has a fixed value of **media**. It is controlled by the media vibration switch. |
| 'physicalFeedback' | Physical feedback vibration scenario. This parameter has a fixed value of **physicalFeedback**. It is controlled by the physical feedback vibration switch. |
| 'simulateReality' | Simulated reality vibration scenario. This parameter has a fixed value of **simulateReality**. It is controlled by the simulated reality vibration switch. |
