# setNetworkWaterMark

## 导入模块

```TypeScript
import { netFirewall } from '@kit.NetworkKit';
```

## setNetworkWaterMark

```TypeScript
function setNetworkWaterMark(mark: number): void
```

设置外发TCP报文携带的网络水印。

在TCP flags保留位（reserved字段）注入水印，使本设备所有外发TCP报文携带唯一标记，对端安全服务器可据此识别报文来源。

> **说明：** 
> 
> 1. 本接口当前仅PC/2in1产品形态支持；其他产品调用本接口将抛出错误码801。
> 2. 开启水印后，经本设备转发或共享（热点/USB共享等）的TCP流量也会被打上本设备的网络水印。
> 3. 未调用本接口时，报文默认不携带水印，等同关闭状态；设置mark为0（水印值0）与“未设置”状态不同，报文保留位将注入水印0。mark为8表示关闭水印。
> 4. 本接口设置后立即生效，重启后设置失效；如果接口被多次调用，最后一次调用会覆盖前一次的调用。

**所需权限**:ohos.permission.MANAGE_NET_FIREWALL

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.MANAGE_NET_FIREWALL](../../../security/AccessToken/permissions-for-enterprise-apps.md#ohospermissionmanage_net_firewall)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-netFirewall-function setNetworkWaterMark(mark: int): void--><!--Device-netFirewall-function setNetworkWaterMark(mark: int): void-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| mark | number | 是 | 网络水印。取值范围[0, 8]：<br>- [0, 7]：TCP报文携带的有效水印值。<br>- 8：关闭水印。<br>- 其他取值：返回错误码2100001。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission denied. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [2100001](../errorcode-net-connection.md#2100001-非法参数值) | Invalid parameter value. |
| [2100002](../errorcode-net-connection.md#2100002-连接服务失败) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-系统内部错误) | System internal error. |
