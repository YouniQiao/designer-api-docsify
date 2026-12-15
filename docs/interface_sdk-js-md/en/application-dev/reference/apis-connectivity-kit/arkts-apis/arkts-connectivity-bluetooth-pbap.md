# @ohos.bluetooth.pbap(Bluetooth PBAP Module)

This module implements phone book access capabilities based on the [Phone Book Access Profile (PBAP)](../../../connectivity/bluetooth/terminology.md#pbap). It allows you to create a [PSE](../../../connectivity/bluetooth/terminology.md#pse) server instance and obtain the connection status of the Bluetooth phonebook service between devices. This module is applicable to scenarios where the local device functions as a PSE to provide phonebook access services for external devices. It helps you quickly implement Bluetooth phonebook sharing and connection management.

**Since:** 11

<!--Device-unnamed-declare namespace pbap--><!--Device-unnamed-declare namespace pbap-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { pbap } from '@kit.ConnectivityKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [createPbapClientProfile](arkts-connectivity-pbap-createpbapclientprofile-f.md#createpbapclientprofile-1) | Creates a [PCE](../../../connectivity/bluetooth/terminology.md#pce) instance. Through this instance, you can use the local device as the PCE and implement functions such as obtaining the phone book synchronization state and subscribing to phone book synchronization state change events. Typical use scenarios include the Bluetooth car kit accessing the phone book of a mobile phone as the PCE and cross-device contacts synchronization. |
| [createPbapServerProfile](arkts-connectivity-pbap-createpbapserverprofile-f.md#createpbapserverprofile-1) | Creates a [PSE](../../../connectivity/bluetooth/terminology.md#pse) instance. Through this instance, you can use the local device as the PSE and implement functions such as obtaining the phone book service connection status between the local device and other devices. Typical use scenarios include the Bluetooth car kit accessing the phone book of a mobile phone and cross-device contacts synchronization, where the local device needs to function as the phone book server. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [PbapClientProfile](arkts-connectivity-pbap-pbapclientprofile-i-sys.md) | Manages the PBAP client profile. |
| [PbapServerProfile](arkts-connectivity-pbap-pbapserverprofile-i-sys.md) | Provides APIs for accessing the phone book of a device. Before using any API of **PbapServerProfile**, you need to create an instance of this class by using **createPbapServerProfile()**. |
| [SyncStateChangeParam](arkts-connectivity-pbap-syncstatechangeparam-i-sys.md) | Represents the phone book synchronization state change information. |
<!--DelEnd-->

### Types

| Name | Description |
| --- | --- |
| [BaseProfile](arkts-connectivity-pbap-baseprofile-t.md) | **BaseProfile** class, which provides public capabilities such as obtaining the connection status and listening for connection status changes. |

<!--Del-->
### Types(System API)

| Name | Description |
| --- | --- |
| [AccessAuthorization](arkts-connectivity-pbap-accessauthorization-t-sys.md) | Indicate the phone book access authorization. |
<!--DelEnd-->

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [ShareType](arkts-connectivity-pbap-sharetype-e-sys.md) | Enumerates the phone book share types. |
| [SyncStateType](arkts-connectivity-pbap-syncstatetype-e-sys.md) | Enumerates the phone book synchronization state types. |
<!--DelEnd-->
