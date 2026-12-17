# offAutoModeChangeByDisplayId (System API)

## Modules to Import

```TypeScript
import { brightness } from '@kit.BasicServicesKit';
```

## offAutoModeChangeByDisplayId

```TypeScript
function offAutoModeChangeByDisplayId(displayId: number, callback?: Callback<boolean>): void
```

Unsubscribes from automatic brightness adjustment mode change events. If the listener with the specified ID does not exist, no operation is performed.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-brightness-function offAutoModeChangeByDisplayId(displayId: int, callback?: Callback<boolean>): void--><!--Device-brightness-function offAutoModeChangeByDisplayId(displayId: int, callback?: Callback<boolean>): void-End-->

**System capability:** SystemCapability.PowerManager.DisplayPowerManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| displayId | number | Yes | ID of the display. <br>Value range: [0,10000]. |
| callback | [Callback](arkts-basicservices-base-callback-i.md)&lt;boolean&gt; | No | Callback function to unregister. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [4700101](../errorcode-brightness.md#4700101-service-connection-failure) | Failed to connect to the service. |
