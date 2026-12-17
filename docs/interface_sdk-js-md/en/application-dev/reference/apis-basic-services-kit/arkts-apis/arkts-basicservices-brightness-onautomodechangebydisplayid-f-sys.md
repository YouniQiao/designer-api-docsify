# onAutoModeChangeByDisplayId (System API)

## Modules to Import

```TypeScript
import { brightness } from '@kit.BasicServicesKit';
```

## onAutoModeChangeByDisplayId

```TypeScript
function onAutoModeChangeByDisplayId(displayId: number, callback: Callback<boolean>): void
```

Subscribes to automatic brightness adjustment mode change events of the specified screen.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-brightness-function onAutoModeChangeByDisplayId(displayId: int, callback: Callback<boolean>): void--><!--Device-brightness-function onAutoModeChangeByDisplayId(displayId: int, callback: Callback<boolean>): void-End-->

**System capability:** SystemCapability.PowerManager.DisplayPowerManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| displayId | number | Yes | ID of the display. <br>Value range: [0,10000]. |
| callback | [Callback](arkts-basicservices-base-callback-i.md)&lt;boolean&gt; | Yes | Callback function. The value **true** indicates that the automatic brightness adjustment mode is enabled, and **false** indicates the opposite. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [4700101](../errorcode-brightness.md#4700101-service-connection-failure) | Failed to connect to the service. |
