# @ohos.bluetooth.map(Bluetooth MAP Module)

This module provides Bluetooth message access capability based on [Message Access Profile (MAP)](../../../connectivity/bluetooth/terminology.md#map), and supports functions such as creating MSE instances and obtaining and subscribing to the Bluetooth message service connection status between devices. This module is applicable to scenarios where the Bluetooth protocol is used for message access and connection management.

**Since:** 11

<!--Device-unnamed-declare namespace map--><!--Device-unnamed-declare namespace map-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { map } from '@kit.ConnectivityKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [createMapMseProfile](arkts-connectivity-map-createmapmseprofile-f.md#createmapmseprofile-1) | Creates a [Message Server Equipment (MSE)](../../../connectivity/bluetooth/terminology.md#mse) instance. Through this instance, you can use API provided when the local device is used as the MSE and implement functions such as obtaining the Bluetooth message service connection status of the local device. This API is applicable to scenarios such as Bluetooth message synchronization and viewing messages of the Bluetooth car kit. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [MapMseProfile](arkts-connectivity-map-mapmseprofile-i-sys.md) | Represents the [MSE](../../../connectivity/bluetooth/terminology.md#mse) role in MAP. |
<!--DelEnd-->

### Types

| Name | Description |
| --- | --- |
| [BaseProfile](arkts-connectivity-map-baseprofile-t.md) | **BaseProfile** class, which provides public capabilities such as obtaining the connection status and listening for connection status changes. |

<!--Del-->
### Types(System API)

| Name | Description |
| --- | --- |
| [AccessAuthorization](arkts-connectivity-map-accessauthorization-t-sys.md) | Indicate the phone book access authorization. |
<!--DelEnd-->
