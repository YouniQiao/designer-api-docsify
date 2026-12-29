# updateExtensionInfo (System API)

## Modules to Import

```TypeScript
import { print } from '@kit.BasicServicesKit';
```

## updateExtensionInfo

```TypeScript
function updateExtensionInfo(info: string, callback: AsyncCallback<void>): void
```

Updates the printer extension information. This API uses an asynchronous callback to return the result.

**Since:** 10

**Required permissions:** [ohos.permission.MANAGE_PRINT_JOB](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_print_job)

<!--Device-print-function updateExtensionInfo(info: string, callback: AsyncCallback<void>): void--><!--Device-print-function updateExtensionInfo(info: string, callback: AsyncCallback<void>): void-End-->

**System capability:** SystemCapability.Print.PrintFramework

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| info | string | Yes | Printer extension change information. |
| callback | [AsyncCallback](arkts-basicservices-base-asynccallback-i.md)&lt;void&gt; | Yes | Callback invoked after the printer extension information is asynchronously updated. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | [Async] Parameter error. Possible causes: <br>1. Mandatory parameters are left unspecified. <br>2. Incorrect parameter types. <br>3. Parameter verification failed. |

<!--Del-->
**Examples**

```TypeScript
import { print } from '@kit.BasicServicesKit';
import { BusinessError } from '@kit.BasicServicesKit';

let info : string = 'WIFI_INACTIVE';
print.updateExtensionInfo(info, (error: BusinessError) => {
    if (error) {
        console.error(`Failed to update extension info. Code: ${error.code}, message: ${error.message}`);
    } else {
        console.info('updateExtensionInfo success');
    }
});
```

<!--DelEnd-->


## updateExtensionInfo

```TypeScript
function updateExtensionInfo(info: string): Promise<void>
```

Updates the printer extension information. This API uses a promise to return the result.

**Since:** 10

**Required permissions:** [ohos.permission.MANAGE_PRINT_JOB](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_print_job)

<!--Device-print-function updateExtensionInfo(info: string): Promise<void>--><!--Device-print-function updateExtensionInfo(info: string): Promise<void>-End-->

**System capability:** SystemCapability.Print.PrintFramework

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| info | string | Yes | Printer extension change information. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | [Async] Parameter error. Possible causes: <br>1. Mandatory parameters are left unspecified. <br>2. Incorrect parameter types. <br>3. Parameter verification failed. |

<!--Del-->
**Examples**

```TypeScript
import { print } from '@kit.BasicServicesKit';
import { BusinessError } from '@kit.BasicServicesKit';

let info : string = 'WIFI_INACTIVE';
print.updateExtensionInfo(info).then(() => {
    console.info('updateExtensionInfo success');
}).catch((error: BusinessError) => {
    console.error(`Failed to update extension info. Code: ${error.code}, message: ${error.message}`);
});
```

<!--DelEnd-->
