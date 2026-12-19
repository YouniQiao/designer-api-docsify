# getSwitchStatus

## 导入模块

```TypeScript
import { deviceSettings } from '@kit.MDMKit';
```

## getSwitchStatus

```TypeScript
function getSwitchStatus(key: SwitchKey): SwitchStatus
```

查询开关状态。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ENTERPRISE_MANAGE_SETTINGS](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_settings) or [ohos.permission.PERSONAL_MANAGE_RESTRICTIONS](../../../security/AccessToken/restricted-permissions.md#ohospermissionpersonal_manage_restrictions)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-deviceSettings-function getSwitchStatus(key: SwitchKey): SwitchStatus--><!--Device-deviceSettings-function getSwitchStatus(key: SwitchKey): SwitchStatus-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| key | [SwitchKey](arkts-mdm-devicesettings-switchkey-e.md) | 是 | 开关名称。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [SwitchStatus](arkts-mdm-devicesettings-switchstatus-e.md) | 开关状态。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) | The administrator application does not have permission to manage the device. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-参数校验失败) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
