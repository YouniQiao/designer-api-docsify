# removeReceiveSmsPolicyNumbers

## Modules to Import

```TypeScript
import { telephonyManager } from '@kit.MDMKit';
```

## removeReceiveSmsPolicyNumbers

```TypeScript
function removeReceiveSmsPolicyNumbers(policy: adminManager.Policy, numbers: Array<string>): void
```

Removes the trustlist or blocklist for incoming SMS messages. If the list is not set, the removal fails. For example, an enterprise can use this API when lifting incoming SMS restrictions and restoring employees' normal SMS receiving permissions.

A policy conflict is reported when this API is called in the following scenario:

If the device's SMS capability has been disabled, using this API to remove an incoming SMS trustlist or blocklist returns error code 203. To resolve the conflict, enable the SMS capability first.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ENTERPRISE_MANAGE_TELEPHONY](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_telephony)

**Model restriction:** This API can be used only in the stage model.

<!--Device-telephonyManager-function removeReceiveSmsPolicyNumbers(policy: adminManager.Policy, numbers: Array<string>): void--><!--Device-telephonyManager-function removeReceiveSmsPolicyNumbers(policy: adminManager.Policy, numbers: Array<string>): void-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| policy | [adminManager.Policy](arkts-mdm-adminmanager-policy-e.md) | Yes | Policy for trustlist or blocklist. **BLOCK_LIST** indicates a blocklist, and **TRUST_LIST** indicates a trustlist. |
| numbers | Array&lt;string&gt; | Yes | List of SMS numbers to remove. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [203](../../errorcode-universal.md#203-system-function-prohibited-by-enterprise-management-policies) | This function is prohibited by enterprise management policies. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-parameter-verification-failed) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
