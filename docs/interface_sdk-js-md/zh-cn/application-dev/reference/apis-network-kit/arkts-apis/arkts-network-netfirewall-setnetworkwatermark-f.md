# setNetworkWaterMark

## 导入模块

```TypeScript
import { netFirewall } from '@kit.NetworkKit';
```

## setNetworkWaterMark

```TypeScript
function setNetworkWaterMark(mark: number): void
```

设置tcp通信的网络水印。

**所需权限**:ohos.permission.MANAGE_NET_FIREWALL

**起始版本：** 26.1.0

**需要权限：** ohos.permission.MANAGE_NET_FIREWALL

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-netFirewall-function setNetworkWaterMark(mark: int): void--><!--Device-netFirewall-function setNetworkWaterMark(mark: int): void-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| mark | number | 是 | 网络水印。<br>取值限定为整数。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission denied. |
| [2100001](../errorcode-net-connection.md#2100001-非法参数值) | Invalid parameter value. |
| [2100002](../errorcode-net-connection.md#2100002-连接服务失败) | Operation failed. Cannot connect to service. |
| [2100003](../errorcode-net-connection.md#2100003-系统内部错误) | System internal error. |
