# @ohos.bluetooth.pan(Bluetooth PAN Module)

This module implements Bluetooth-based network sharing through the [Personal Area Networking (PAN)](../../../connectivity/bluetooth/terminology.md#pan). It allows the local device to function as an [NAP](../../../connectivity/bluetooth/terminology.md#nap) or [PANU](../../../connectivity/bluetooth/terminology.md#panu) device to query the PAN support status, network sharing status, and connection status. This module is applicable to scenarios where Bluetooth is used for PAN sharing.

**Since:** 10

<!--Device-unnamed-declare namespace pan--><!--Device-unnamed-declare namespace pan-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { pan } from '@kit.ConnectivityKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [createPanProfile](arkts-connectivity-pan-createpanprofile-f.md#createpanprofile-1) | Creates a Bluetooth [PAN](../../../connectivity/bluetooth/terminology.md#pan) instance. Through this instance, you can use the local devices as the [NAP](../../../connectivity/bluetooth/terminology.md#nap) and [PANU](../../../connectivity/bluetooth/terminology.md#panu) and implement functions such as obtaining the PAN service connection status. |

### Interfaces

| Name | Description |
| --- | --- |
| [PanProfile](arkts-connectivity-pan-panprofile-i.md) | Represents a Bluetooth PAN communication instance. It provides capabilities such as querying the PAN support status and network sharing status of the local device. This class is applicable to Bluetooth PAN sharing scenarios. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [PanProfile](arkts-connectivity-pan-panprofile-i-sys.md) | Represents a Bluetooth PAN communication instance. It provides capabilities such as querying the PAN support status and network sharing status of the local device. This class is applicable to Bluetooth PAN sharing scenarios. |
<!--DelEnd-->

### Types

| Name | Description |
| --- | --- |
| [BaseProfile](arkts-connectivity-pan-baseprofile-t.md) | **BaseProfile** class, which provides public capabilities such as obtaining the connection status and listening for connection status changes. |
