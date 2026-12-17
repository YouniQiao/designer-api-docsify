# connectAppServiceExtensionAbilityByOsAccount

## Modules to Import

```TypeScript
import { accountManager } from '@kit.MDMKit';
```

## connectAppServiceExtensionAbilityByOsAccount

```TypeScript
function connectAppServiceExtensionAbilityByOsAccount(want: Want, callback: ConnectCallback, accountId: number): Promise<number>
```

Connects to an AppServiceExtensionAbility across OS accounts. This API connects to the AppServiceExtensionAbility running in the specified OS account through the MDM service.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ENTERPRISE_INTERACT_ACROSS_LOCAL_ACCOUNTS](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_interact_across_local_accounts)

**Model restriction:** This API can be used only in the stage model.

<!--Device-accountManager-function connectAppServiceExtensionAbilityByOsAccount(want: Want, callback: ConnectCallback, accountId: number): Promise<number>--><!--Device-accountManager-function connectAppServiceExtensionAbilityByOsAccount(want: Want, callback: ConnectCallback, accountId: number): Promise<number>-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| want | [Want](../../apis-ability-kit/arkts-apis/arkts-ability-app-ability-want-want-c.md) | Yes | Want information for connecting to the AppServiceExtensionAbility. |
| callback | [ConnectCallback](arkts-mdm-accountmanager-connectcallback-i.md) | Yes | Callback for receiving connection state changes. |
| accountId | number | Yes | OS account ID. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;number&gt; | Connection ID. A value greater than 0 indicates that the connection request is accepted. The connection result is notified through the callback. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200006](../errorcode-enterpriseDeviceManager.md#9200006-invalid-user-id) | The specified account ID is invalid. |
| [9200015](../errorcode-enterpriseDeviceManager.md#9200015-component-not-exist) | The ability does not exist. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
| 9201069 | Failed to connect the AppServiceExtensionAbility. |
| 9201070 | Incorrect ability type. |
| 9201071 | The target ability is invisible. |
| 9201073 | Permission denied to access the target ability. |
| 9201074 | The target ability has not been started yet. |
| 9201075 | The target application does not have the AppService permission. |
| 9201076 | Cross-user connection to AppServiceExtensionAbility is not allowed in private space. |
