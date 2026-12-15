# ScanReportMode

```TypeScript
enum ScanReportMode
```

Enumerates scan result reporting modes.

<!--Table: 20%; 10%; 70%-->

**Since:** 15

<!--Device-ble-enum ScanReportMode--><!--Device-ble-enum ScanReportMode-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## BATCH

```TypeScript
BATCH = 2
```

Batch scan reporting mode.

<br>- In this mode, you need to use the APIs in the [BleScanner](arkts-connectivity-ble-blescanner-i.md) class to initiate scanning. <br>- This mode reduces the frequency at which scan results are reported, enabling the system to remain in sleep mode for extended periods and thus reducing the overall power consumption of the device. <br>- In this mode, the BLE advertising packets that meet the filtering criteria are not reported immediately. Instead, they are reported after being cached for a period of time (specified by **interval** in [ScanOptions](arkts-connectivity-ble-scanoptions-i.md)).

**Since:** 19

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 19.

<!--Device-ScanReportMode-BATCH = 2--><!--Device-ScanReportMode-BATCH = 2-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## FENCE_SENSITIVITY_HIGH

```TypeScript
FENCE_SENSITIVITY_HIGH = 11
```

High-sensitivity geofence reporting mode.

<br>- In this mode, advertising packets are reported only when the device enters or leaves the geofence. <br>- This mode is applicable when the signal strength is relatively low and advertising packets are transmitted sparsely within a short period of time. <br>- When advertising packets are detected for the first time, the device enters the geofence and reporting is triggered once. <br>- If no advertising packets are detected within the specified period of time, the device leaves the geofence and reporting is triggered once.

**Since:** 18

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 18.

<!--Device-ScanReportMode-FENCE_SENSITIVITY_HIGH = 11--><!--Device-ScanReportMode-FENCE_SENSITIVITY_HIGH = 11-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## FENCE_SENSITIVITY_LOW

```TypeScript
FENCE_SENSITIVITY_LOW = 10
```

Low-sensitivity geofence reporting mode.

<br>- In this mode, advertising packets are reported only when the device enters or leaves the geofence. <br>- This mode is applicable when the signal strength is relatively high and advertising packets are transmitted densely within a short period of time. <br>- When advertising packets are detected for the first time, the device enters the geofence and reporting is triggered once. <br>- If no advertising packets are detected within the specified period of time, the device leaves the geofence and reporting is triggered once.

**Since:** 18

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 18.

<!--Device-ScanReportMode-FENCE_SENSITIVITY_LOW = 10--><!--Device-ScanReportMode-FENCE_SENSITIVITY_LOW = 10-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## NORMAL

```TypeScript
NORMAL = 1
```

Conventional reporting mode. The BLE advertising packets that meet the filter criteria are reported immediately after being scanned.

**Since:** 15

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 15.

<!--Device-ScanReportMode-NORMAL = 1--><!--Device-ScanReportMode-NORMAL = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
