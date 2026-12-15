# BluetoothAddress

```TypeScript
export interface BluetoothAddress
```

Defines the address information of a Bluetooth device, including the address and address type.

**Since:** 21

<!--Device-common-export interface BluetoothAddress--><!--Device-common-export interface BluetoothAddress-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { common } from '@kit.ConnectivityKit';
```

## address

```TypeScript
address: string
```

Address of the Bluetooth device, for example, XX:XX:XX:XX:XX:XX.

**Type:** string

**Since:** 21

<!--Device-BluetoothAddress-address: string--><!--Device-BluetoothAddress-address: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## addressType

```TypeScript
addressType: BluetoothAddressType
```

Address type, which can be the actual or virtual MAC address of the Bluetooth device.

**Type:** [BluetoothAddressType](arkts-connectivity-common-bluetoothaddresstype-e.md)

**Since:** 21

<!--Device-BluetoothAddress-addressType: BluetoothAddressType--><!--Device-BluetoothAddress-addressType: BluetoothAddressType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## rawAddressType

```TypeScript
rawAddressType?: BluetoothRawAddressType
```

Bluetooth device address type defined by the Bluetooth protocol, which can be **Public** or **Random**. For details about the default value, see the related API description. If no value is passed, the default address type of the system is used.

**Type:** [BluetoothRawAddressType](arkts-connectivity-common-bluetoothrawaddresstype-e.md)

**Since:** 23

<!--Device-BluetoothAddress-rawAddressType?: BluetoothRawAddressType--><!--Device-BluetoothAddress-rawAddressType?: BluetoothRawAddressType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
