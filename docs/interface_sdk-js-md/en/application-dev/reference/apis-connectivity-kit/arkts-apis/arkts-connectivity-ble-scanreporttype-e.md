# ScanReportType

```TypeScript
enum ScanReportType
```

Enumerates scan report types.

**Since:** 15

<!--Device-ble-enum ScanReportType--><!--Device-ble-enum ScanReportType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## ON_BATCH

```TypeScript
ON_BATCH = 3
```

Triggers reporting when BLE advertising packets that meet the filter criteria are found. The reporting interval is the value of **interval** in [ScanOptions](arkts-connectivity-ble-scanoptions-i.md). It applies only to the batch reporting mode ([BATCH](arkts-connectivity-ble-scanreportmode-e.md)).

**Since:** 19

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 19.

<!--Device-ScanReportType-ON_BATCH = 3--><!--Device-ScanReportType-ON_BATCH = 3-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## ON_FOUND

```TypeScript
ON_FOUND = 1
```

Triggers reporting when BLE advertising packets that meet the filter criteria are found. It applies to both the conventional and geofence reporting modes.

**Since:** 15

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 15.

<!--Device-ScanReportType-ON_FOUND = 1--><!--Device-ScanReportType-ON_FOUND = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## ON_LOST

```TypeScript
ON_LOST = 2
```

Triggers reporting when no BLE advertising packets that meet the filter criteria are found. It applies only to the geofence reporting mode.

**Since:** 15

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 15.

<!--Device-ScanReportType-ON_LOST = 2--><!--Device-ScanReportType-ON_LOST = 2-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
