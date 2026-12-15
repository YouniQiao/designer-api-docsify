# MatchMode

```TypeScript
enum MatchMode
```

Enumerates the hardware match modes of BLE scan filters.

**Since:** 10

<!--Device-ble-enum MatchMode--><!--Device-ble-enum MatchMode-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## MATCH_MODE_AGGRESSIVE

```TypeScript
MATCH_MODE_AGGRESSIVE = 1
```

Reports advertising packets only if their signal strength is relatively low or they are transmitted sparsely within a short period of time.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-MatchMode-MATCH_MODE_AGGRESSIVE = 1--><!--Device-MatchMode-MATCH_MODE_AGGRESSIVE = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## MATCH_MODE_STICKY

```TypeScript
MATCH_MODE_STICKY = 2
```

Reports advertising packets only if their signal strength is high or they are transmitted intensively within a short period of time.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-MatchMode-MATCH_MODE_STICKY = 2--><!--Device-MatchMode-MATCH_MODE_STICKY = 2-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
