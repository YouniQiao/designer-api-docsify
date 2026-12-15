# @ohos.bluetooth.opp(Bluetooth OPP Module)

The OPP module provides the Bluetooth-based file transfer functions, including sending files, receiving files, and obtaining the file transfer progress.

> **NOTE:** 
> 
> This topic describes only the system APIs provided by the module.

**Since:** 16

<!--Device-unnamed-declare namespace opp--><!--Device-unnamed-declare namespace opp-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { opp } from '@kit.ConnectivityKit';
```

## Summary

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [createOppServerProfile](arkts-connectivity-opp-createoppserverprofile-f-sys.md#createoppserverprofile-1) | Creates an **OppServerProfile** instance. |
<!--DelEnd-->

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [FileHolder](arkts-connectivity-opp-fileholder-i-sys.md) | Describes the information about the file to be sent. |
| [OppServerProfile](arkts-connectivity-opp-oppserverprofile-i-sys.md) | Represents the **OppServerProfile** class. Before using APIs of this class, you need to create an **OppServerProfile** instance by using the [createOppServerProfile ()](arkts-connectivity-opp-createoppserverprofile-f-sys.md). |
| [OppTransferInformation](arkts-connectivity-opp-opptransferinformation-i-sys.md) | Describes the file transfer information. |
<!--DelEnd-->

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [DirectionType](arkts-connectivity-opp-directiontype-e-sys.md) | Enumerates file transfer directions. |
| [TransferResult](arkts-connectivity-opp-transferresult-e-sys.md) | Enumerates file transfer results. |
| [TransferStatus](arkts-connectivity-opp-transferstatus-e-sys.md) | Enumerates the file transfer states. |
<!--DelEnd-->
