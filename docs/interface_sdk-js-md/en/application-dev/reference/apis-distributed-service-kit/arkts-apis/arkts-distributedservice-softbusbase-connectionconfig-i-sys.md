# ConnectionConfig (System API)

```TypeScript
export interface ConnectionConfig
```

Connection Options Type-Value pair.

**Since:** 26.1.0

<!--Device-softbusBase-export interface ConnectionConfig--><!--Device-softbusBase-export interface ConnectionConfig-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { softbusBase } from '@kit.DistributedServiceKit';
```

## qos

```TypeScript
qos: QosType
```

QoS type.

**Type:** [QosType](arkts-distributedservice-softbusbase-qostype-e-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionConfig-qos: QosType--><!--Device-ConnectionConfig-qos: QosType-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

## value

```TypeScript
value: number
```

Value of QoS type. The value should be an integer.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectionConfig-value: int--><!--Device-ConnectionConfig-value: int-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.
