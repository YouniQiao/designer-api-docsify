# requestControlAppPermissionFromUser

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## requestControlAppPermissionFromUser

```TypeScript
export function requestControlAppPermissionFromUser(context: Context, appInfo: AppInfo[]):
    Promise<ControlAppStatusResult[]>
```

This interface is used to request the control permission of a specified application from a user. The user dialog box is displayed to obtain the control authorization decision of the user for each application. The returned result reflects the user's decision to allow or reject each application and corresponds to the sequence of the input list. Use Promise asynchronous callbacks.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.CONTROL_DEVICE](../../../security/AccessToken/restricted-permissions.md#ohospermissioncontrol_device)

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-abilityToolAccessCtrl-export function requestControlAppPermissionFromUser(context: Context, appInfo: AppInfo[]):    Promise<ControlAppStatusResult[]>--><!--Device-abilityToolAccessCtrl-export function requestControlAppPermissionFromUser(context: Context, appInfo: AppInfo[]):    Promise<ControlAppStatusResult[]>-End-->

**System capability:** SystemCapability.Security.Asset

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| context | Context | Yes | Application context. |
| appInfo | [AppInfo](arkts-ability-abilitytoolaccessctrl-appinfo-i.md)[] | Yes | Indicates the application information list, which specifies the application for which the control permission needs to be requested. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[ControlAppStatusResult](arkts-ability-abilitytoolaccessctrl-controlappstatusresult-i.md)[]&gt; | Promise object, which returns the result list of control permission status, which corresponds to the input list sequence. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [24010000](../errorcode-abilityToolAccessCtrl-sys.md#24010000-invalid-parameter) | Invalid parameter. Context is invalid, appInfo is empty, bundleName is invalid, etc. |
| [24010001](../errorcode-abilityToolAccessCtrl-sys.md#24010001-system-service-abnormal) | Service is abnormal. Possible cause: IPC failed. |
| [24010002](../errorcode-abilityToolAccessCtrl-sys.md#24010002-internal-service-error) | Common internal error. Possible cause: dependent service unavailable, resource access failure, etc. |
