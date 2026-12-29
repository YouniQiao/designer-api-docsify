# IpInfo

```TypeScript
export interface IpInfo
```

Defines IP configuration information.

**Since:** 26.1.0

<!--Device-ethernet-export interface IpInfo--><!--Device-ethernet-export interface IpInfo-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet

## Modules to Import

```TypeScript
import { ethernet } from '@kit.NetworkKit';
```

## dhcpServerIP

```TypeScript
dhcpServerIP: NetAddress
```

DHCP server address.

**Type:** [NetAddress](arkts-network-ethernet-netaddress-t.md)

**Since:** 26.1.0

<!--Device-IpInfo-dhcpServerIP: NetAddress--><!--Device-IpInfo-dhcpServerIP: NetAddress-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet

## dnsServers

```TypeScript
dnsServers: Array<NetAddress>
```

DNS server address list.

**Type:** Array&lt;[NetAddress](arkts-network-ethernet-netaddress-t.md)&gt;

**Since:** 26.1.0

<!--Device-IpInfo-dnsServers: Array<NetAddress>--><!--Device-IpInfo-dnsServers: Array<NetAddress>-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet

## gateway

```TypeScript
gateway: Array<NetAddress>
```

Gateway address list.

**Type:** Array&lt;[NetAddress](arkts-network-ethernet-netaddress-t.md)&gt;

**Since:** 26.1.0

<!--Device-IpInfo-gateway: Array<NetAddress>--><!--Device-IpInfo-gateway: Array<NetAddress>-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet

## ipAddresses

```TypeScript
ipAddresses: Array<NetAddress>
```

IP address list.

**Type:** Array&lt;[NetAddress](arkts-network-ethernet-netaddress-t.md)&gt;

**Since:** 26.1.0

<!--Device-IpInfo-ipAddresses: Array<NetAddress>--><!--Device-IpInfo-ipAddresses: Array<NetAddress>-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet

## leaseDuration

```TypeScript
leaseDuration: number
```

DHCP lease period, in seconds. 0 indicates static mode or no lease period is obtained; -1 indicates an infinite lease period.

**Type:** number

**Since:** 26.1.0

<!--Device-IpInfo-leaseDuration: int--><!--Device-IpInfo-leaseDuration: int-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet

## mode

```TypeScript
mode: IPSetMode
```

Connection configuration mode.

**Type:** [IPSetMode](arkts-network-ethernet-ipsetmode-e.md)

**Since:** 26.1.0

<!--Device-IpInfo-mode: IPSetMode--><!--Device-IpInfo-mode: IPSetMode-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet

## netMask

```TypeScript
netMask: Array<NetAddress>
```

Subnet mask list.

**Type:** Array&lt;[NetAddress](arkts-network-ethernet-netaddress-t.md)&gt;

**Since:** 26.1.0

<!--Device-IpInfo-netMask: Array<NetAddress>--><!--Device-IpInfo-netMask: Array<NetAddress>-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet
