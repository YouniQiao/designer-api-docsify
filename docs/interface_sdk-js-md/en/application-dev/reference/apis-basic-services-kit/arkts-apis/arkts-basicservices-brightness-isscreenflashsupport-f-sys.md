# isScreenFlashSupport (System API)

## Modules to Import

```TypeScript
import { brightness } from '@kit.BasicServicesKit';
```

## isScreenFlashSupport

```TypeScript
function isScreenFlashSupport(): boolean
```

Checks whether the device supports screen flash.

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

<!--Device-brightness-function isScreenFlashSupport(): boolean--><!--Device-brightness-function isScreenFlashSupport(): boolean-End-->

**System capability:** SystemCapability.PowerManager.DisplayPowerManager

**System API:** This is a system API.

**Return value:**

| Type | Description |
| --- | --- |
| boolean | Result of the query. The value **true** indicates that screen flash is supported, and **false** indicates the opposite. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [4700101](../errorcode-brightness.md#4700101-service-connection-failure) | Failed to connect to the service. |
