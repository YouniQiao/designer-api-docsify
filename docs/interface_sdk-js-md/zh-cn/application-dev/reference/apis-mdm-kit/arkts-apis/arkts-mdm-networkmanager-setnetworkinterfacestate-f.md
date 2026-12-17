# setNetworkInterfaceState

## 导入模块

```TypeScript
import { networkManager } from '@kit.MDMKit';
```

## setNetworkInterfaceState

```TypeScript
function setNetworkInterfaceState(interfaceName: string, interfaceState: common.NetworkInterfaceState): Promise<void>
```

设置网络接口状态。该接口适用于企业网络管理场景，例如启用或禁用指定网络接口、实现网络访问控制以及优化网络资源分配。帮助企业集中管理网络连接，确保网络访问符合企业安全策略。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ENTERPRISE_MANAGE_NETWORK](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_network)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-networkManager-function setNetworkInterfaceState(interfaceName: string, interfaceState: common.NetworkInterfaceState): Promise<void>--><!--Device-networkManager-function setNetworkInterfaceState(interfaceName: string, interfaceState: common.NetworkInterfaceState): Promise<void>-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| interfaceName | string | 是 | Network interface name. |
| interfaceState | [common.NetworkInterfaceState](arkts-mdm-common-networkinterfacestate-e.md) | 是 | Network interface state to set. |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) | The administrator application does not have permission to manage the device. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-参数校验失败) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
| [9201080](../errorcode-enterpriseDeviceManager.md#9201080-网卡不存在) | The network interface does not exist. |
