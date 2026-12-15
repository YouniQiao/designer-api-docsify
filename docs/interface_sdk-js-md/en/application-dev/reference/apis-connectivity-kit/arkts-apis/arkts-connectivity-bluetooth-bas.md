# @ohos.bluetooth.bas(Bluetooth BAS Module)

The BAS module provides APIs for battery services, including reading the battery level and listening for changes in the battery level of a peer device.

**Since:** 26.0.0

<!--Device-unnamed-declare namespace bas--><!--Device-unnamed-declare namespace bas-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { bas } from '@kit.ConnectivityKit';
```

## Summary

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [getRemoteDeviceBatteryInfo](arkts-connectivity-bas-getremotedevicebatteryinfo-f-sys.md#getremotedevicebatteryinfo-1) | Queries the battery level of a peer device. This API uses a promise to return the result. |
| [isBasSupported](arkts-connectivity-bas-isbassupported-f-sys.md#isbassupported-1) | Checks whether the local device can obtain the battery level of a peer device. |
| [offBatteryChange](arkts-connectivity-bas-offbatterychange-f-sys.md#offbatterychange-1) | Unsubscribes from battery level change events of a peer device. |
| [onBatteryChange](arkts-connectivity-bas-onbatterychange-f-sys.md#onbatterychange-1) | Subscribes to battery level change events of a peer device. This API uses an asynchronous callback to return the result. |
<!--DelEnd-->

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [BatteryInfo](arkts-connectivity-bas-batteryinfo-i-sys.md) | Describes the battery information of a device. |
<!--DelEnd-->

<!--Del-->
### Types(System API)

| Name | Description |
| --- | --- |
| [BluetoothAddress](arkts-connectivity-bas-bluetoothaddress-t-sys.md) | Bluetooth device address. |
<!--DelEnd-->
