# OppTransferInformation (System API)

```TypeScript
interface OppTransferInformation
```

Describes the file transfer information.

**Since:** 16

<!--Device-opp-interface OppTransferInformation--><!--Device-opp-interface OppTransferInformation-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { opp } from '@kit.ConnectivityKit';
```

## currentBytes

```TypeScript
currentBytes: number
```

Number of transferred bytes.

**Type:** number

**Since:** 16

**Model restriction:** This API can be used only in the stage model.

<!--Device-OppTransferInformation-currentBytes: long--><!--Device-OppTransferInformation-currentBytes: long-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## currentCount

```TypeScript
currentCount: number
```

Sequence number of the file to be transferred.

**Type:** number

**Since:** 16

**Model restriction:** This API can be used only in the stage model.

<!--Device-OppTransferInformation-currentCount: int--><!--Device-OppTransferInformation-currentCount: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## direction

```TypeScript
direction: DirectionType
```

Transfer direction.

**Type:** [DirectionType](arkts-connectivity-opp-directiontype-e-sys.md)

**Since:** 16

**Model restriction:** This API can be used only in the stage model.

<!--Device-OppTransferInformation-direction: DirectionType--><!--Device-OppTransferInformation-direction: DirectionType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## filePath

```TypeScript
filePath: string
```

URI of the file to be sent, for example, **file://media/Photo/1/IMG_1739266559_000/test.jpg**.

**Type:** string

**Since:** 16

**Model restriction:** This API can be used only in the stage model.

<!--Device-OppTransferInformation-filePath: string--><!--Device-OppTransferInformation-filePath: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## remoteDeviceId

```TypeScript
remoteDeviceId: string
```

MAC address of the peer device.

**Type:** string

**Since:** 16

**Model restriction:** This API can be used only in the stage model.

<!--Device-OppTransferInformation-remoteDeviceId: string--><!--Device-OppTransferInformation-remoteDeviceId: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## remoteDeviceName

```TypeScript
remoteDeviceName: string
```

Name of the peer device.

**Type:** string

**Since:** 16

**Model restriction:** This API can be used only in the stage model.

<!--Device-OppTransferInformation-remoteDeviceName: string--><!--Device-OppTransferInformation-remoteDeviceName: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## result

```TypeScript
result: TransferResult
```

Transfer result.

**Type:** [TransferResult](arkts-connectivity-opp-transferresult-e-sys.md)

**Since:** 16

**Model restriction:** This API can be used only in the stage model.

<!--Device-OppTransferInformation-result: TransferResult--><!--Device-OppTransferInformation-result: TransferResult-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## status

```TypeScript
status: TransferStatus
```

Transfer status.

**Type:** [TransferStatus](arkts-connectivity-opp-transferstatus-e-sys.md)

**Since:** 16

**Model restriction:** This API can be used only in the stage model.

<!--Device-OppTransferInformation-status: TransferStatus--><!--Device-OppTransferInformation-status: TransferStatus-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## totalBytes

```TypeScript
totalBytes: number
```

Total number of bytes to be transferred.

**Type:** number

**Since:** 16

**Model restriction:** This API can be used only in the stage model.

<!--Device-OppTransferInformation-totalBytes: long--><!--Device-OppTransferInformation-totalBytes: long-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## totalCount

```TypeScript
totalCount: number
```

Total number of transferred files.

**Type:** number

**Since:** 16

**Model restriction:** This API can be used only in the stage model.

<!--Device-OppTransferInformation-totalCount: int--><!--Device-OppTransferInformation-totalCount: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.
