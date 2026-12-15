# @ohos.bluetooth.baseProfile(Bluetooth baseProfile Module)

This module provides the basic common methods for different Bluetooth technology protocols. It offers common capabilities such as querying the connection status, subscribing to connection status updates, and unsubscribing from connection status updates for Bluetooth [profiles](../../../connectivity/bluetooth/terminology.md#profile) such as [A2DP](../../../connectivity/bluetooth/terminology.md#a2dp), [HFP](../../../connectivity/bluetooth/terminology.md#hfp) and [PAN](../../../connectivity/bluetooth/terminology.md#pan). This module is suitable for scenarios where the connection status of multiple Bluetooth profiles needs to be managed in a unified manner within an app.

**Since:** 10

<!--Device-unnamed-declare namespace baseProfile--><!--Device-unnamed-declare namespace baseProfile-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { baseProfile } from '@kit.ConnectivityKit';
```

## Summary

### Interfaces

| Name | Description |
| --- | --- |
| [BaseProfile](arkts-connectivity-baseprofile-baseprofile-i.md) | **BaseProfile** class, which provides common capabilities such as obtaining the connection status and listening for connection status changes. For example, profiles such as [A2dpSourceProfile](arkts-connectivity-a2dp-a2dpsourceprofile-i.md) and [HandsFreeAudioGatewayProfile](arkts-connectivity-hfp-handsfreeaudiogatewayprofile-i-sys.md) are inherited from this class. |
| [StateChangeParam](arkts-connectivity-baseprofile-statechangeparam-i.md) | Defines the parameters for the profile connection status change between the local and peer Bluetooth devices. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [BaseProfile](arkts-connectivity-baseprofile-baseprofile-i-sys.md) | **BaseProfile** class, which provides common capabilities such as obtaining the connection status and listening for connection status changes. For example, profiles such as [A2dpSourceProfile](arkts-connectivity-a2dp-a2dpsourceprofile-i.md) and [HandsFreeAudioGatewayProfile](arkts-connectivity-hfp-handsfreeaudiogatewayprofile-i-sys.md) are inherited from this class. |
<!--DelEnd-->

### Types

| Name | Description |
| --- | --- |
| [ProfileConnectionState](arkts-connectivity-baseprofile-profileconnectionstate-t.md) | Represents the profile connection status between the local and peer Bluetooth devices. |

### Enums

| Name | Description |
| --- | --- |
| [DisconnectCause](arkts-connectivity-baseprofile-disconnectcause-e.md) | Enumerates the reasons of profile disconnection. |
| [PanRole](arkts-connectivity-baseprofile-panrole-e.md) | Enumerates the PAN roles. |

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [ConnectionStrategy](arkts-connectivity-baseprofile-connectionstrategy-e-sys.md) | Enumerates the profile connection strategies. |
<!--DelEnd-->
