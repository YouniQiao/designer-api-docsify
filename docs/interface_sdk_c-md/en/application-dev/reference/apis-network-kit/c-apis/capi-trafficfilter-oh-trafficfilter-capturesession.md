# OH_TrafficFilter_CaptureSession

```c
typedef struct OH_TrafficFilter_CaptureSession OH_TrafficFilter_CaptureSession
```

## Overview

Handle of the packet capture session. The handle is managed by the system. The caller cannot modify it, copy it to other processes, or release it. After [OH_TrafficFilter_DestroyCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroycapturesession) is successfully called, the handle becomes invalid.

<!--Device-typedef struct OH_TrafficFilter_CaptureSession OH_TrafficFilter_CaptureSession--><!--Device-typedef struct OH_TrafficFilter_CaptureSession OH_TrafficFilter_CaptureSession-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.1.0

**Related module**: [TrafficFilter](capi-network-kit-trafficfilter.md)

**Header file**: [net_trafficfilter_type.h](capi-net-trafficfilter-type-h.md)

