# getPrinterLocalizedStrings (System API)

## Modules to Import

```TypeScript
import { print } from '@kit.BasicServicesKit';
```

## getPrinterLocalizedStrings

```TypeScript
function getPrinterLocalizedStrings(printerId: string, language: string): Promise<string>
```

Query the option strings embedded in the printer driver of a specified printer in a specified language. This API uses a promise to return the result.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.MANAGE_PRINT_JOB](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_print_job)

**Model restriction:** This API can be used only in the stage model.

<!--Device-print-function getPrinterLocalizedStrings(printerId: string, language: string): Promise<string>--><!--Device-print-function getPrinterLocalizedStrings(printerId: string, language: string): Promise<string>-End-->

**System capability:** SystemCapability.Print.PrintFramework

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| printerId | string | Yes | Indicates the printer ID. <br>The printer must have been added to the system. |
| language | string | Yes | Indicates the language to query. <br>Take the value from the 'ppdAvailableLanguages' key in the 'options' field of the printer capability. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;string&gt; | Promise used to return the localized strings in JSON format. <br>An empty string is returned when the queried language has no translation at all. <br>The result always contains the keys 'language' and 'advanceOptions'. The keys'mediaSizeMap' and 'mediaTypeMap' are returned when the printer has corresponding entries. The key 'ppdOptionTextMap' is optional, and its presence varies by device. The value of 'language' is the language tag passed by the caller. <br>The text of an option consists of the 'default' key and the key of the queried language. An entry with a translation in the language returns the translated text, and an entry without one returns an empty string. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [13100002](../errorcode-print.md#13100002-rpc-failure) | The print service cannot be found. |
| [13100003](../errorcode-print.md#13100003-print-service-exception) | The print service is unavailable. |
| [13100005](../errorcode-print.md#13100005-invalid-printer) | Can not find the printer or printer's ppd file in system. |
| 13100007 | Failed to read or parse the PPD file. |
