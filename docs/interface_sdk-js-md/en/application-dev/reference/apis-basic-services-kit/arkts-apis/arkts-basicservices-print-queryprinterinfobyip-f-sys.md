# queryPrinterInfoByIp (System API)

## Modules to Import

```TypeScript
import { print } from '@kit.BasicServicesKit';
```

## queryPrinterInfoByIp

```TypeScript
function queryPrinterInfoByIp(printerIp: string): Promise<void>
```

Query printer info by ip.

**Since:** 24

**Required permissions:** [ohos.permission.MANAGE_PRINT_JOB](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_print_job)

**Model restriction:** This API can be used only in the stage model.

<!--Device-print-function queryPrinterInfoByIp(printerIp: string): Promise<void>--><!--Device-print-function queryPrinterInfoByIp(printerIp: string): Promise<void>-End-->

**System capability:** SystemCapability.Print.PrintFramework

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| printerIp | string | Yes | Indicates the printer IP. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | the promise returned by the function. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [13100005](../errorcode-print.md#13100005-invalid-printer) | Invalid printer IP. |
