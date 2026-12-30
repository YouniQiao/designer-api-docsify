# SocketInfo (System API)

```TypeScript
export interface SocketInfo
```

Session Information.

**Since:** 26.1.0

<!--Device-softbusBase-export interface SocketInfo--><!--Device-softbusBase-export interface SocketInfo-End-->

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

Data type.

**Type:** [TransDataType](arkts-distributedservice-softbusbase-transdatatype-e-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SocketInfo-dataType: TransDataType--><!--Device-SocketInfo-dataType: TransDataType-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

## name

```TypeScript
name: string
```

My socket name. The value is a string of 1 to 255 bytes. The maximum length is 255 and cannot be empty.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SocketInfo-name: string--><!--Device-SocketInfo-name: string-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

## packageName

```TypeScript
packageName: string
```

Package name. The value is a string of 1 to 255 bytes. The maximum length is 255 and cannot be empty.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SocketInfo-packageName: string--><!--Device-SocketInfo-packageName: string-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

## peerName

```TypeScript
peerName: string
```

Peer socket name. The value is a string of 1 to 255 bytes. The maximum length is 255 and cannot be empty.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SocketInfo-peerName: string--><!--Device-SocketInfo-peerName: string-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

## peerNetworkId

```TypeScript
peerNetworkId?: string
```

Peer network ID (equal to peerDeviceId). The value is a string of 1 to 64 bytes. If options is NULL, it can only be used for listening. The maximum length is 64 and cannot be empty. Default value: undefined.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-SocketInfo-peerNetworkId?: string--><!--Device-SocketInfo-peerNetworkId?: string-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.
