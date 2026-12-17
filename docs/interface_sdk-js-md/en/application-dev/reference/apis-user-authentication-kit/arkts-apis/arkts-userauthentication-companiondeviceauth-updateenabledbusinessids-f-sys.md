# updateEnabledBusinessIds (System API)

## Modules to Import

```TypeScript
import { companionDeviceAuth } from '@kit.UserAuthenticationKit';
```

## updateEnabledBusinessIds

```TypeScript
function updateEnabledBusinessIds(templateId: Uint8Array, enabledBusinessIds: number[]): Promise<void>
```

Updates the business scope supported by the specified companion device template. This API is used to modify the list of business IDs enabled for a registered template, thereby controlling the business scenarios in which the template can be used. This API uses a promise to return the result.

Effective mechanism: The update takes effect immediately. The next authentication is determined based on the new business scope, without the need to restart the application or re-authenticate.

**Since:** 23

**Required permissions:** [ohos.permission.USE_USER_IDM](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionuse_user_idm)

**Model restriction:** This API can be used only in the stage model.

<!--Device-companionDeviceAuth-function updateEnabledBusinessIds(templateId: Uint8Array, enabledBusinessIds: int[]): Promise<void>--><!--Device-companionDeviceAuth-function updateEnabledBusinessIds(templateId: Uint8Array, enabledBusinessIds: int[]): Promise<void>-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.CompanionDeviceAuth

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| templateId | Uint8Array | Yes | ID of a target template. Unique ID of the template whose business scope is to be updated, which can be obtained through [getTemplateStatus()](arkts-userauthentication-companiondeviceauth-statusmonitor-i-sys.md#gettemplatestatus). |
| enabledBusinessIds | number[] | Yes | Set of service IDs supported by the template. List of business scenarios to be enabled, for example, [BusinessId.DEFAULT]. Different service IDs correspond to different authentication scenarios and can be configured based on service requirements.(The value of vendor-defined service IDs must be greater than or equal to 10,000.) |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Not system application. |
| [32600001](../errorcode-useriam.md#32600001-system-service-not-working-properly) | The system service is not working properly. Please try again later. |
| [32600002](../errorcode-useriam.md#32600002-template-not-found) | The template is not found. |
| [32600003](../errorcode-useriam.md#32600003-invalid-service-id) | The business ID is invalid. |
