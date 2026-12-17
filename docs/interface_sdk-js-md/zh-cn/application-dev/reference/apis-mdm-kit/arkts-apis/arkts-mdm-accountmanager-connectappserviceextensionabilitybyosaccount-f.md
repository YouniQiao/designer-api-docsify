# connectAppServiceExtensionAbilityByOsAccount

## 导入模块

```TypeScript
import { accountManager } from '@kit.MDMKit';
```

## connectAppServiceExtensionAbilityByOsAccount

```TypeScript
function connectAppServiceExtensionAbilityByOsAccount(want: Want, callback: ConnectCallback, accountId: number): Promise<number>
```

跨系统账号连接AppServiceExtensionAbility。该接口通过MDM服务连接运行在指定系统账号下的AppServiceExtensionAbility。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ENTERPRISE_INTERACT_ACROSS_LOCAL_ACCOUNTS](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_interact_across_local_accounts)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-accountManager-function connectAppServiceExtensionAbilityByOsAccount(want: Want, callback: ConnectCallback, accountId: number): Promise<number>--><!--Device-accountManager-function connectAppServiceExtensionAbilityByOsAccount(want: Want, callback: ConnectCallback, accountId: number): Promise<number>-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| want | [Want](../../apis-ability-kit/arkts-apis/arkts-ability-app-ability-want-want-c.md) | 是 | 连接AppServiceExtensionAbility的Want信息。 |
| callback | [ConnectCallback](arkts-mdm-accountmanager-connectcallback-i.md) | 是 | 用于接收连接状态变化的回调。 |
| accountId | number | 是 | 系统账号ID。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;number&gt; | 连接ID。大于0表示连接请求已被接受，连接结果通过回调通知。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) | The administrator application does not have permission to manage the device. |
| [9200006](../errorcode-enterpriseDeviceManager.md#9200006-指定的用户id非法) | The specified account ID is invalid. |
| [9200015](../errorcode-enterpriseDeviceManager.md#9200015-组件不存在) | The ability does not exist. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
| [9201069](../errorcode-enterpriseDeviceManager.md#9201069-连接appserviceextensionability失败) | Failed to connect the AppServiceExtensionAbility. |
| [9201070](../errorcode-enterpriseDeviceManager.md#9201070-ability类型不正确) | Incorrect ability type. |
| [9201071](../errorcode-enterpriseDeviceManager.md#9201071-目标ability不可见) | The target ability is invisible. |
| [9201073](../errorcode-enterpriseDeviceManager.md#9201073-无权限访问目标ability) | Permission denied to access the target ability. |
| [9201074](../errorcode-enterpriseDeviceManager.md#9201074-目标ability未启动时不允许连接) | The target ability has not been started yet. |
| [9201075](../errorcode-enterpriseDeviceManager.md#9201075-目标应用无appservice权限) | The target application does not have the AppService permission. |
| [9201076](../errorcode-enterpriseDeviceManager.md#9201076-隐私空间下不允许跨用户连接appserviceextensionability) | Cross-user connection to AppServiceExtensionAbility is not allowed in private space. |
