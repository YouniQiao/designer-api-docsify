# OH_TrafficFilter_UdpTproxyRule

```c
typedef struct OH_TrafficFilter_UdpTproxyRule {...} OH_TrafficFilter_UdpTproxyRule
```

## Overview

UDP TPROXY redirection rule. <br>Initialization rule: Before the [OH_TrafficFilter_AddUdpTproxyRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addudptproxyrule) structure is invoked, The caller must clear the structure (for example, memset). Set [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) to the actual size of the structure allocated by the caller, The value is usually sizeof(OH_TrafficFilter_UdpTproxyRule). <br>Binary compatibility rules (ABI, i.e. application binary interface, Ensure that the code compiled in the old and new versions can identify each other. Structure layout: The system uses [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) to determine which fields can be safely read. If [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) is less than the minimum size required by the current interface, The interface returns [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode). If [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) is larger than the size known to the system, extra fields will be ignored. Fields added in later versions should be zero-initialized when not in use.<br>*

<!--Device-struct OH_TrafficFilter_UdpTproxyRule {...}--><!--Device-struct OH_TrafficFilter_UdpTproxyRule {...}-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.1.0

**Related module**: [TrafficFilter](capi-network-kit-trafficfilter.md)

**Header file**: [net_trafficfilter_type.h](capi-net-trafficfilter-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| uint32_t size | The actual size of the structure allocated by the caller.<br>**Since**: 26.1.0<br><!--Device-uint32_t size--><!--Device-uint32_t size-End--> |
| uint32_t priority | Indicates the priority. A smaller value indicates a higher priority. The valid range is [[OH_TRAFFICFILTER_MIN_PRIORITY](capi-net-trafficfilter-type-h.md#macros), [OH_TRAFFICFILTER_MAX_PRIORITY](capi-net-trafficfilter-type-h.md#macros)], including the boundary value.<br>**Since**: 26.1.0<br><!--Device-uint32_t priority--><!--Device-uint32_t priority-End--> |
| [OH_TrafficFilter_HookPoint](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint) hookPoint | Hook point. Only [OH_TRAFFICFILTER_HOOK_PREROUTING](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint) and [OH_TRAFFICFILTER_HOOK_OUTPUT](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint) are supported.<br>**Since**: 26.1.0<br><!--Device-OH_TrafficFilter_HookPoint hookPoint--><!--Device-OH_TrafficFilter_HookPoint hookPoint-End--> |
| [OH_TrafficFilter_IPMatch](capi-trafficfilter-oh-trafficfilter-ipmatch.md) srcIp | Source IP match condition.<br>**Since**: 26.1.0<br><!--Device-OH_TrafficFilter_IPMatch srcIp--><!--Device-OH_TrafficFilter_IPMatch srcIp-End--> |
| [OH_TrafficFilter_PortMatch](capi-trafficfilter-oh-trafficfilter-portmatch.md) srcPort | Source port match condition.<br>**Since**: 26.1.0<br><!--Device-OH_TrafficFilter_PortMatch srcPort--><!--Device-OH_TrafficFilter_PortMatch srcPort-End--> |
| [OH_TrafficFilter_IPMatch](capi-trafficfilter-oh-trafficfilter-ipmatch.md) dstIp | Destination IP match condition.<br>**Since**: 26.1.0<br><!--Device-OH_TrafficFilter_IPMatch dstIp--><!--Device-OH_TrafficFilter_IPMatch dstIp-End--> |
| [OH_TrafficFilter_PortMatch](capi-trafficfilter-oh-trafficfilter-portmatch.md) dstPort | Destination port match condition.<br>**Since**: 26.1.0<br><!--Device-OH_TrafficFilter_PortMatch dstPort--><!--Device-OH_TrafficFilter_PortMatch dstPort-End--> |
| [OH_TrafficFilter_InterfaceMatch](capi-trafficfilter-oh-trafficfilter-interfacematch.md) inInterface | Indicates the matching condition of the inbound interface.<br>**Since**: 26.1.0<br><!--Device-OH_TrafficFilter_InterfaceMatch inInterface--><!--Device-OH_TrafficFilter_InterfaceMatch inInterface-End--> |
| [OH_TrafficFilter_InterfaceMatch](capi-trafficfilter-oh-trafficfilter-interfacematch.md) outInterface | Indicates the matching condition of the outbound interface. This parameter is valid only when the hook point is [OH_TRAFFICFILTER_HOOK_OUTPUT](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint).<br>**Since**: 26.1.0<br><!--Device-OH_TrafficFilter_InterfaceMatch outInterface--><!--Device-OH_TrafficFilter_InterfaceMatch outInterface-End--> |
| uint32_t uidStart | Start value of the application UID range. The value range is [0, UINT32_MAX]. UINT32_MAX indicates any UID. UID matching is supported only when the hook point is [OH_TRAFFICFILTER_HOOK_OUTPUT](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint).<br>**Since**: 26.1.0<br><!--Device-uint32_t uidStart--><!--Device-uint32_t uidStart-End--> |
| uint32_t uidEnd | End value of the application UID range. The value range is [0, UINT32_MAX]. UINT32_MAX indicates any UID. Generally, the value must be greater than or equal to the value of uidStart.<br>**Since**: 26.1.0<br><!--Device-uint32_t uidEnd--><!--Device-uint32_t uidEnd-End--> |
| uint8_t srcMac[6] | Indicates the source MAC address matching condition. This parameter is valid only when srcMacEnabled is not 0. This parameter is supported only when the hook point is [OH_TRAFFICFILTER_HOOK_PREROUTING](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint).<br>**Since**: 26.1.0<br><!--Device-uint8_t srcMac[6]--><!--Device-uint8_t srcMac[6]-End--> |
| uint8_t srcMacEnabled | Indicates whether to enable the source MAC address matching function. The value 0 indicates that the source MAC address matching function is disabled.<br>**Since**: 26.1.0<br><!--Device-uint8_t srcMacEnabled--><!--Device-uint8_t srcMacEnabled-End--> |
| uint16_t tproxyLocalPort | Listening port of the TPROXY. The value 0 indicates that the port is automatically allocated by the system.<br>**Since**: 26.1.0<br><!--Device-uint16_t tproxyLocalPort--><!--Device-uint16_t tproxyLocalPort-End--> |
| uint32_t tproxyMark | Indicates the index of the TPROXY resource. The value 0 indicates that the TPROXY resource is automatically allocated by the system. The value ranges from 1 to 255. The original fwmark is derived by the system.<br>**Since**: 26.1.0<br><!--Device-uint32_t tproxyMark--><!--Device-uint32_t tproxyMark-End--> |
| uint32_t tproxyTableId | Indicates the index of the TPROXY policy-based routing table. The value 0 indicates that the TPROXY policy-based routing table is automatically allocated by the system. The value ranges from 1 to 255. The original table ID is derived by the system.<br>**Since**: 26.1.0<br><!--Device-uint32_t tproxyTableId--><!--Device-uint32_t tproxyTableId-End--> |


