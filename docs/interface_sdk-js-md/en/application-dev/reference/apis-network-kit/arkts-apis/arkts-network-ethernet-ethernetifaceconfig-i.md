# EthernetIfaceConfig

```TypeScript
export interface EthernetIfaceConfig
```

Defines Ethernet interface configuration information.

**Since:** 26.1.0

<!--Device-ethernet-export interface EthernetIfaceConfig--><!--Device-ethernet-export interface EthernetIfaceConfig-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet

## Modules to Import

```TypeScript
import { ethernet } from '@kit.NetworkKit';
```

## iface

```TypeScript
iface: string
```

Ethernet NIC name, for example, eth0.

**Type:** string

**Since:** 26.1.0

<!--Device-EthernetIfaceConfig-iface: string--><!--Device-EthernetIfaceConfig-iface: string-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet

## ipv4Info

```TypeScript
ipv4Info: IpInfo
```

IPv4 configuration information.

**Type:** [IpInfo](arkts-network-ethernet-ipinfo-i.md)

**Since:** 26.1.0

<!--Device-EthernetIfaceConfig-ipv4Info: IpInfo--><!--Device-EthernetIfaceConfig-ipv4Info: IpInfo-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet

## ipv6Info

```TypeScript
ipv6Info: IpInfo
```

IPv6 configuration information.

**Type:** [IpInfo](arkts-network-ethernet-ipinfo-i.md)

**Since:** 26.1.0

<!--Device-EthernetIfaceConfig-ipv6Info: IpInfo--><!--Device-EthernetIfaceConfig-ipv6Info: IpInfo-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet
