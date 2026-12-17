# disconnectAppServiceExtensionAbility

## 导入模块

```TypeScript
import { accountManager } from '@kit.MDMKit';
```

## disconnectAppServiceExtensionAbility

```TypeScript
function disconnectAppServiceExtensionAbility(connectionId: number): Promise<void>
```

断开与AppServiceExtensionAbility的连接。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ENTERPRISE_INTERACT_ACROSS_LOCAL_ACCOUNTS](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_interact_across_local_accounts)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-accountManager-function disconnectAppServiceExtensionAbility(connectionId: number): Promise<void>--><!--Device-accountManager-function disconnectAppServiceExtensionAbility(connectionId: number): Promise<void>-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| connectionId | number | 是 | 连接ID，由connectAppServiceExtensionAbilityByOsAccount接口返回。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | 表示断开连接是否成功。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) | The administrator application does not have permission to manage the device. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
| [9201077](../errorcode-enterpriseDeviceManager.md#9201077-连接不存在) | The connection does not exist. |
| [9201078](../errorcode-enterpriseDeviceManager.md#9201078-断开appserviceextensionability连接失败) | Failed to disconnect the AppServiceExtensionAbility. |
