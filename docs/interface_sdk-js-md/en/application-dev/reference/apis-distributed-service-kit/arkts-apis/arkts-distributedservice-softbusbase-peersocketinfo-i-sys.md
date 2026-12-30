# PeerSocketInfo (System API)

```TypeScript
export interface PeerSocketInfo
```

Peer socket Information.

**Since:** 26.1.0

<!--Device-softbusBase-export interface PeerSocketInfo--><!--Device-softbusBase-export interface PeerSocketInfo-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { softbusBase } from '@kit.DistributedServiceKit';
```

## dataType

```TypeScript
dataType: TransDataType
```

Data type of peer socket.

**Type:** [TransDataType](arkts-distributedservice-softbusbase-transdatatype-e-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-PeerSocketInfo-dataType: TransDataType--><!--Device-PeerSocketInfo-dataType: TransDataType-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

## name

```TypeScript
name: string
```

Peer socket name. The value is a string of 1 to 255 bytes. The maximum length is 255 and cannot be empty.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-PeerSocketInfo-name: string--><!--Device-PeerSocketInfo-name: string-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

## networkId

```TypeScript
networkId: string
```

Peer network ID. The value is a string of 1 to 64 bytes. The maximum length is 64 and cannot be empty.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-PeerSocketInfo-networkId: string--><!--Device-PeerSocketInfo-networkId: string-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

## packageName

```TypeScript
packageName: string
```

Peer package name. The value is a string of 1 to 64 bytes. The maximum length is 64 and cannot be empty.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-PeerSocketInfo-packageName: string--><!--Device-PeerSocketInfo-packageName: string-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.
