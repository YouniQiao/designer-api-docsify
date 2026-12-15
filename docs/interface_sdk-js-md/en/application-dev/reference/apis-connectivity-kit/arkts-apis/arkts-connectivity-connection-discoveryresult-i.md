# DiscoveryResult

```TypeScript
interface DiscoveryResult
```

Scan result reported after a device is discovered.

**Since:** 18

<!--Device-connection-interface DiscoveryResult--><!--Device-connection-interface DiscoveryResult-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## deviceClass

```TypeScript
deviceClass: DeviceClass
```

Type of the discovered device.

**Type:** [DeviceClass](arkts-connectivity-connection-deviceclass-i.md)

**Since:** 18

**Model restriction:** This API can be used only in the stage model.

<!--Device-DiscoveryResult-deviceClass: DeviceClass--><!--Device-DiscoveryResult-deviceClass: DeviceClass-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## deviceId

```TypeScript
deviceId: string
```

Address of the discovered device.

For information security purposes, the device address obtained here is a virtual MAC address.

<br>- The address of a paired device does not change. <br>- If the Bluetooth switch of the device is restarted, the virtual address obtained again changes immediately. <br>- If pairing is canceled, the Bluetooth subsystem decides when to change the address later based on the actual usage of the address. If another application is using the address, it is not changed immediately. <br>- To persist this address, use the [access.addPersistentDeviceId](arkts-connectivity-access-addpersistentdeviceid-f.md) method.

**Type:** string

**Since:** 18

**Model restriction:** This API can be used only in the stage model.

<!--Device-DiscoveryResult-deviceId: string--><!--Device-DiscoveryResult-deviceId: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## deviceName

```TypeScript
deviceName: string
```

Name of the discovered device.

**Type:** string

**Since:** 18

**Model restriction:** This API can be used only in the stage model.

<!--Device-DiscoveryResult-deviceName: string--><!--Device-DiscoveryResult-deviceName: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## rssi

```TypeScript
rssi: number
```

Signal strength of the discovered device, in dBm.

**Type:** number

**Since:** 18

**Model restriction:** This API can be used only in the stage model.

<!--Device-DiscoveryResult-rssi: int--><!--Device-DiscoveryResult-rssi: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## transport

```TypeScript
transport?: BluetoothTransport
```

The transport of the discovered device.

**Type:** [BluetoothTransport](arkts-connectivity-connection-bluetoothtransport-e.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-DiscoveryResult-transport?: BluetoothTransport--><!--Device-DiscoveryResult-transport?: BluetoothTransport-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
