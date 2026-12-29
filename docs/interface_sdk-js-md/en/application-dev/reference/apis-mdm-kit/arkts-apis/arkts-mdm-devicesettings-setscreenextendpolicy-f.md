# setScreenExtendPolicy

## Modules to Import

```TypeScript
import { deviceSettings } from '@kit.MDMKit';
```

## setScreenExtendPolicy

```TypeScript
function setScreenExtendPolicy(screenId: number, extendPolicy: ExtendPolicy): void
```

Sets the display mode between the main screen and the extended screens.

The caller must have been enabled as an enterprise administrator in advance, for example, by calling [enableAdmin](arkts-mdm-adminmanager-enableadmin-f-sys.md). This API uses the caller's own administrator information automatically.

If **screenId** is **0**, the policy applies to all extended screens; otherwise, it applies only to the specified extended screen. The policy takes effect immediately and is not persisted; it becomes invalid after the device is restarted.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ENTERPRISE_MANAGE_SETTINGS](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_settings)

**Model restriction:** This API can be used only in the stage model.

<!--Device-deviceSettings-function setScreenExtendPolicy(screenId: number, extendPolicy: ExtendPolicy): void--><!--Device-deviceSettings-function setScreenExtendPolicy(screenId: number, extendPolicy: ExtendPolicy): void-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| screenId | number | Yes | Screen ID. The value **0** indicates that the policy applies to all extended screens; other values indicate the ID of a specific extended screen. <br>The main screen ID is not allowed. If the main screen ID is passed in or no extended screen is connected, error code 9201086 is returned. <br>If the specified screen does not exist, error code 9201087 is returned. |
| extendPolicy | [ExtendPolicy](arkts-mdm-devicesettings-extendpolicy-e.md) | Yes | Display mode of the extended screen. Only **MIRROR** and **EXTEND** are supported. If an invalid value is passed in, error code 9200012 is returned. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-parameter-verification-failed) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
| 9201086 | Cannot set the extension policy on the main screen. |
| 9201087 | Screen does not exist. |
