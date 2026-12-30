# EventCallbackInfo（系统接口）

```TypeScript
export interface EventCallbackInfo
```

事件回调信息。

**起始版本：** 26.1.0

<!--Device-softbusBase-export interface EventCallbackInfo--><!--Device-softbusBase-export interface EventCallbackInfo-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { softbusBase } from '@kit.DistributedServiceKit';
```

## data

```TypeScript
data?: ArrayBuffer
```

接收到的数据。默认值：默认值为undefined。

**类型：** ArrayBuffer

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-EventCallbackInfo-data?: ArrayBuffer--><!--Device-EventCallbackInfo-data?: ArrayBuffer-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

## peerSocketInfo

```TypeScript
peerSocketInfo?: PeerSocketInfo
```

对端socket的信息。默认值：默认值为undefined。

**类型：** [PeerSocketInfo](arkts-distributedservice-softbusbase-peersocketinfo-i-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-EventCallbackInfo-peerSocketInfo?: PeerSocketInfo--><!--Device-EventCallbackInfo-peerSocketInfo?: PeerSocketInfo-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

## socketId

```TypeScript
socketId: number
```

触发事件的socket ID。取值限定为整数。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-EventCallbackInfo-socketId: int--><!--Device-EventCallbackInfo-socketId: int-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。
