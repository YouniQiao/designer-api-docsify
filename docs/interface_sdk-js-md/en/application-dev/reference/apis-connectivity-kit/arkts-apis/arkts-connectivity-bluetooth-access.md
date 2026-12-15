# @ohos.bluetooth.access(Bluetooth Access Module)

The **access** module provides APIs for enabling and disabling Bluetooth and obtaining the Bluetooth status.

**Since:** 10

<!--Device-unnamed-declare namespace access--><!--Device-unnamed-declare namespace access-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { access } from '@kit.ConnectivityKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [addPersistentDeviceId](arkts-connectivity-access-addpersistentdeviceid-f.md#addpersistentdeviceid-1) | Stores the virtual MAC address of a Bluetooth device persistently. This API uses a promise to return the result. |
| [convertUuid](arkts-connectivity-access-convertuuid-f.md#convertuuid-1) | Converts the UUID of a specified format to a 128-bit UUID. |
| [deletePersistentDeviceId](arkts-connectivity-access-deletepersistentdeviceid-f.md#deletepersistentdeviceid-1) | Deletes the persistently stored virtual MAC address of a Bluetooth device. This API uses a promise to return the result. |
| [disableBluetooth](arkts-connectivity-access-disablebluetooth-f.md#disablebluetooth-1) | Disables Bluetooth. |
| [disableBluetoothAsync](arkts-connectivity-access-disablebluetoothasync-f.md#disablebluetoothasync-1) | Disables Bluetooth. This API uses a promise to return the result. |
| [enableBluetooth](arkts-connectivity-access-enablebluetooth-f.md#enablebluetooth-1) | Enables Bluetooth. |
| [enableBluetoothAsync](arkts-connectivity-access-enablebluetoothasync-f.md#enablebluetoothasync-1) | Enables Bluetooth. This API uses a promise to return the result. |
| [getPersistentDeviceIds](arkts-connectivity-access-getpersistentdeviceids-f.md#getpersistentdeviceids-1) | Obtains the persistently stored virtual MAC address of a Bluetooth device. |
| [getState](arkts-connectivity-access-getstate-f.md#getstate-1) | Obtains the Bluetooth state. |
| [isBluetoothSupported](arkts-connectivity-access-isbluetoothsupported-f.md#isbluetoothsupported-1) | Check whether a device supports Bluetooth. |
| [isValidRandomDeviceId](arkts-connectivity-access-isvalidrandomdeviceid-f.md#isvalidrandomdeviceid-1) | Checks whether the virtual MAC address of the peer device is valid. |
| [off('stateChange')](arkts-connectivity-access-off-f.md#offstatechange) | Disables listening for Bluetooth status change events of the local device. Since API version 18, the **ohos.permission.ACCESS_BLUETOOTH** permission is no longer verified. |
| [on('stateChange')](arkts-connectivity-access-on-f.md#onstatechange) | Enables listening for Bluetooth status change events of the local device. This API uses an asynchronous callback to return the result. Since API version 18, the **ohos.permission.ACCESS_BLUETOOTH** permission is no longer verified. |
| [startSnoopCapture](arkts-connectivity-access-startsnoopcapture-f.md#startsnoopcapture-1) | Start capturing HCI packet and returns a socket file descriptor carrying the real-time HCI data stream. |
| [stopSnoopCapture](arkts-connectivity-access-stopsnoopcapture-f.md#stopsnoopcapture-1) | Stop capturing HCI packet. |

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [factoryReset](arkts-connectivity-access-factoryreset-f-sys.md#factoryreset-1) | Restores the Bluetooth factory settings. This API uses an asynchronous callback to return the result. |
| [factoryReset](arkts-connectivity-access-factoryreset-f-sys.md#factoryreset-2) | Restores the Bluetooth factory settings. This API uses a promise to return the result. |
| [getLocalAddress](arkts-connectivity-access-getlocaladdress-f-sys.md#getlocaladdress-1) | Obtains the Bluetooth address of the local device. |
| [notifyDialogResult](arkts-connectivity-access-notifydialogresult-f-sys.md#notifydialogresult-1) | Notifies the Bluetooth service of the user's action in operating the Bluetooth switch dialog. This API uses a promise to return the result. |
| [restrictBluetooth](arkts-connectivity-access-restrictbluetooth-f-sys.md#restrictbluetooth-1) | Restricts the BR/EDR capability of this Bluetooth device, after which, the classic Bluetooth function of the device is restricted. This method applies to scenarios where only BLE is required. This API uses a promise to return the result. |
<!--DelEnd-->

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [NotifyDialogResultParams](arkts-connectivity-access-notifydialogresultparams-i-sys.md) | Defines the user's action in operating the Bluetooth switch dialog. |
<!--DelEnd-->

### Enums

| Name | Description |
| --- | --- |
| [BluetoothState](arkts-connectivity-access-bluetoothstate-e.md) | Enumerates the Bluetooth states. |

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [DialogType](arkts-connectivity-access-dialogtype-e-sys.md) | Enumerates the dialog types. |
<!--DelEnd-->
