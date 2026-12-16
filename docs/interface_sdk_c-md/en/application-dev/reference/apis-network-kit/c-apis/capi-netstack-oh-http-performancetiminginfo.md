# OH_Http_PerformanceTimingInfo

```c
typedef struct OH_Http_PerformanceTimingInfo {...} OH_Http_PerformanceTimingInfo
```

## Overview

Defines the performance time of each HTTP response phase, in milliseconds. You can use the [OH_Http_GetResponsePerformanceTimingInfo()](capi-http-interceptor-h.md#oh_http_getresponseperformancetiminginfo) interface to obtain the value from the interceptor processing function callback. <br>Value range: The type of all member variables is double. The time unit is ms. The value range is a real number greater than or equal to 0. The actual value depends on the request duration.<br>*

<!--Device-struct OH_Http_PerformanceTimingInfo {...}--><!--Device-struct OH_Http_PerformanceTimingInfo {...}-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 26.1.0

**Related module**: [netstack](capi-network-kit-netstack.md)

**Header file**: [http_interceptor_type.h](capi-http-interceptor-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| double dnsTiming | Duration from the time when the request starts to the time when the DNS resolution is complete.<br>**Since**: 26.1.0<br><!--Device-double dnsTiming--><!--Device-double dnsTiming-End--> |
| double tcpTiming | Duration from the start of a request to the completion of a TCP connection.<br>**Since**: 26.1.0<br><!--Device-double tcpTiming--><!--Device-double tcpTiming-End--> |
| double tlsTiming | Duration from the time when a request is sent to the time when the TLS handshake is complete.<br>**Since**: 26.1.0<br><!--Device-double tlsTiming--><!--Device-double tlsTiming-End--> |
| double firstSendTiming | Duration from the time when a request is sent to the time when data is about to be transferred.<br>**Since**: 26.1.0<br><!--Device-double firstSendTiming--><!--Device-double firstSendTiming-End--> |
| double firstReceiveTiming | Duration from the time when a request is sent to the time when the first byte is received.<br>**Since**: 26.1.0<br><!--Device-double firstReceiveTiming--><!--Device-double firstReceiveTiming-End--> |
| double totalFinishTiming | Duration from the time when the request starts to the time when the HTTP transmission is complete.<br>**Since**: 26.1.0<br><!--Device-double totalFinishTiming--><!--Device-double totalFinishTiming-End--> |
| double redirectTiming | Duration from the time when a request is sent to the time when all redirection steps are completed.<br>**Since**: 26.1.0<br><!--Device-double redirectTiming--><!--Device-double redirectTiming-End--> |
| double responseHeaderTiming | The duration from the time when the request function starts to the time when the response header is received is timed by the Network Kit during callback. 0 if the response interceptor is not enabled at request initiation.<br>**Since**: 26.1.0<br><!--Device-double responseHeaderTiming--><!--Device-double responseHeaderTiming-End--> |
| double responseBodyTiming | The duration from the time when the request function starts to the time when the response body is received is counted by the network kit during callback. 0 if the response interceptor is not enabled at request initiation.<br>**Since**: 26.1.0<br><!--Device-double responseBodyTiming--><!--Device-double responseBodyTiming-End--> |
| double totalTiming | The duration from the time when the request function starts to the time when the interceptor obtains the response snapshot is counted by the Network Kit during callback. 0 if the response interceptor is not enabled at request initiation.<br>**Since**: 26.1.0<br><!--Device-double totalTiming--><!--Device-double totalTiming-End--> |


