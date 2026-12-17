# installInhouseApp

## 导入模块

```TypeScript
import { bundleManager } from '@kit.MDMKit';
```

## installInhouseApp

```TypeScript
function installInhouseApp(appInfo: InhouseAppInfo, accountId: number): Promise<void>
```

为指定用户安装In-house应用。使用Promise异步回调。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ENTERPRISE_INSTALL_BUNDLE](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_install_bundle)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-bundleManager-function installInhouseApp(appInfo: InhouseAppInfo, accountId: number): Promise<void>--><!--Device-bundleManager-function installInhouseApp(appInfo: InhouseAppInfo, accountId: number): Promise<void>-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| appInfo | [InhouseAppInfo](arkts-mdm-bundlemanager-inhouseappinfo-i.md) | 是 | 待安装的In-house应用信息。 |
| accountId | number | 是 | 用户ID，取值范围：大于等于0。<br> accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-osaccount-accountmanager-i.md#getosaccountlocalid)等接口来获取。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | 无返回结果的Promise对象。当应用程序包安装失败时，抛出错误对象。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) | The administrator application does not have permission to manage the device. |
| [9200006](../errorcode-enterpriseDeviceManager.md#9200006-指定的用户id非法) | The specified account ID is invalid. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-参数校验失败) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
| [9201081](../errorcode-enterpriseDeviceManager.md#9201081-应用清单校验失败) | Manifest verification failed. |
| [9201082](../errorcode-enterpriseDeviceManager.md#9201082-安装包校验失败) | Installation package verification failed. |
| [9201083](../errorcode-enterpriseDeviceManager.md#9201083-安装包分发类型校验失败) | Failed to verify the installation package distribution type. |
| [9201084](../errorcode-enterpriseDeviceManager.md#9201084-安装任务创建失败) | Failed to create the installation task. |
