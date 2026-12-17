# getDisallowedUninstallApps

## 导入模块

```TypeScript
import { virtualManager } from '@kit.MDMKit';
```

## getDisallowedUninstallApps

```TypeScript
function getDisallowedUninstallApps(accountId: number, queryPolicy?: common.QueryPolicy): Array<string>
```

获取应用卸载禁止名单。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ENTERPRISE_MANAGE_VIRTUAL](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_virtual)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-virtualManager-function getDisallowedUninstallApps(accountId: number, queryPolicy?: common.QueryPolicy): Array<string>--><!--Device-virtualManager-function getDisallowedUninstallApps(accountId: number, queryPolicy?: common.QueryPolicy): Array<string>-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| accountId | number | 是 | 用户账号ID，取值需大于等于0。<br>取值应≥0。 |
| queryPolicy | [common.QueryPolicy](arkts-mdm-common-querypolicy-e.md) | 否 | 查询策略。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array&lt;string&gt; | 返回卸载禁止名单中的应用包名。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) | The administrator application does not have permission to manage the device. |
| [9200006](../errorcode-enterpriseDeviceManager.md#9200006-指定的用户id非法) | The specified account ID is invalid. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
