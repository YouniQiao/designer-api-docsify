# BluetoothAddressType

```TypeScript
export enum BluetoothAddressType
```

Enumerates the Bluetooth device address types defined by the Bluetooth subsystem. The actual MAC address of a Bluetooth device is private information. During device discovery, the Bluetooth subsystem assigns a virtual MAC address to each Bluetooth device and saves the mapping between the virtual MAC address and the actual MAC address. For details about the address types, see [Bluetooth Device Address Type](../../../connectivity/bluetooth/bluetooth-overview.md#bluetooth-device-address-type).

**Since:** 21

<!--Device-common-export enum BluetoothAddressType--><!--Device-common-export enum BluetoothAddressType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## REAL

```TypeScript
REAL = 2
```

Actual MAC address.

**Since:** 21

<!--Device-BluetoothAddressType-REAL = 2--><!--Device-BluetoothAddressType-REAL = 2-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## VIRTUAL

```TypeScript
VIRTUAL = 1
```

Virtual MAC address.

**Since:** 21

<!--Device-BluetoothAddressType-VIRTUAL = 1--><!--Device-BluetoothAddressType-VIRTUAL = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
