# disconnectAppServiceExtensionAbility

## Modules to Import

```TypeScript
import { accountManager } from '@kit.MDMKit';
```

## disconnectAppServiceExtensionAbility

```TypeScript
function disconnectAppServiceExtensionAbility(connectionId: number): Promise<void>
```

Disconnects from an AppServiceExtensionAbility.

**Since:** 26.1.0

**Required permissions:** ohos.permission.ENTERPRISE_SET_ACCOUNT_POLICY

**Model restriction:** This API can be used only in the stage model.

<!--Device-accountManager-function disconnectAppServiceExtensionAbility(connectionId: number): Promise<void>--><!--Device-accountManager-function disconnectAppServiceExtensionAbility(connectionId: number): Promise<void>-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| connectionId | number | Yes | Connection ID returned by connectAppServiceExtensionAbilityByOsAccount. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Indicates whether the disconnection is successful. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
| 9201077 | The connection does not exist. |
| 9201078 | Failed to disconnect the AppServiceExtensionAbility. |
