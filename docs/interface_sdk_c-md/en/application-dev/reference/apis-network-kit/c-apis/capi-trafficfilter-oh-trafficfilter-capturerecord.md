# OH_TrafficFilter_CaptureRecord

```c
typedef struct OH_TrafficFilter_CaptureRecord {...} OH_TrafficFilter_CaptureRecord
```

## Overview

Indicates the packet capture record. A record corresponds to a captured packet(or its truncated part). The system uses the internal transmission header to store the filtering metadata such as the UID and direction, followed by the original IP data. The system peels off the internal transfer header and delivers the record through this structure.

<!--Device-struct OH_TrafficFilter_CaptureRecord {...}--><!--Device-struct OH_TrafficFilter_CaptureRecord {...}-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.1.0

**Related module**: [TrafficFilter](capi-network-kit-trafficfilter.md)

**Header file**: [net_trafficfilter_type.h](capi-net-trafficfilter-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| uint32_t tsSec | The second part of the timestamp (actual time, aligned when the session was created).<br>**Since**: 26.1.0<br><!--Device-uint32_t tsSec--><!--Device-uint32_t tsSec-End--> |
| uint32_t tsUsec | The microsecond portion of the timestamp.<br>**Since**: 26.1.0<br><!--Device-uint32_t tsUsec--><!--Device-uint32_t tsUsec-End--> |
| uint32_t inclLen | Actual capture length (after snaplen is truncated), in bytes.<br>**Since**: 26.1.0<br><!--Device-uint32_t inclLen--><!--Device-uint32_t inclLen-End--> |
| uint32_t origLen | Original packet length (before snaplen truncation), in bytes.<br>**Since**: 26.1.0<br><!--Device-uint32_t origLen--><!--Device-uint32_t origLen-End--> |
| const uint8_t \*data | Pointer to the packet capture data. The data layout is determined by the [pcapHeader](capi-trafficfilter-oh-trafficfilter-captureconfig.md) field. If the value is not 0, the data starts with a 16-byte PCAP record header(ts_sec/ts_usec/incl_len/orig_len, little-endian order) followed by the original IP packet. If the value is 0, the data is the original IP packet. The pointer is valid only during the callback. The pointer cannot be accessed after the callback is returned.<br>**Since**: 26.1.0<br><!--Device-const uint8_t *data--><!--Device-const uint8_t *data-End--> |


