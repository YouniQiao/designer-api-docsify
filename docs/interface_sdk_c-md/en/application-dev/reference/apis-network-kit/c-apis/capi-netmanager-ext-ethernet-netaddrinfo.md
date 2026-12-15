# Ethernet_NetAddrInfo

```c
typedef struct Ethernet_NetAddrInfo {...} Ethernet_NetAddrInfo
```

## Overview

Defines the network address of the Ethernet NIC, including the Ethernet NIC name and the network address information.

<!--Device-struct Ethernet_NetAddrInfo {...}--><!--Device-struct Ethernet_NetAddrInfo {...}-End-->

**System capability**: SystemCapability.Communication.NetManager.Ethernet

**Since**: 26.0.0

**Related module**: [netmanager_ext](capi-network-kit-netmanager-ext.md)

**Header file**: [net_ethernet_type.h](capi-net-ethernet-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| char ifaceName[ETHERNET_MAX_STR_LEN] | Ethernet NIC name.<br>**Since**: 26.0.0<br><!--Device-char ifaceName[ETHERNET_MAX_STR_LEN]--><!--Device-char ifaceName[ETHERNET_MAX_STR_LEN]-End--> |
| [Ethernet_NetAddr](capi-netmanager-ext-ethernet-netaddr.md) netAddrInfo[ETHERNET_MAX_NET_SIZE] | Network address.<br>**Since**: 26.0.0<br><!--Device-Ethernet_NetAddr netAddrInfo[ETHERNET_MAX_NET_SIZE]--><!--Device-Ethernet_NetAddr netAddrInfo[ETHERNET_MAX_NET_SIZE]-End--> |
| int32_t netAddrInfoSize | Actual size of the **netAddrInfo** array.<br>**Since**: 26.0.0<br><!--Device-int32_t netAddrInfoSize--><!--Device-int32_t netAddrInfoSize-End--> |


