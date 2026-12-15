# Ethernet_MacAddrInfoList

```c
typedef struct Ethernet_MacAddrInfoList {...} Ethernet_MacAddrInfoList
```

## Overview

Defines the MAC address list of Ethernet NICs.

<!--Device-struct Ethernet_MacAddrInfoList {...}--><!--Device-struct Ethernet_MacAddrInfoList {...}-End-->

**System capability**: SystemCapability.Communication.NetManager.Ethernet

**Since**: 26.0.0

**Related module**: [netmanager_ext](capi-network-kit-netmanager-ext.md)

**Header file**: [net_ethernet_type.h](capi-net-ethernet-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| [Ethernet_MacAddressInfo](capi-netmanager-ext-ethernet-macaddressinfo.md) macInfoList[ETHERNET_MAX_NET_SIZE] | MAC address list of Ethernet NICs.<br>**Since**: 26.0.0<br><!--Device-Ethernet_MacAddressInfo macInfoList[ETHERNET_MAX_NET_SIZE]--><!--Device-Ethernet_MacAddressInfo macInfoList[ETHERNET_MAX_NET_SIZE]-End--> |
| int32_t macInfoListSize | Actual size of the **macInfoList** array.<br>**Since**: 26.0.0<br><!--Device-int32_t macInfoListSize--><!--Device-int32_t macInfoListSize-End--> |


