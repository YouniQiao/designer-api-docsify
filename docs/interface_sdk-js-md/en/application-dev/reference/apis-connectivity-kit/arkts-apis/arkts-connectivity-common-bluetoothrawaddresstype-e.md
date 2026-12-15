# BluetoothRawAddressType

```TypeScript
export enum BluetoothRawAddressType
```

Enumerates the Bluetooth device address types defined by the Bluetooth protocol. For details about the address types, see [Bluetooth Device Address Type](../../../connectivity/bluetooth/bluetooth-overview.md#bluetooth-device-address-type).

**Since:** 23

<!--Device-common-export enum BluetoothRawAddressType--><!--Device-common-export enum BluetoothRawAddressType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## PUBLIC

```TypeScript
PUBLIC = 0
```

Public device address type, which is allocated by the IEEE and is globally unique. The address remains unchanged permanently.

**Since:** 23

<!--Device-BluetoothRawAddressType-PUBLIC = 0--><!--Device-BluetoothRawAddressType-PUBLIC = 0-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## RANDOM

```TypeScript
RANDOM = 1
```

Random device address type, which is randomly generated and includes sub-types such as static random address and private random address. The address may change periodically.

**Since:** 23

<!--Device-BluetoothRawAddressType-RANDOM = 1--><!--Device-BluetoothRawAddressType-RANDOM = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
