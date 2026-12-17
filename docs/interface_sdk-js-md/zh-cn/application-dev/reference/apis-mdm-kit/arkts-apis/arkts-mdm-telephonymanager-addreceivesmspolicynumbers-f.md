# addReceiveSmsPolicyNumbers

## 导入模块

```TypeScript
import { telephonyManager } from '@kit.MDMKit';
```

## addReceiveSmsPolicyNumbers

```TypeScript
function addReceiveSmsPolicyNumbers(policy: adminManager.Policy, numbers: Array<string>): void
```

添加短信接收的允许或禁用名单，如果不添加名单，任意号码都可以接收短信，添加后只有名单内的号码允许或禁止接收短信。例如，企业可限制员工只能接收特定号码发来的短信，或禁止接收骚扰号码发来的短信。

以下情况下，通过本接口添加短信接收的允许或禁用名单，会报策略冲突：

1. 设备短信能力已被禁用，再通过本接口添加短信接收的禁用或允许名单，返回203错误码。解除禁用设备短信能力后，可解除冲突。
2. 已经通过本接口设置了短信接收的禁用名单，再通过本接口添加短信接收允许名单，返回9200010错误码。通过[removeReceiveSmsPolicyNumbers](arkts-mdm-telephonymanager-removereceivesmspolicynumbers-f.md)接口将之前设置的短信接收禁用名单移除后，可解除冲突。
3. 已经通过本接口设置了短信接收的允许名单，再通过本接口添加短信接收禁用名单，返回9200010错误码。通过[removeReceiveSmsPolicyNumbers](arkts-mdm-telephonymanager-removereceivesmspolicynumbers-f.md)接口将之前设置的短信接收允许名单移除后，可解除冲突。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ENTERPRISE_MANAGE_TELEPHONY](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_telephony)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-telephonyManager-function addReceiveSmsPolicyNumbers(policy: adminManager.Policy, numbers: Array<string>): void--><!--Device-telephonyManager-function addReceiveSmsPolicyNumbers(policy: adminManager.Policy, numbers: Array<string>): void-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| policy | [adminManager.Policy](arkts-mdm-adminmanager-policy-e.md) | 是 | 允许或禁用名单策略。BLOCK_LIST为禁用名单，TRUST_LIST为允许名单。 |
| numbers | Array&lt;string&gt; | 是 | 短信号码列表，当前仅支持全号码匹配。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [203](../../errorcode-universal.md#203-企业管理策略禁止使用此系统功能) | This function is prohibited by enterprise management policies. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) | The administrator application does not have permission to manage the device. |
| [9200010](../errorcode-enterpriseDeviceManager.md#9200010-策略冲突) | A conflict policy has been configured. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-参数校验失败) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
