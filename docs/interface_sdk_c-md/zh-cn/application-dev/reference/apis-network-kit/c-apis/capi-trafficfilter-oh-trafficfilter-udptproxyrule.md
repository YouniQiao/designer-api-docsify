# OH_TrafficFilter_UdpTproxyRule

```c
typedef struct OH_TrafficFilter_UdpTproxyRule {...} OH_TrafficFilter_UdpTproxyRule
```

## 概述

UDP TPROXY重定向规则。 <br>初始化规则：调用[OH_TrafficFilter_AddUdpTproxyRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addudptproxyrule)传入本结构体之前， 调用者必须将该结构体清零（例如使用memset）， 然后将[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)设置为调用者分配的结构体实际大小， 通常为sizeof(OH_TrafficFilter_UdpTproxyRule)。 <br>二进制兼容规则（ABI，即应用程序二进制接口， 保证新旧版本编译的代码能互相识别结构体布局）： 系统通过[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)来确定哪些字段可以被安全读取。 如果[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)小于当前接口所需的最小大小， 接口将返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。 如果[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)大于系统已知的大小，多余的字段将被忽略。 后续版本新增的字段在不使用时应保持零初始化。

<!--Device-struct OH_TrafficFilter_UdpTproxyRule {...}--><!--Device-struct OH_TrafficFilter_UdpTproxyRule {...}-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.1.0

**相关模块：** [TrafficFilter](capi-network-kit-trafficfilter.md)

**所在头文件：** [net_trafficfilter_type.h](capi-net-trafficfilter-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint32_t size | 调用者分配的结构体实际大小。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t size--><!--Device-uint32_t size-End--> |
| uint32_t priority | 优先级（数值越小优先级越高）。 有效范围为[[OH_TRAFFICFILTER_MIN_PRIORITY](capi-net-trafficfilter-type-h.md#宏定义), [OH_TRAFFICFILTER_MAX_PRIORITY](capi-net-trafficfilter-type-h.md#宏定义)]，包含边界值。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t priority--><!--Device-uint32_t priority-End--> |
| [OH_TrafficFilter_HookPoint](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint) hookPoint | 钩子点。仅支持[OH_TRAFFICFILTER_HOOK_PREROUTING](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint)和[OH_TRAFFICFILTER_HOOK_OUTPUT](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint)。<br>**起始版本：** 26.1.0<br><!--Device-OH_TrafficFilter_HookPoint hookPoint--><!--Device-OH_TrafficFilter_HookPoint hookPoint-End--> |
| [OH_TrafficFilter_IPMatch](capi-trafficfilter-oh-trafficfilter-ipmatch.md) srcIp | 源IP匹配条件。<br>**起始版本：** 26.1.0<br><!--Device-OH_TrafficFilter_IPMatch srcIp--><!--Device-OH_TrafficFilter_IPMatch srcIp-End--> |
| [OH_TrafficFilter_PortMatch](capi-trafficfilter-oh-trafficfilter-portmatch.md) srcPort | 源端口匹配条件。<br>**起始版本：** 26.1.0<br><!--Device-OH_TrafficFilter_PortMatch srcPort--><!--Device-OH_TrafficFilter_PortMatch srcPort-End--> |
| [OH_TrafficFilter_IPMatch](capi-trafficfilter-oh-trafficfilter-ipmatch.md) dstIp | 目的IP匹配条件。<br>**起始版本：** 26.1.0<br><!--Device-OH_TrafficFilter_IPMatch dstIp--><!--Device-OH_TrafficFilter_IPMatch dstIp-End--> |
| [OH_TrafficFilter_PortMatch](capi-trafficfilter-oh-trafficfilter-portmatch.md) dstPort | 目的端口匹配条件。<br>**起始版本：** 26.1.0<br><!--Device-OH_TrafficFilter_PortMatch dstPort--><!--Device-OH_TrafficFilter_PortMatch dstPort-End--> |
| [OH_TrafficFilter_InterfaceMatch](capi-trafficfilter-oh-trafficfilter-interfacematch.md) inInterface | 入接口匹配条件。<br>**起始版本：** 26.1.0<br><!--Device-OH_TrafficFilter_InterfaceMatch inInterface--><!--Device-OH_TrafficFilter_InterfaceMatch inInterface-End--> |
| [OH_TrafficFilter_InterfaceMatch](capi-trafficfilter-oh-trafficfilter-interfacematch.md) outInterface | 出接口匹配条件。仅当钩子点为[OH_TRAFFICFILTER_HOOK_OUTPUT](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint)时有效。<br>**起始版本：** 26.1.0<br><!--Device-OH_TrafficFilter_InterfaceMatch outInterface--><!--Device-OH_TrafficFilter_InterfaceMatch outInterface-End--> |
| uint32_t uidStart | 应用UID范围起始值，有效范围：[0, UINT32_MAX]，其中UINT32_MAX表示任意UID。 仅当钩子点为[OH_TRAFFICFILTER_HOOK_OUTPUT](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint)时支持UID匹配。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t uidStart--><!--Device-uint32_t uidStart-End--> |
| uint32_t uidEnd | 应用UID范围结束值，有效范围：[0, UINT32_MAX]，其中UINT32_MAX表示任意UID。 一般应大于或等于uidStart。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t uidEnd--><!--Device-uint32_t uidEnd-End--> |
| uint8_t srcMac[6] | 源MAC地址匹配条件，仅当srcMacEnabled非0时生效。 仅当钩子点为[OH_TRAFFICFILTER_HOOK_PREROUTING](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint)时支持。<br>**起始版本：** 26.1.0<br><!--Device-uint8_t srcMac[6]--><!--Device-uint8_t srcMac[6]-End--> |
| uint8_t srcMacEnabled | 是否启用源MAC匹配，0表示不启用。<br>**起始版本：** 26.1.0<br><!--Device-uint8_t srcMacEnabled--><!--Device-uint8_t srcMacEnabled-End--> |
| uint16_t tproxyLocalPort | TPROXY监听端口，0表示由系统自动分配。<br>**起始版本：** 26.1.0<br><!--Device-uint16_t tproxyLocalPort--><!--Device-uint16_t tproxyLocalPort-End--> |
| uint32_t tproxyMark | TPROXY资源索引，0表示由系统自动分配，有效范围为1~255。 原始fwmark由系统内部推导。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t tproxyMark--><!--Device-uint32_t tproxyMark-End--> |
| uint32_t tproxyTableId | TPROXY策略路由表索引，0表示由系统自动分配，有效范围为1~255。 原始表ID由系统内部推导。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t tproxyTableId--><!--Device-uint32_t tproxyTableId-End--> |


