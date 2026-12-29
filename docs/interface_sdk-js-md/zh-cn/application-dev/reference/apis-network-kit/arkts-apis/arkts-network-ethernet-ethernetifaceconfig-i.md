# EthernetIfaceConfig

```TypeScript
export interface EthernetIfaceConfig
```

以太网接口配置信息。

**起始版本：** 26.1.0

<!--Device-ethernet-export interface EthernetIfaceConfig--><!--Device-ethernet-export interface EthernetIfaceConfig-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

## 导入模块

```TypeScript
import { ethernet } from '@kit.NetworkKit';
```

## iface

```TypeScript
iface: string
```

以太网网卡名称，如“eth0”。

**类型：** string

**起始版本：** 26.1.0

<!--Device-EthernetIfaceConfig-iface: string--><!--Device-EthernetIfaceConfig-iface: string-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

## ipv4Info

```TypeScript
ipv4Info: IpInfo
```

IPv4配置信息。

**类型：** [IpInfo](arkts-network-ethernet-ipinfo-i.md)

**起始版本：** 26.1.0

<!--Device-EthernetIfaceConfig-ipv4Info: IpInfo--><!--Device-EthernetIfaceConfig-ipv4Info: IpInfo-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

## ipv6Info

```TypeScript
ipv6Info: IpInfo
```

IPv6配置信息。

**类型：** [IpInfo](arkts-network-ethernet-ipinfo-i.md)

**起始版本：** 26.1.0

<!--Device-EthernetIfaceConfig-ipv6Info: IpInfo--><!--Device-EthernetIfaceConfig-ipv6Info: IpInfo-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet
