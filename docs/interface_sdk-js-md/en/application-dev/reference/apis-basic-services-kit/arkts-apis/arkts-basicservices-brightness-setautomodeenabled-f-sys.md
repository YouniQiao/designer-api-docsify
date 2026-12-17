# setAutoModeEnabled (System API)

## Modules to Import

```TypeScript
import { brightness } from '@kit.BasicServicesKit';
```

## setAutoModeEnabled

```TypeScript
function setAutoModeEnabled(enable: boolean): void
```

Sets whether to enable the automatic brightness adjustment mode for the screen with ID 0.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-brightness-function setAutoModeEnabled(enable: boolean): void--><!--Device-brightness-function setAutoModeEnabled(enable: boolean): void-End-->

**System capability:** SystemCapability.PowerManager.DisplayPowerManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| enable | boolean | Yes | Whether to enable the automatic brightness adjustment mode. The value **true** indicates that the automatic brightness adjustment mode is enabled, and **false** indicates the opposite. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [4700101](../errorcode-brightness.md#4700101-service-connection-failure) | Failed to connect to the service. |


## setAutoModeEnabled

```TypeScript
function setAutoModeEnabled(enable: boolean, displayId: number): void
```

Sets whether to enable the automatic brightness adjustment mode for the specified screen.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-brightness-function setAutoModeEnabled(enable: boolean, displayId: int): void--><!--Device-brightness-function setAutoModeEnabled(enable: boolean, displayId: int): void-End-->

**System capability:** SystemCapability.PowerManager.DisplayPowerManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| enable | boolean | Yes | Whether to enable the automatic brightness adjustment mode. The value **true** indicates that the automatic brightness adjustment mode is enabled, and **false** indicates the opposite. |
| displayId | number | Yes | ID of the display. <br>Value range: [0,10000]. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [4700101](../errorcode-brightness.md#4700101-service-connection-failure) | Failed to connect to the service. |
