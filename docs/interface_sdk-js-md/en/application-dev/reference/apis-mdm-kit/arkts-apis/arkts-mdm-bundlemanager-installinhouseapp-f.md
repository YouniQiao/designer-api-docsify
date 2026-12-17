# installInhouseApp

## Modules to Import

```TypeScript
import { bundleManager } from '@kit.MDMKit';
```

## installInhouseApp

```TypeScript
function installInhouseApp(appInfo: InhouseAppInfo, accountId: number): Promise<void>
```

Installs an in-house application for a specified user. This API uses a promise to return the result.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ENTERPRISE_INSTALL_BUNDLE](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_install_bundle)

**Model restriction:** This API can be used only in the stage model.

<!--Device-bundleManager-function installInhouseApp(appInfo: InhouseAppInfo, accountId: number): Promise<void>--><!--Device-bundleManager-function installInhouseApp(appInfo: InhouseAppInfo, accountId: number): Promise<void>-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| appInfo | [InhouseAppInfo](arkts-mdm-bundlemanager-inhouseappinfo-i.md) | Yes | Information about the in-house application to be installed. |
| accountId | number | Yes | User ID, which must be greater than or equal to 0. <br> You can call [getOsAccountLocalId](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-osaccount-accountmanager-i.md#getosaccountlocalid) or other APIs of **@ohos.account.osAccount** to obtain the user ID. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. An error object will be thrown if the application fails to be installed. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200006](../errorcode-enterpriseDeviceManager.md#9200006-invalid-user-id) | The specified account ID is invalid. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-parameter-verification-failed) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
| 9201081 | Manifest verification failed. |
| 9201082 | Installation package verification failed. |
| 9201083 | Failed to verify the installation package distribution type. |
| 9201084 | Failed to create the installation task. |
