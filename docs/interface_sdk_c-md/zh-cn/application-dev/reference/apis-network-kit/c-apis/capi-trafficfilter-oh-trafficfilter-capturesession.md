# OH_TrafficFilter_CaptureSession

```c
typedef struct OH_TrafficFilter_CaptureSession OH_TrafficFilter_CaptureSession
```

## 概述

抓包会话句柄。 该句柄由系统内部管理，调用者不得修改，不得拷贝到其他进程，也不得自行释放。 调用[OH_TrafficFilter_DestroyCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroycapturesession)成功后，句柄失效。

<!--Device-typedef struct OH_TrafficFilter_CaptureSession OH_TrafficFilter_CaptureSession--><!--Device-typedef struct OH_TrafficFilter_CaptureSession OH_TrafficFilter_CaptureSession-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.1.0

**相关模块：** [TrafficFilter](capi-network-kit-trafficfilter.md)

**所在头文件：** [net_trafficfilter_type.h](capi-net-trafficfilter-type-h.md)

