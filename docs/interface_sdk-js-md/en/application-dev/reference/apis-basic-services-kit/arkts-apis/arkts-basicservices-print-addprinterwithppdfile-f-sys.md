# addPrinterWithPpdFile (System API)

## Modules to Import

```TypeScript
import { print } from '@kit.BasicServicesKit';
```

## addPrinterWithPpdFile

```TypeScript
function addPrinterWithPpdFile(printerId: string, uri: string, ppdFd: number, options?: string): Promise<boolean>
```

Use the local PPD file to add the printer to the system, using the Promise asynchronous callback. This interface is applicable to the scenario where you manually specify the local PPD driver file to add a printer.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.MANAGE_PRINT_JOB](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_print_job)

**Model restriction:** This API can be used only in the stage model.

<!--Device-print-function addPrinterWithPpdFile(printerId: string, uri: string, ppdFd: int, options?: string): Promise<boolean>--><!--Device-print-function addPrinterWithPpdFile(printerId: string, uri: string, ppdFd: int, options?: string): Promise<boolean>-End-->

**System capability:** SystemCapability.Print.PrintFramework

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| printerId | string | Yes | ID of the discovered printer to be connected. <br>This parameter can be an empty string. If this parameter is left blank, add printers by URI(IP address or custom queue). If this parameter is not left blank, add printers by discovery record. |
| uri | string | Yes | Printer URI. |
| ppdFd | number | Yes | File descriptor for the local PPD file. <br>The value must be an integer. |
| options | string | No | A JSON object string representing a printer option parameter. This field is reserved and is not enabled. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;boolean&gt; | Promise object. If true is returned, the printer is added successfully. If false is returned, the printer fails to be added. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [13100002](../errorcode-print.md#13100002-rpc-failure) | The print service cannot be found. |
| [13100003](../errorcode-print.md#13100003-print-service-exception) | Add the printer to system failed. |
