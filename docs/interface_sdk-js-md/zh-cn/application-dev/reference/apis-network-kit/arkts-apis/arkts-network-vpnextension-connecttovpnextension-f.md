# connectToVpnExtension

## 导入模块

```TypeScript
import { vpnExtension } from '@kit.NetworkKit';
```

## connectToVpnExtension

```TypeScript
function connectToVpnExtension(want: Want): Promise<VpnConnection>
```

应用主进程重启后，重新接管本应用中仍在运行的VPN扩展能力。使用Promise异步返回结果。

> **说明：** 
> 
> 此前启动该扩展时，必须将[vpnExtension.startVpnExtensionAbility()]
> [startVpnExtensionAbility](arkts-network-vpnextension-startvpnextensionability-f.md#startvpnextensionability-2)
> 接口的systemProxyKeepalive参数设置为true才能调用本接口重新接管。
> <br>接管成功后，可通过返回的[VpnConnection](arkts-network-vpnextension-vpnconnection-i.md)实例管理已有VPN连接，
> 例如调用[destroy()](arkts-network-vpnextension-vpnconnection-i.md#destroy)销毁连接。接管本身不会创建VPN连接。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-vpnExtension-function connectToVpnExtension(want: Want): Promise<VpnConnection>--><!--Device-vpnExtension-function connectToVpnExtension(want: Want): Promise<VpnConnection>-End-->

**系统能力：** SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| want | [Want](../../apis-ability-kit/arkts-apis/arkts-ability-app-ability-want-want-c.md) | 是 | 指定要重新接管的VPN扩展能力。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;[VpnConnection](arkts-network-vpnextension-vpnconnection-i.md)&gt; | Promise对象，返回用于管理已有VPN连接的VpnConnection实例。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [2200002](../errorcode-net-ethernet.md#2200002-连接服务失败) | Operation failed. Cannot connect to service. |
