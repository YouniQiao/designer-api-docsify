# setScreenExtendPolicy

## 导入模块

```TypeScript
import { deviceSettings } from '@kit.MDMKit';
```

## setScreenExtendPolicy

```TypeScript
function setScreenExtendPolicy(screenId: number, extendPolicy: ExtendPolicy): void
```

设置主屏与扩展屏之间的显示模式。

调用方必须已提前被启用为企业管理员，例如通过调用[enableAdmin](arkts-mdm-adminmanager-enableadmin-f-sys.md)。该接口会自动使用调用方自身的管理员信息。

如果 **screenId** 为 **0**，则该策略应用于所有扩展屏；否则仅应用于指定的扩展屏。该策略立即生效且不会被持久化，设备重启后失效。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ENTERPRISE_MANAGE_SETTINGS](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_settings)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-deviceSettings-function setScreenExtendPolicy(screenId: number, extendPolicy: ExtendPolicy): void--><!--Device-deviceSettings-function setScreenExtendPolicy(screenId: number, extendPolicy: ExtendPolicy): void-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| screenId | number | 是 | 屏幕 ID。取值为 **0** 时表示该策略应用于所有扩展屏；其他取值表示指定的扩展屏 ID。<br>不允许传入主屏 ID。如果传入主屏 ID 或未连接扩展屏，返回错误码 9201086。<br>如果指定的屏幕不存在，返回错误码 9201087。 |
| extendPolicy | [ExtendPolicy](arkts-mdm-devicesettings-extendpolicy-e.md) | 是 | 扩展屏的显示模式。仅支持 **MIRROR** 和 **EXTEND**。如果传入无效值，返回错误码 9200012。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) | The administrator application does not have permission to manage the device. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-参数校验失败) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
| [9201086](../errorcode-enterpriseDeviceManager.md#9201086-主屏幕无法设置扩展策略) | Cannot set the extension policy on the main screen. |
| [9201087](../errorcode-enterpriseDeviceManager.md#9201087-屏幕不存在) | Screen does not exist. |
