# @ohos.bluetooth.common(Bluetooth Common Module)

This module provides Bluetooth common APIs and parameter types. The first batch of APIs allow applications to specify the MAC address and address type of the target device when calling [connection.pairDevice](arkts-connectivity-connection-pairdevice-f.md#pairdevice-1).

**Since:** 21

<!--Device-unnamed-declare namespace common--><!--Device-unnamed-declare namespace common-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { common } from '@kit.ConnectivityKit';
```

## Summary

### Interfaces

| Name | Description |
| --- | --- |
| [BluetoothAddress](arkts-connectivity-common-bluetoothaddress-i.md) | Defines the address information of a Bluetooth device, including the address and address type. |

### Enums

| Name | Description |
| --- | --- |
| [BluetoothAddressType](arkts-connectivity-common-bluetoothaddresstype-e.md) | Enumerates the Bluetooth device address types defined by the Bluetooth subsystem. The actual MAC address of a Bluetooth device is private information. During device discovery, the Bluetooth subsystem assigns a virtual MAC address to each Bluetooth device and saves the mapping between the virtual MAC address and the actual MAC address. For details about the address types, see [Bluetooth Device Address Type](../../../connectivity/bluetooth/bluetooth-overview.md#bluetooth-device-address-type). |
| [BluetoothRawAddressType](arkts-connectivity-common-bluetoothrawaddresstype-e.md) | Enumerates the Bluetooth device address types defined by the Bluetooth protocol. For details about the address types, see [Bluetooth Device Address Type](../../../connectivity/bluetooth/bluetooth-overview.md#bluetooth-device-address-type). |
