# GetReportData

```TypeScript
interface GetReportData
```

Describes the events for sending [GET_REPORT](../../../connectivity/bluetooth/terminology.md#hid) transmission requests by an HID host to an HID device.

**Since:** 23

<!--Device-hid-interface GetReportData--><!--Device-hid-interface GetReportData-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { hid } from '@kit.ConnectivityKit';
```

## bufferSize

```TypeScript
bufferSize: number
```

Length of received data, in bytes.

**Type:** number

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-GetReportData-bufferSize: int--><!--Device-GetReportData-bufferSize: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## id

```TypeScript
id: number
```

Report ID defined in the descriptor provided by [HidDeviceSdp](arkts-connectivity-hid-hiddevicesdp-i.md) during HID device registration, which is used to identify the report type. For a simple device without an ID, this parameter must be set to **0**. For a device that defines multiple report IDs, the corresponding ID value must be passed, which must be the same as the value defined in the descriptor.

**Type:** number

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-GetReportData-id: int--><!--Device-GetReportData-id: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## type

```TypeScript
type: ReportType
```

Report type.

**Type:** [ReportType](arkts-connectivity-hid-reporttype-e.md)

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-GetReportData-type: ReportType--><!--Device-GetReportData-type: ReportType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
