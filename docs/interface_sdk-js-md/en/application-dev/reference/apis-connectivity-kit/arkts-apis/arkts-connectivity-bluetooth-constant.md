# @ohos.bluetooth.constant(Bluetooth constant Module)

This module provides constant definitions related to Bluetooth [profiles](../../../connectivity/bluetooth/terminology.md#profile) and device types. You can use these constants to determine the Bluetooth profile connection status and identify device types. This module is applicable to scenarios such as Bluetooth device pairing, connection management, and device classification and filtering. By using the constant values of standard protocols and device types, you can improve code readability and maintainability.

**Since:** 10

<!--Device-unnamed-declare namespace constant--><!--Device-unnamed-declare namespace constant-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { constant } from '@kit.ConnectivityKit';
```

## Summary

### Enums

| Name | Description |
| --- | --- |
| [MajorClass](arkts-connectivity-constant-majorclass-e.md) | Enumerates the types of Bluetooth devices. This is a standard field in the Bluetooth protocol. |
| [MajorMinorClass](arkts-connectivity-constant-majorminorclass-e.md) | Enumerates the Bluetooth device subclasses, which are further subdivided based on [MajorClass](arkts-connectivity-constant-majorclass-e.md). This is a standard field in the Bluetooth protocol. |
| [ProfileConnectionState](arkts-connectivity-constant-profileconnectionstate-e.md) | Enumerates the states of the profile connection between the local and peer Bluetooth devices. |
| [ProfileId](arkts-connectivity-constant-profileid-e.md) | Enumerates the Bluetooth profile IDs. |
| [ProfileUuids](arkts-connectivity-constant-profileuuids-e.md) | Enumerates the [Universally Unique Identifiers (UUIDs)](../../../connectivity/bluetooth/terminology.md#uuid) of Bluetooth profiles, which are defined by [Bluetooth Special Interest Group](../../../connectivity/bluetooth/terminology.md#bluetooth-sig). |

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [AccessAuthorization](arkts-connectivity-constant-accessauthorization-e-sys.md) | Enumerates the Bluetooth access authorization states. This method can be used to indicate the authorization state for a peer Bluetooth device to access the local Bluetooth profile (such as contacts and messages), which can be used in Bluetooth data access authorization scenarios. |
<!--DelEnd-->
