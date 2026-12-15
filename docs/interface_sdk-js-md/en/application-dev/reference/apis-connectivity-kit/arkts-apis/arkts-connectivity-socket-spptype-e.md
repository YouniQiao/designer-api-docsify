# SppType

```TypeScript
enum SppType
```

Enumerates the Bluetooth socket types.

<br>- You need to select different socket types for different Bluetooth devices. <br>- You must use the L2CAP socket type for BLE devices. <br>- You are advised to use the RFCOMM socket type for BR/EDR devices. This mode enables dynamic negotiation of channels via the service UUID (that is, the process where devices automatically determine communication channels by querying the service UUID), while providing higher security and reliability.

**Since:** 10

<!--Device-socket-enum SppType--><!--Device-socket-enum SppType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## SPP_L2CAP

```TypeScript
SPP_L2CAP = 1
```

L2CAP socket for BR/EDR devices.

**Since:** 20

<!--Device-SppType-SPP_L2CAP = 1--><!--Device-SppType-SPP_L2CAP = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## SPP_L2CAP_BLE

```TypeScript
SPP_L2CAP_BLE = 2
```

L2CAP socket for BLE devices.

**Since:** 20

<!--Device-SppType-SPP_L2CAP_BLE = 2--><!--Device-SppType-SPP_L2CAP_BLE = 2-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## SPP_RFCOMM

```TypeScript
SPP_RFCOMM = 0
```

RFCOMM socket for BR/EDR devices.

**Since:** 10

<!--Device-SppType-SPP_RFCOMM = 0--><!--Device-SppType-SPP_RFCOMM = 0-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
