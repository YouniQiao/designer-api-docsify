# OH_TrafficFilter_CaptureConfig

```c
typedef struct OH_TrafficFilter_CaptureConfig {...} OH_TrafficFilter_CaptureConfig
```

## 概述

抓包会话配置。<br> 一个抓包会话由一个过滤规则和一个独立的内核环形缓冲区组成，过滤规则和环形缓冲区在调用 [OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession)时由系统创建，环形缓冲区的文件描述符由系统内部持有和使用， 不向调用者提供。抓包记录通过[OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback)注册的回调递送， 调用[OH_TrafficFilter_StartCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_startcapture)启动抓包后，由系统内部的消费线程通过回调递送。<br> 过滤条件由UID、抓包方向、协议、源/目的IP（单个IP）和源/目的端口范围组成。ifindex非0时，仅匹配该接口上的报文。 抓包方向与UID由系统在内核中匹配（并按系统用户隔离），其他条件（协议、源/目的IP、源/目的端口范围）在内核中匹配。 抓包可以看到经过内核抓包挂载点的所有报文，包括被防火墙或网络策略阻断的报文。<br> 源/目的IP仅支持单个IPv4或IPv6地址，0.0.0.0或::表示任意IP。当源IP和目的IP均为具体地址时， 两者的地址族必须相同，否则接口将返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。 ICMP/ICMPV6协议不支持端口过滤，配置这两个协议时所有端口字段必须为0，否则接口将返回 [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。<br> UID选择（抓包范围）：

- 抓取所有应用（全量抓包）时，将uid设置为UINT32_MAX。
- 抓取指定应用时，将uid设置为该应用的UID。
- 仅支持单UID过滤，不支持UID范围过滤；uid取其他值时，仅匹配该UID的报文。<br> 初始化规则：调用[OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession)之前，调用者必须将该结构体清零（例如使用memset）， 然后将size设置为调用者分配的结构体实际大小，通常为sizeof(OH_TrafficFilter_CaptureConfig)。<br> 二进制兼容规则（ABI，即应用程序二进制接口，保证新旧版本编译的代码能互相识别结构体布局）： 系统通过size来确定哪些字段可以被安全读取。如果size小于当前接口所需的最小大小， 接口将返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。如果size大于系统已知的大小，多余的字段将被忽略。 后续版本新增的字段在未使用时应保持零初始化。

<!--Device-struct OH_TrafficFilter_CaptureConfig {...}--><!--Device-struct OH_TrafficFilter_CaptureConfig {...}-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.1.0

**相关模块：** [TrafficFilter](capi-network-kit-trafficfilter.md)

**所在头文件：** [net_trafficfilter_type.h](capi-net-trafficfilter-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint32_t size | 调用者分配的结构体实际大小。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t size--><!--Device-uint32_t size-End--> |
| uint32_t uid | 应用UID。取值范围为[0, UINT32_MAX]。UINT32_MAX表示抓取所有UID（全量抓包）； 其他值表示仅抓取该UID的报文。不支持UID范围过滤。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t uid--><!--Device-uint32_t uid-End--> |
| uint8_t direction | 抓包方向，请参考[OH_TrafficFilter_CaptureDirection](capi-net-trafficfilter-type-h.md#oh_trafficfilter_capturedirection)。<br>**起始版本：** 26.1.0<br><!--Device-uint8_t direction--><!--Device-uint8_t direction-End--> |
| uint8_t protocol | 过滤的协议。取值必须为OH_TRAFFICFILTER_PROTO_ANY（表示任意协议）、OH_TRAFFICFILTER_PROTO_TCP、 OH_TRAFFICFILTER_PROTO_UDP、OH_TRAFFICFILTER_PROTO_ICMP、OH_TRAFFICFILTER_PROTO_ICMPV6之一。 协议为TCP/UDP时端口过滤生效；协议为ANY时端口过滤仅对TCP/UDP报文生效；协议为ICMP/ICMPV6时 四个端口字段必须为0，否则接口将返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。<br>**起始版本：** 26.1.0<br><!--Device-uint8_t protocol--><!--Device-uint8_t protocol-End--> |
| uint16_t snaplen | 每个报文最多抓取的字节数。0表示不截断（上限为65535字节）。取值越大，内核拷贝开销和环形缓冲区压力越大。<br>**起始版本：** 26.1.0<br><!--Device-uint16_t snaplen--><!--Device-uint16_t snaplen-End--> |
| uint8_t pcapHeader | 是否在每条抓包记录的data字段前添加16字节PCAP记录头。0表示不添加；非0表示添加 （任意非0值等效，数据布局为16字节记录头后跟原始IP报文，可直接写入PCAP文件）。记录头由系统在消费侧生成， 不改变内核记录格式，会话创建后不可修改。系统仅生成每条记录的16字节记录头， PCAP文件的24字节全局头需由调用者生成。<br>**起始版本：** 26.1.0<br><!--Device-uint8_t pcapHeader--><!--Device-uint8_t pcapHeader-End--> |
| [OH_TrafficFilter_IPAddress](capi-trafficfilter-oh-trafficfilter-ipaddress.md) srcIp | 源IP匹配条件，仅支持匹配单个IP。family指定IPv4或IPv6，未设置时按IPv4处理。0.0.0.0或::表示任意IP。 当源、目的IP均为具体地址（非通配地址）时，两者的地址族必须相同，否则接口将返回 [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。<br>**起始版本：** 26.1.0<br><!--Device-OH_TrafficFilter_IPAddress srcIp--><!--Device-OH_TrafficFilter_IPAddress srcIp-End--> |
| [OH_TrafficFilter_IPAddress](capi-trafficfilter-oh-trafficfilter-ipaddress.md) dstIp | 目的IP匹配条件，语义同srcIp。<br>**起始版本：** 26.1.0<br><!--Device-OH_TrafficFilter_IPAddress dstIp--><!--Device-OH_TrafficFilter_IPAddress dstIp-End--> |
| uint16_t srcPortStart | 源端口范围起始值。起始值和结束值均为0时匹配任意端口；结束值为0、起始值非0时匹配单个端口。<br>**起始版本：** 26.1.0<br><!--Device-uint16_t srcPortStart--><!--Device-uint16_t srcPortStart-End--> |
| uint16_t srcPortEnd | 源端口范围结束值（包含该值）。语义参见srcPortStart。<br>**起始版本：** 26.1.0<br><!--Device-uint16_t srcPortEnd--><!--Device-uint16_t srcPortEnd-End--> |
| uint16_t dstPortStart | 目的端口范围起始值。语义参见srcPortStart。<br>**起始版本：** 26.1.0<br><!--Device-uint16_t dstPortStart--><!--Device-uint16_t dstPortStart-End--> |
| uint16_t dstPortEnd | 目的端口范围结束值（包含该值）。语义参见srcPortStart。<br>**起始版本：** 26.1.0<br><!--Device-uint16_t dstPortEnd--><!--Device-uint16_t dstPortEnd-End--> |
| uint32_t ifindex | 网卡索引，0表示不限定网卡、捕获所有网络接口上符合当前过滤条件的数据报文， 非0仅捕获该索引对应网卡上符合过滤条件的数据报文，取值范围 [0, 65535]，超出范围时接口返回 [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t ifindex--><!--Device-uint32_t ifindex-End--> |


