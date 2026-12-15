# ScanReport

```TypeScript
interface ScanReport
```

Defines the scan report.

**Since:** 15

<!--Device-ble-interface ScanReport--><!--Device-ble-interface ScanReport-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## reportType

```TypeScript
reportType: ScanReportType
```

Type of the scan report.

**Type:** [ScanReportType](arkts-connectivity-ble-scanreporttype-e.md)

**Since:** 15

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 15.

<!--Device-ScanReport-reportType: ScanReportType--><!--Device-ScanReport-reportType: ScanReportType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## scanResult

```TypeScript
scanResult: Array<ScanResult>
```

Scan result to be reported upon scanning advertising packets that meet the filter criteria.

**Type:** Array&lt;[ScanResult](arkts-connectivity-ble-scanresult-i.md)&gt;

**Since:** 15

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 15.

<!--Device-ScanReport-scanResult: Array<ScanResult>--><!--Device-ScanReport-scanResult: Array<ScanResult>-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
