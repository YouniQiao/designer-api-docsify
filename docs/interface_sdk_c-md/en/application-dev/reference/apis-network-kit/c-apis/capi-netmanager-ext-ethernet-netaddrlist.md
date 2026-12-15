# Ethernet_NetAddrList

```c
typedef struct Ethernet_NetAddrList {...} Ethernet_NetAddrList
```

## Overview

Defines the network address list of Ethernet NICs.

<!--Device-struct Ethernet_NetAddrList {...}--><!--Device-struct Ethernet_NetAddrList {...}-End-->

**System capability**: SystemCapability.Communication.NetManager.Ethernet

**Since**: 26.0.0

**Related module**: [netmanager_ext](capi-network-kit-netmanager-ext.md)

**Header file**: [net_ethernet_type.h](capi-net-ethernet-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| [Ethernet_NetAddrInfo](capi-netmanager-ext-ethernet-netaddrinfo.md) netAddrList[ETHERNET_MAX_NET_SIZE] | Network address list of Ethernet NICs.<br>**Since**: 26.0.0<br><!--Device-Ethernet_NetAddrInfo netAddrList[ETHERNET_MAX_NET_SIZE]--><!--Device-Ethernet_NetAddrInfo netAddrList[ETHERNET_MAX_NET_SIZE]-End--> |
| int32_t netAddrListSize | Actual size of **netAddrList**.<br>**Since**: 26.0.0<br><!--Device-int32_t netAddrListSize--><!--Device-int32_t netAddrListSize-End--> |


