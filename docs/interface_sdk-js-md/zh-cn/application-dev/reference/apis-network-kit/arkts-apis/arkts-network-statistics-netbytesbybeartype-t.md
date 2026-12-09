# NetBytesByBearType

```TypeScript
export type NetBytesByBearType = Record<NetBearType, number>
```

以网络类型为键的流量集合。

> **说明：** 
> 
> - 集合中始终包含 BEARER_CELLULAR（蜂窝网络）和 BEARER_WIFI（Wi-Fi 网络）对应的键，对应网络类型未产生流量时其值为0。
> - 其他网络类型（如以太网）对应的键当前不会返回。

**类型：** Record&lt;[NetBearType](arkts-network-statistics-netbeartype-t.md), number&gt;

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-statistics-export type NetBytesByBearType = Record<NetBearType, long>--><!--Device-statistics-export type NetBytesByBearType = Record<NetBearType, long>-End-->

**系统能力：** SystemCapability.Communication.NetManager.Core
