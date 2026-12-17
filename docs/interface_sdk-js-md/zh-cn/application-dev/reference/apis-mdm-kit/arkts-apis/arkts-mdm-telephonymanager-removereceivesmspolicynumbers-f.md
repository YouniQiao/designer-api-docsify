# removeReceiveSmsPolicyNumbers

## 导入模块

```TypeScript
import { telephonyManager } from '@kit.MDMKit';
```

## removeReceiveSmsPolicyNumbers

```TypeScript
function removeReceiveSmsPolicyNumbers(policy: adminManager.Policy, numbers: Array<string>): void
```

移除短信接收的允许或禁用名单，若在该名单尚未设置时进行移除，则会移除失败。例如，企业可在解除短信接收限制、恢复员工正常接收短信权限时使用。

以下情况下，通过本接口移除短信接收的允许或禁用名单，会报策略冲突：

设备短信能力已被禁用，再通过本接口移除短信接收的禁用或允许名单，返回203错误码。解除禁用设备短信能力后，可解除冲突。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ENTERPRISE_MANAGE_TELEPHONY](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_telephony)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-telephonyManager-function removeReceiveSmsPolicyNumbers(policy: adminManager.Policy, numbers: Array<string>): void--><!--Device-telephonyManager-function removeReceiveSmsPolicyNumbers(policy: adminManager.Policy, numbers: Array<string>): void-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| policy | [adminManager.Policy](arkts-mdm-adminmanager-policy-e.md) | 是 | 允许或禁用名单策略。BLOCK_LIST为禁用名单，TRUST_LIST为允许名单。 |
| numbers | Array&lt;string&gt; | 是 | 待移除的短信号码数组。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [203](../../errorcode-universal.md#203-企业管理策略禁止使用此系统功能) | This function is prohibited by enterprise management policies. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) | The administrator application does not have permission to manage the device. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-参数校验失败) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
