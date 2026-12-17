# onAutoModeChange (System API)

## Modules to Import

```TypeScript
import { brightness } from '@kit.BasicServicesKit';
```

## onAutoModeChange

```TypeScript
function onAutoModeChange(callback: Callback<boolean>): void
```

Subscribes to automatic brightness adjustment mode change events of the screen with ID 0.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-brightness-function onAutoModeChange(callback: Callback<boolean>): void--><!--Device-brightness-function onAutoModeChange(callback: Callback<boolean>): void-End-->

**System capability:** SystemCapability.PowerManager.DisplayPowerManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](arkts-basicservices-base-callback-i.md)&lt;boolean&gt; | Yes | Callback function. The value **true** indicates that the automatic brightness adjustment mode is enabled, and **false** indicates the opposite. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [4700101](../errorcode-brightness.md#4700101-service-connection-failure) | Failed to connect to the service. |
