# getDisallowedUninstallApps

## Modules to Import

```TypeScript
import { virtualManager } from '@kit.MDMKit';
```

## getDisallowedUninstallApps

```TypeScript
function getDisallowedUninstallApps(accountId: number, queryPolicy?: common.QueryPolicy): Array<string>
```

Obtains applications in the uninstallation blocklist.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ENTERPRISE_MANAGE_VIRTUAL](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_virtual)

**Model restriction:** This API can be used only in the stage model.

<!--Device-virtualManager-function getDisallowedUninstallApps(accountId: number, queryPolicy?: common.QueryPolicy): Array<string>--><!--Device-virtualManager-function getDisallowedUninstallApps(accountId: number, queryPolicy?: common.QueryPolicy): Array<string>-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| accountId | number | Yes | User account ID. <br>The value must be greater than or equal to 0. |
| queryPolicy | [common.QueryPolicy](arkts-mdm-common-querypolicy-e.md) | No | Query policy. |

**Return value:**

| Type | Description |
| --- | --- |
| Array&lt;string&gt; | Names of the applications in the uninstallation blocklist. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200006](../errorcode-enterpriseDeviceManager.md#9200006-invalid-user-id) | The specified account ID is invalid. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
