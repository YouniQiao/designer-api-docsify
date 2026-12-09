# NetBytesByBearType

```TypeScript
export type NetBytesByBearType = Record<NetBearType, number>
```

A collection of traffic, with the network type as the key.

> **NOTE:** 
> 
> - The keys currently can only be BEARER_CELLULAR (cellular network) and BEARER_WIFI (Wi-Fi network), and the value is 0 when no traffic is generated on the corresponding network type.
> - Keys for other network types (such as Ethernet) are not returned currently.

**Type:** Record&lt;[NetBearType](arkts-network-statistics-netbeartype-t.md), number&gt;

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-statistics-export type NetBytesByBearType = Record<NetBearType, long>--><!--Device-statistics-export type NetBytesByBearType = Record<NetBearType, long>-End-->

**System capability:** SystemCapability.Communication.NetManager.Core
