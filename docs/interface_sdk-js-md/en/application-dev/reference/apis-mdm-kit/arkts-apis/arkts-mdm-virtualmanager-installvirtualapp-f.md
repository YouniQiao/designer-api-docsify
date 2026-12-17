# installVirtualApp

## Modules to Import

```TypeScript
import { virtualManager } from '@kit.MDMKit';
```

## installVirtualApp

```TypeScript
function installVirtualApp(filePaths: Array<string>, accountId: number): Promise<void>
```

Install the application on the virtual appliance. For example, an enterprise can install specified enterprise applications on virtual appliances to meet enterprise device management and testing requirements.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ENTERPRISE_MANAGE_VIRTUAL](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_virtual)

**Model restriction:** This API can be used only in the stage model.

<!--Device-virtualManager-function installVirtualApp(filePaths: Array<string>, accountId: number): Promise<void>--><!--Device-virtualManager-function installVirtualApp(filePaths: Array<string>, accountId: number): Promise<void>-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| filePaths | Array&lt;string&gt; | Yes | Application installation package file path array. |
| accountId | number | Yes | User account ID. The value must be greater than or equal to 0. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise object. No result is returned. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200006](../errorcode-enterpriseDeviceManager.md#9200006-invalid-user-id) | The specified account ID is invalid. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
| 9201072 | Invalid path. |
| 9201088 | The virtual machine has not been started. |
| 9201089 | The number of installation packages exceeds the upper limit. |
