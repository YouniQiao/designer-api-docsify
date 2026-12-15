# OobData (System API)

```TypeScript
interface OobData
```

Represents the data object used for OOB pairing.

**Since:** 23

<!--Device-connection-interface OobData--><!--Device-connection-interface OobData-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## confirmationHash

```TypeScript
confirmationHash: Uint8Array
```

Confirmation hash, which contains 16 bytes.

**Type:** Uint8Array

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-OobData-confirmationHash: Uint8Array--><!--Device-OobData-confirmationHash: Uint8Array-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## deviceId

```TypeScript
deviceId: BluetoothAddress
```

Address information of the Bluetooth device.

<br>- When **OobData** is used, the **address**, **addressType**, and **rawAddressType** parameters in [BluetoothAddress](arkts-connectivity-common-bluetoothaddress-i.md) are mandatory, and **addressType** must be set to **REAL**.

**Type:** [BluetoothAddress](arkts-connectivity-connection-bluetoothaddress-t.md)

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-OobData-deviceId: BluetoothAddress--><!--Device-OobData-deviceId: BluetoothAddress-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## deviceName

```TypeScript
deviceName?: string
```

Bluetooth device name. If this parameter is not set, the default value is an empty string.

**Type:** string

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-OobData-deviceName?: string--><!--Device-OobData-deviceName?: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## deviceRole

```TypeScript
deviceRole?: DeviceRole
```

Bluetooth device role during connection. If this parameter is not set, the default value is **DEVICE_ROLE_PERIPHERAL_ONLY**.

**Type:** [DeviceRole](arkts-connectivity-connection-devicerole-e-sys.md)

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-OobData-deviceRole?: DeviceRole--><!--Device-OobData-deviceRole?: DeviceRole-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## randomizerHash

```TypeScript
randomizerHash?: Uint8Array
```

Random hash, which contains 16 bytes. If this parameter is not set, the default value is all 0s.

**Type:** Uint8Array

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-OobData-randomizerHash?: Uint8Array--><!--Device-OobData-randomizerHash?: Uint8Array-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.
