# SocketInfo（系统接口）

```TypeScript
export interface SocketInfo
```

会话信息。

**起始版本：** 26.1.0

<!--Device-softbusBase-export interface SocketInfo--><!--Device-softbusBase-export interface SocketInfo-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { softbusBase } from '@kit.DistributedServiceKit';
```

## dataType

```TypeScript
dataType: TransDataType
```

数据类型。

**类型：** [TransDataType](arkts-distributedservice-softbusbase-transdatatype-e-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-SocketInfo-dataType: TransDataType--><!--Device-SocketInfo-dataType: TransDataType-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

## name

```TypeScript
name: string
```

本端socket名称。值为1到255字节的字符串。最大长度为255且不能为空。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-SocketInfo-name: string--><!--Device-SocketInfo-name: string-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

## packageName

```TypeScript
packageName: string
```

包名。值为1到64字节的字符串。最大长度为255且不能为空。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-SocketInfo-packageName: string--><!--Device-SocketInfo-packageName: string-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

## peerName

```TypeScript
peerName: string
```

对端socket名称。值为1到255字节的字符串。最大长度为255且不能为空。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-SocketInfo-peerName: string--><!--Device-SocketInfo-peerName: string-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

## peerNetworkId

```TypeScript
peerNetworkId?: string
```

对端网络ID（等于peerDeviceId）。值为1到64字节的字符串。最大长度为64且不能为空。取值约束：如果options为NULL，则只能用于监听。默认值为undefined。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-SocketInfo-peerNetworkId?: string--><!--Device-SocketInfo-peerNetworkId?: string-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。
