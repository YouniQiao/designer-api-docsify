# IpInfo

```TypeScript
export interface IpInfo
```

IP配置信息。

**起始版本：** 26.1.0

<!--Device-ethernet-export interface IpInfo--><!--Device-ethernet-export interface IpInfo-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

## 导入模块

```TypeScript
import { ethernet } from '@kit.NetworkKit';
```

## dhcpServerIP

```TypeScript
dhcpServerIP: NetAddress
```

DHCP服务器地址。

**类型：** [NetAddress](arkts-network-ethernet-netaddress-t.md)

**起始版本：** 26.1.0

<!--Device-IpInfo-dhcpServerIP: NetAddress--><!--Device-IpInfo-dhcpServerIP: NetAddress-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

## dnsServers

```TypeScript
dnsServers: Array<NetAddress>
```

DNS服务器地址列表。

**类型：** Array&lt;[NetAddress](arkts-network-ethernet-netaddress-t.md)&gt;

**起始版本：** 26.1.0

<!--Device-IpInfo-dnsServers: Array<NetAddress>--><!--Device-IpInfo-dnsServers: Array<NetAddress>-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

## gateway

```TypeScript
gateway: Array<NetAddress>
```

网关地址列表。

**类型：** Array&lt;[NetAddress](arkts-network-ethernet-netaddress-t.md)&gt;

**起始版本：** 26.1.0

<!--Device-IpInfo-gateway: Array<NetAddress>--><!--Device-IpInfo-gateway: Array<NetAddress>-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

## ipAddresses

```TypeScript
ipAddresses: Array<NetAddress>
```

IP地址列表。

**类型：** Array&lt;[NetAddress](arkts-network-ethernet-netaddress-t.md)&gt;

**起始版本：** 26.1.0

<!--Device-IpInfo-ipAddresses: Array<NetAddress>--><!--Device-IpInfo-ipAddresses: Array<NetAddress>-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

## leaseDuration

```TypeScript
leaseDuration: number
```

DHCP租期，单位为秒。0表示静态模式或未获取到租期；-1表示无限租期。

**类型：** number

**起始版本：** 26.1.0

<!--Device-IpInfo-leaseDuration: int--><!--Device-IpInfo-leaseDuration: int-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

## mode

```TypeScript
mode: IPSetMode
```

连接配置模式。

**类型：** [IPSetMode](arkts-network-ethernet-ipsetmode-e.md)

**起始版本：** 26.1.0

<!--Device-IpInfo-mode: IPSetMode--><!--Device-IpInfo-mode: IPSetMode-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

## netMask

```TypeScript
netMask: Array<NetAddress>
```

子网掩码列表

**类型：** Array&lt;[NetAddress](arkts-network-ethernet-netaddress-t.md)&gt;

**起始版本：** 26.1.0

<!--Device-IpInfo-netMask: Array<NetAddress>--><!--Device-IpInfo-netMask: Array<NetAddress>-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet
