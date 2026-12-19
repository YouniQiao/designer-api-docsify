# getSwitchStatus

## Modules to Import

```TypeScript
import { deviceSettings } from '@kit.MDMKit';
```

## getSwitchStatus

```TypeScript
function getSwitchStatus(key: SwitchKey): SwitchStatus
```

Gets the status of a switch.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ENTERPRISE_MANAGE_SETTINGS](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_settings) or [ohos.permission.PERSONAL_MANAGE_RESTRICTIONS](../../../security/AccessToken/restricted-permissions.md#ohospermissionpersonal_manage_restrictions)

**Model restriction:** This API can be used only in the stage model.

<!--Device-deviceSettings-function getSwitchStatus(key: SwitchKey): SwitchStatus--><!--Device-deviceSettings-function getSwitchStatus(key: SwitchKey): SwitchStatus-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| key | [SwitchKey](arkts-mdm-devicesettings-switchkey-e.md) | Yes | key indicates the key of switch. |

**Return value:**

| Type | Description |
| --- | --- |
| [SwitchStatus](arkts-mdm-devicesettings-switchstatus-e.md) | the status of the switch. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-parameter-verification-failed) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
