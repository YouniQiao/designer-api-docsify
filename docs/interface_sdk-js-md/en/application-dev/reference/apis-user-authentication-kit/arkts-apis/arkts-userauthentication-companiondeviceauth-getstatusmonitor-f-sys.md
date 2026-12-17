# getStatusMonitor (System API)

## Modules to Import

```TypeScript
import { companionDeviceAuth } from '@kit.UserAuthenticationKit';
```

## getStatusMonitor

```TypeScript
function getStatusMonitor(localUserId: number): StatusMonitor
```

Obtains the status monitor. This API is used to obtain the status monitor object of a specified user. The object can be used to query and subscribe to the template status, continuous authentication status, and available device status of the companion device.

Lifecycle: Subscriptions are maintained per user on the system service side. Call the corresponding **off** method to unsubscribe and release resources when they are no longer needed. Registered subscriptions are automatically cleared when the application process exits.

**Since:** 23

**Required permissions:** [ohos.permission.USE_USER_IDM](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionuse_user_idm)

**Model restriction:** This API can be used only in the stage model.

<!--Device-companionDeviceAuth-function getStatusMonitor(localUserId: int): StatusMonitor--><!--Device-companionDeviceAuth-function getStatusMonitor(localUserId: int): StatusMonitor-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.CompanionDeviceAuth

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| localUserId | number | Yes | Local user ID. A non-negative integer that identifies the user on the primary device and is used to obtain the Companion Device status monitor for the user. An exception is thrown with error code 32600002 if a nonexistent user ID is passed in. |

**Return value:**

| Type | Description |
| --- | --- |
| [StatusMonitor](arkts-userauthentication-companiondeviceauth-statusmonitor-i-sys.md) | Status listener object. This command can be used to query the template status([getTemplateStatus()](arkts-userauthentication-companiondeviceauth-statusmonitor-i-sys.md#gettemplatestatus)), subscribe to the template change([onTemplateChange()](arkts-userauthentication-companiondeviceauth-statusmonitor-i-sys.md#ontemplatechange)), subscribe to the device change([onAvailableDeviceChange()](arkts-userauthentication-companiondeviceauth-statusmonitor-i-sys.md#onavailabledevicechange)), and subscribe to the continuous authentication status([onContinuousAuthChange()](arkts-userauthentication-companiondeviceauth-statusmonitor-i-sys.md#oncontinuousauthchange)). |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Not system application. |
| [32600001](../errorcode-useriam.md#32600001-system-service-not-working-properly) | The system service is not working properly. Please try again later. |
| [32600002](../errorcode-useriam.md#32600002-template-not-found) | The local user is not found. |
