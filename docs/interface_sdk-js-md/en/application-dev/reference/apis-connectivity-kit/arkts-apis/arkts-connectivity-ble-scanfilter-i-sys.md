# ScanFilter (System API)

```TypeScript
interface ScanFilter
```

Defines the scan filters for BLE advertising packet data. Only advertising packets that meet the filter criteria are reported.

**Since:** 10

<!--Device-ble-interface ScanFilter--><!--Device-ble-interface ScanFilter-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## irk

```TypeScript
irk?: Uint8Array
```

Identity Resolving Key (IRK), which is used to filter the BLE advertising packet that carries the resolvable private address ([BluetoothRawAddressType](arkts-connectivity-common-bluetoothrawaddresstype-e.md)).

The resolvable private address of a Bluetooth device changes over time. If the IRK and public address or static random address of the device are known, BLE advertising packets sent by the same Bluetooth device at different times can be filtered.

When this parameter is used, the address and address type must be specified by the address parameters in [ScanFilter](arkts-connectivity-ble-scanfilter-i.md). The address must be a valid public address or static random address, [addressType](arkts-connectivity-common-bluetoothaddresstype-e.md) must be set to **REAL**, and [rawAddressType](arkts-connectivity-common-bluetoothrawaddresstype-e.md) must be set based on the actual address. Otherwise, BLE broadcast packets carrying resolvable private addresses cannot be correctly filtered.

**Type:** Uint8Array

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-ScanFilter-irk?: Uint8Array--><!--Device-ScanFilter-irk?: Uint8Array-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.
