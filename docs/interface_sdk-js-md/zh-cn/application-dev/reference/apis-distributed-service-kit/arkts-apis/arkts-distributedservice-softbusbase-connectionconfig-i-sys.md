# ConnectionConfig（系统接口）

```TypeScript
export interface ConnectionConfig
```

连接选项键值对。

**起始版本：** 26.1.0

<!--Device-softbusBase-export interface ConnectionConfig--><!--Device-softbusBase-export interface ConnectionConfig-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { softbusBase } from '@kit.DistributedServiceKit';
```

## qos

```TypeScript
qos: QosType
```

QoS类型。

**类型：** [QosType](arkts-distributedservice-softbusbase-qostype-e-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectionConfig-qos: QosType--><!--Device-ConnectionConfig-qos: QosType-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

## value

```TypeScript
value: number
```

QoS类型的值。取值限定为整数。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectionConfig-value: int--><!--Device-ConnectionConfig-value: int-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。
