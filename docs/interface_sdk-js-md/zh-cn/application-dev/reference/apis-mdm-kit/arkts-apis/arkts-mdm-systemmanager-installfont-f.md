# installFont

## 导入模块

```TypeScript
import { systemManager } from '@kit.MDMKit';
```

## installFont

```TypeScript
function installFont(path: string): Promise<void>
```

从指定路径将字体文件安装到系统字体库中。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ENTERPRISE_MANAGE_SYSTEM](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_system)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-systemManager-function installFont(path: string): Promise<void>--><!--Device-systemManager-function installFont(path: string): Promise<void>-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 要安装的字体文件的路径。 |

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
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-参数校验失败) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
| [9201060](../errorcode-enterpriseDeviceManager.md#9201060-字体文件不存在) | Font file does not exist. |
| [9201061](../errorcode-enterpriseDeviceManager.md#9201061-字体文件不支持安装) | Font not supported. |
| [9201062](../errorcode-enterpriseDeviceManager.md#9201062-字体已安装) | Font already installed. |
| [9201063](../errorcode-enterpriseDeviceManager.md#9201063-安装字体数量超上限) | Number of installed fonts exceeds the limit. |
| [9201072](../errorcode-enterpriseDeviceManager.md#9201072-无效路径) | Invalid path. |
