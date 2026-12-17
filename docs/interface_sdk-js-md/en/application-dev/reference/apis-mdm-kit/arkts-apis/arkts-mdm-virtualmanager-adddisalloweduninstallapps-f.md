# addDisallowedUninstallApps

## Modules to Import

```TypeScript
import { virtualManager } from '@kit.MDMKit';
```

## addDisallowedUninstallApps

```TypeScript
function addDisallowedUninstallApps(packageNames: Array<string>, accountId: number): void
```

Adds applications to the uninstallation blocklist. After being added, the applications in the blocklist cannot be uninstalled. For example, an enterprise can add necessary enterprise applications to the uninstallation blocklist to prevent them from being uninstalled by mistake, ensuring the security of enterprise device management.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ENTERPRISE_MANAGE_VIRTUAL](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_virtual)

**Model restriction:** This API can be used only in the stage model.

<!--Device-virtualManager-function addDisallowedUninstallApps(packageNames: Array<string>, accountId: number): void--><!--Device-virtualManager-function addDisallowedUninstallApps(packageNames: Array<string>, accountId: number): void-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| packageNames | Array&lt;string&gt; | Yes | Names of the applications to be added to the blocklist. |
| accountId | number | Yes | User account ID. <br>The value must be greater than or equal to 0. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200006](../errorcode-enterpriseDeviceManager.md#9200006-invalid-user-id) | The specified account ID is invalid. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-parameter-verification-failed) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
| [9200019](../errorcode-enterpriseDeviceManager.md#9200019-policy-list-exceeds-the-limit) | The policy list has exceeded the limit. |
