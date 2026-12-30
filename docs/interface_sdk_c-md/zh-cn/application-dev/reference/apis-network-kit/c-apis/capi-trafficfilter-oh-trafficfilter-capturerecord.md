# OH_TrafficFilter_CaptureRecord

```c
typedef struct OH_TrafficFilter_CaptureRecord {...} OH_TrafficFilter_CaptureRecord
```

## 概述

抓包记录。 一条记录对应一个被捕获的报文（或其截断部分）。系统使用内部传输头存放UID、方向等过滤元数据，其后为原始IP数据； 系统会剥离内部传输头，并通过该结构体递送记录。

<!--Device-struct OH_TrafficFilter_CaptureRecord {...}--><!--Device-struct OH_TrafficFilter_CaptureRecord {...}-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.1.0

**相关模块：** [TrafficFilter](capi-network-kit-trafficfilter.md)

**所在头文件：** [net_trafficfilter_type.h](capi-net-trafficfilter-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint32_t tsSec | 时间戳的秒部分（实际时间，在创建会话时对齐）。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t tsSec--><!--Device-uint32_t tsSec-End--> |
| uint32_t tsUsec | 时间戳的微秒部分。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t tsUsec--><!--Device-uint32_t tsUsec-End--> |
| uint32_t inclLen | 实际抓取长度（snaplen截断后），单位为字节。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t inclLen--><!--Device-uint32_t inclLen-End--> |
| uint32_t origLen | 报文原始长度（snaplen截断前），单位为字节。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t origLen--><!--Device-uint32_t origLen-End--> |
| const uint8_t \*data | 抓包数据指针。数据布局由[pcapHeader](capi-trafficfilter-oh-trafficfilter-captureconfig.md)字段决定：非0时， 数据以16字节PCAP记录头（ts_sec/ts_usec/incl_len/orig_len，小端序）开始，后跟原始IP报文； 为0时，数据直接为原始IP报文。仅在回调调用期间有效，回调返回后不可再访问该指针。<br>**起始版本：** 26.1.0<br><!--Device-const uint8_t *data--><!--Device-const uint8_t *data-End--> |


