# ConnectionParam

```TypeScript
enum ConnectionParam
```

Enumerates connection parameter types.

**Since:** 22

<!--Device-ble-enum ConnectionParam--><!--Device-ble-enum ConnectionParam-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## BALANCED

```TypeScript
BALANCED = 2
```

Balanced mode. The delay and power consumption are balanced. If no connection parameter update is requested, this is the default value.

**Since:** 22

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionParam-BALANCED = 2--><!--Device-ConnectionParam-BALANCED = 2-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## HIGH

```TypeScript
HIGH = 3
```

High-speed mode. Data transmission is fast, but the power consumption is high.

<br>- This connection parameter should be used when a large amount of data needs to be quickly transmitted. After the transmission is complete, the BALANCED connection parameter should be requested to reduce power consumption.

**Since:** 22

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionParam-HIGH = 3--><!--Device-ConnectionParam-HIGH = 3-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## LOW_POWER

```TypeScript
LOW_POWER = 1
```

Low-power mode. Data transmission is slow, but the power consumption is low.

**Since:** 22

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionParam-LOW_POWER = 1--><!--Device-ConnectionParam-LOW_POWER = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
