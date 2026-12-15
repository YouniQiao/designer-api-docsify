# ServiceType

```TypeScript
enum ServiceType
```

Enumerates the service types of the connection between an HID host and an HID device.

**Since:** 23

<!--Device-hid-enum ServiceType--><!--Device-hid-enum ServiceType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## SERVICE_BEST_EFFORT

```TypeScript
SERVICE_BEST_EFFORT = 1
```

High-speed mode. The transmission rate is the fastest, but data packets may be lost or out of order. This mode is applicable to scenarios that are sensitive to latency but insensitive to packet loss.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-ServiceType-SERVICE_BEST_EFFORT = 1--><!--Device-ServiceType-SERVICE_BEST_EFFORT = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## SERVICE_GUARANTEED

```TypeScript
SERVICE_GUARANTEED = 2
```

Reliable mode. The transmission speed is slow, but data is correctly delivered. This mode is applicable to scenarios such as file transfer.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-ServiceType-SERVICE_GUARANTEED = 2--><!--Device-ServiceType-SERVICE_GUARANTEED = 2-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## SERVICE_NO_TRAFFIC

```TypeScript
SERVICE_NO_TRAFFIC = 0
```

Low-power mode. Only the connection is maintained, and no application data is transmitted. The power consumption is the lowest.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-ServiceType-SERVICE_NO_TRAFFIC = 0--><!--Device-ServiceType-SERVICE_NO_TRAFFIC = 0-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
