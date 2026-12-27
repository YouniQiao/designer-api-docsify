# getPresetDefaultApplications（系统接口）

## 导入模块

```TypeScript
import { defaultAppManager } from '@kit.AbilityKit';
```

## getPresetDefaultApplications

```TypeScript
function getPresetDefaultApplications(appType?: ApplicationType): Promise<Map<ApplicationType, BundleInfo>>
```

查询系统预置的默认应用列表。若不传appType参数，则返回全部默认应用；若传入appType，则仅返回该类型对应的默认应用。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.GET_DEFAULT_APPLICATION](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionget_default_application)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-defaultAppManager-function getPresetDefaultApplications(appType?: ApplicationType): Promise<Map<ApplicationType, BundleInfo>>--><!--Device-defaultAppManager-function getPresetDefaultApplications(appType?: ApplicationType): Promise<Map<ApplicationType, BundleInfo>>-End-->

**系统能力：** SystemCapability.BundleManager.BundleFramework.DefaultApp

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| appType | [ApplicationType](arkts-ability-defaultappmanager-applicationtype-e.md) | 否 | 传入[ApplicationType](arkts-ability-defaultappmanager-applicationtype-e.md)枚举值。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;Map&lt;[ApplicationType](arkts-ability-defaultappmanager-applicationtype-e.md), [BundleInfo](arkts-ability-bundleinfo-i.md)&gt;&gt; | Promise对象，返回系统预置的默认应用列表。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [17700023](../errorcode-bundle.md#17700023-指定的默认应用不存在) | The specified default app does not exist. |
| [17700025](../errorcode-bundle.md#17700025-输入的type无效) | The specified type is invalid. |
| [17700101](../errorcode-bundle.md#17700101-包管理服务异常) | Bundle manager service exception. |
