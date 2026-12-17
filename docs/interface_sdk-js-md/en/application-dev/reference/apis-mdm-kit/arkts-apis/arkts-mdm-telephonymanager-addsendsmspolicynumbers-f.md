# addSendSmsPolicyNumbers

## Modules to Import

```TypeScript
import { telephonyManager } from '@kit.MDMKit';
```

## addSendSmsPolicyNumbers

```TypeScript
function addSendSmsPolicyNumbers(policy: adminManager.Policy, numbers: Array<string>): void
```

Adds the trustlist or blocklist for outgoing SMS messages. If no list is set, all numbers can send SMS messages. Once a list is added, only numbers on the list are allowed (or blocked) from sending SMS messages. For example, an enterprise can restrict employees to sending SMS messages only to customer service hotlines, or prohibit them from sending SMS messages to specific numbers.

A policy conflict is reported when this API is called in the following scenarios:

1. The device's SMS capability has been disabled. Adding an outgoing SMS trustlist or blocklist returns error code

 203. To resolve the conflict, enable the SMS capability first.
2. If an outgoing SMS blocklist has been set via this API, using this API again to add an outgoing SMS trustlist
returns error code 9200010. To resolve the conflict, remove the previously set blocklist via the [removeSendSmsPolicyNumbers](arkts-mdm-telephonymanager-removesendsmspolicynumbers-f.md) API.
3. If an outgoing SMS trustlist has been set via this API, using this API again to add an outgoing SMS blocklist
returns error code 9200010. To resolve the conflict, remove the previously set trustlist via the [removeSendSmsPolicyNumbers](arkts-mdm-telephonymanager-removesendsmspolicynumbers-f.md) API.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ENTERPRISE_MANAGE_TELEPHONY](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_telephony)

**Model restriction:** This API can be used only in the stage model.

<!--Device-telephonyManager-function addSendSmsPolicyNumbers(policy: adminManager.Policy, numbers: Array<string>): void--><!--Device-telephonyManager-function addSendSmsPolicyNumbers(policy: adminManager.Policy, numbers: Array<string>): void-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| policy | [adminManager.Policy](arkts-mdm-adminmanager-policy-e.md) | Yes | Policy for trustlist or blocklist. **BLOCK_LIST** indicates a blocklist, and **TRUST_LIST** indicates a trustlist. |
| numbers | Array&lt;string&gt; | Yes | List of phone numbers. Currently, only full number matching is supported. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [203](../../errorcode-universal.md#203-system-function-prohibited-by-enterprise-management-policies) | This function is prohibited by enterprise management policies. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200010](../errorcode-enterpriseDeviceManager.md#9200010-policy-conflict) | A conflict policy has been configured. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-parameter-verification-failed) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
