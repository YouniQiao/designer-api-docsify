# getEthernetIfaceConfig

## 导入模块

```TypeScript
import { ethernet } from '@kit.NetworkKit';
```

## getEthernetIfaceConfig

```TypeScript
function getEthernetIfaceConfig(iface: string): Promise<EthernetIfaceConfig>
```

获取指定以太网网卡的IP配置信息。使用Promise异步回调。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.GET_NETWORK_INFO](../../../security/AccessToken/permissions-for-all.md#ohospermissionget_network_info)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ethernet-function getEthernetIfaceConfig(iface: string): Promise<EthernetIfaceConfig>--><!--Device-ethernet-function getEthernetIfaceConfig(iface: string): Promise<EthernetIfaceConfig>-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| iface | string | 是 | 以太网网卡名称，如“eth0”。非以太网网卡或名称不存在时返回2201005。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;[EthernetIfaceConfig](arkts-network-ethernet-ethernetifaceconfig-i.md)&gt; | Promise对象，返回指定接口配置信息。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [2200001](../errorcode-net-ethernet.md#2200001-非法参数值) | Invalid parameter value. |
| [2200002](../errorcode-net-ethernet.md#2200002-连接服务失败) | Failed to connect to the service. |
| [2200003](../errorcode-net-ethernet.md#2200003-系统内部错误) | System internal error. |
| [2201005](../errorcode-net-ethernet.md#2201005-设备信息不存在) | Device information does not exist. |
