# installVirtualApp

## 导入模块

```TypeScript
import { virtualManager } from '@kit.MDMKit';
```

## installVirtualApp

```TypeScript
function installVirtualApp(filePaths: Array<string>, accountId: number): Promise<void>
```

在虚拟设备上安装应用。例如，企业可在虚拟设备上安装指定的企业应用，以满足企业设备管理和测试的需求。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ENTERPRISE_MANAGE_VIRTUAL](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_virtual)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-virtualManager-function installVirtualApp(filePaths: Array<string>, accountId: number): Promise<void>--><!--Device-virtualManager-function installVirtualApp(filePaths: Array<string>, accountId: number): Promise<void>-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| filePaths | Array&lt;string&gt; | 是 | 应用安装包文件路径数组。 |
| accountId | number | 是 | 用户账号ID，取值需大于等于0。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) | The administrator application does not have permission to manage the device. |
| [9200006](../errorcode-enterpriseDeviceManager.md#9200006-指定的用户id非法) | The specified account ID is invalid. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
| [9201072](../errorcode-enterpriseDeviceManager.md#9201072-无效路径) | Invalid path. |
| [9201088](../errorcode-enterpriseDeviceManager.md#9201088-虚拟服务未启动) | The virtual machine has not been started. |
| [9201089](../errorcode-enterpriseDeviceManager.md#9201089-安装包数量超过上限) | The number of installation packages exceeds the upper limit. |
