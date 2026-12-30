# PeerSocketInfo（系统接口）

```TypeScript
export interface PeerSocketInfo
```

对端socket信息。

**起始版本：** 26.1.0

<!--Device-softbusBase-export interface PeerSocketInfo--><!--Device-softbusBase-export interface PeerSocketInfo-End-->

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

对端socket的数据类型。

**类型：** [TransDataType](arkts-distributedservice-softbusbase-transdatatype-e-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-PeerSocketInfo-dataType: TransDataType--><!--Device-PeerSocketInfo-dataType: TransDataType-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

## name

```TypeScript
name: string
```

对端socket名称。值为1到255字节的字符串。最大长度为255且不能为空。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-PeerSocketInfo-name: string--><!--Device-PeerSocketInfo-name: string-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

## networkId

```TypeScript
networkId: string
```

对端网络ID。值为1到64字节的字符串。最大长度为64且不能为空。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-PeerSocketInfo-networkId: string--><!--Device-PeerSocketInfo-networkId: string-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

## packageName

```TypeScript
packageName: string
```

对端包名。值为1到64字节的字符串。最大长度为64且不能为空。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-PeerSocketInfo-packageName: string--><!--Device-PeerSocketInfo-packageName: string-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。
