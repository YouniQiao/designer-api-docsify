# getReceiveSmsPolicyNumbers

## Modules to Import

```TypeScript
import { telephonyManager } from '@kit.MDMKit';
```

## getReceiveSmsPolicyNumbers

```TypeScript
function getReceiveSmsPolicyNumbers(policy: adminManager.Policy, queryPolicy?: common.QueryPolicy): Array<string>
```

Obtains the trustlist or blocklist for incoming SMS messages.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ENTERPRISE_MANAGE_TELEPHONY](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_telephony)

**Model restriction:** This API can be used only in the stage model.

<!--Device-telephonyManager-function getReceiveSmsPolicyNumbers(policy: adminManager.Policy, queryPolicy?: common.QueryPolicy): Array<string>--><!--Device-telephonyManager-function getReceiveSmsPolicyNumbers(policy: adminManager.Policy, queryPolicy?: common.QueryPolicy): Array<string>-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| policy | [adminManager.Policy](arkts-mdm-adminmanager-policy-e.md) | Yes | Policy for trustlist or blocklist. **BLOCK_LIST** indicates a blocklist, and **TRUST_LIST** indicates a trustlist. |
| queryPolicy | [common.QueryPolicy](arkts-mdm-common-querypolicy-e.md) | No | Query policy. If this parameter is not specified, the default value [SELF](arkts-mdm-common-querypolicy-e.md#self) is used. |

**Return value:**

| Type | Description |
| --- | --- |
| Array&lt;string&gt; | An array of numbers in the incoming SMS blocklist or trustlist. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
