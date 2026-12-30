# EventCallbackInfo (System API)

```TypeScript
export interface EventCallbackInfo
```

Event Callback Information.

**Since:** 26.1.0

<!--Device-softbusBase-export interface EventCallbackInfo--><!--Device-softbusBase-export interface EventCallbackInfo-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { softbusBase } from '@kit.DistributedServiceKit';
```

## data

```TypeScript
data?: ArrayBuffer
```

The received data. Default value: undefined.

**Type:** ArrayBuffer

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-EventCallbackInfo-data?: ArrayBuffer--><!--Device-EventCallbackInfo-data?: ArrayBuffer-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

## peerSocketInfo

```TypeScript
peerSocketInfo?: PeerSocketInfo
```

The information of the peer socket. Default value: undefined.

**Type:** [PeerSocketInfo](arkts-distributedservice-softbusbase-peersocketinfo-i-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-EventCallbackInfo-peerSocketInfo?: PeerSocketInfo--><!--Device-EventCallbackInfo-peerSocketInfo?: PeerSocketInfo-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

## socketId

```TypeScript
socketId: number
```

The socket ID triggering the event. The value should be an integer.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-EventCallbackInfo-socketId: int--><!--Device-EventCallbackInfo-socketId: int-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.
