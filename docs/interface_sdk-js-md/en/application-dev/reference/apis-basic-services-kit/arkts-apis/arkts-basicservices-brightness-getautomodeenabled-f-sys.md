# getAutoModeEnabled (System API)

## Modules to Import

```TypeScript
import { brightness } from '@kit.BasicServicesKit';
```

## getAutoModeEnabled

```TypeScript
function getAutoModeEnabled(): boolean
```

Checks whether the automatic brightness adjustment mode is enabled for the screen with ID 0.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-brightness-function getAutoModeEnabled(): boolean--><!--Device-brightness-function getAutoModeEnabled(): boolean-End-->

**System capability:** SystemCapability.PowerManager.DisplayPowerManager

**System API:** This is a system API.

**Return value:**

| Type | Description |
| --- | --- |
| boolean | Result of the query. The value **true** indicates that the automatic brightness adjustment mode is enabled, and **false** indicates the opposite. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [4700101](../errorcode-brightness.md#4700101-service-connection-failure) | Failed to connect to the service. |


## getAutoModeEnabled

```TypeScript
function getAutoModeEnabled(displayId: number): boolean
```

Checks whether the automatic brightness adjustment mode is enabled for the specified screen.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-brightness-function getAutoModeEnabled(displayId: int): boolean--><!--Device-brightness-function getAutoModeEnabled(displayId: int): boolean-End-->

**System capability:** SystemCapability.PowerManager.DisplayPowerManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| displayId | number | Yes | ID of the display. <br>Value range: [0,10000]. |

**Return value:**

| Type | Description |
| --- | --- |
| boolean | Result of the query. The value **true** indicates that the automatic brightness adjustment mode is enabled, and **false** indicates the opposite. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [4700101](../errorcode-brightness.md#4700101-service-connection-failure) | Failed to connect to the service. |
