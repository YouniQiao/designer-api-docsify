# InterfaceConfiguration（系统接口）

```TypeScript
export interface InterfaceConfiguration
```

以太网连接配置网络信息。

**起始版本：** 9

<!--Device-ethernet-export interface InterfaceConfiguration--><!--Device-ethernet-export interface InterfaceConfiguration-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { ethernet } from '@kit.NetworkKit';
```

## dnsServers

```TypeScript
dnsServers: string
```

DNS服务器地址。多个地址以英文逗号分隔。

**类型：** string

**起始版本：** 9

<!--Device-InterfaceConfiguration-dnsServers: string--><!--Device-InterfaceConfiguration-dnsServers: string-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

**系统接口：** 此接口为系统接口。

## gateway

```TypeScript
gateway: string
```

网关。多个地址以英文逗号分隔。

**类型：** string

**起始版本：** 9

<!--Device-InterfaceConfiguration-gateway: string--><!--Device-InterfaceConfiguration-gateway: string-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

**系统接口：** 此接口为系统接口。

## httpProxy

```TypeScript
httpProxy?: HttpProxy
```

HTTP代理配置。未配置代理时不返回该字段。

**类型：** [HttpProxy](arkts-network-ethernet-httpproxy-t.md)

**起始版本：** 10

<!--Device-InterfaceConfiguration-httpProxy?: HttpProxy--><!--Device-InterfaceConfiguration-httpProxy?: HttpProxy-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

**系统接口：** 此接口为系统接口。

## ipAddr

```TypeScript
ipAddr: string
```

静态IP地址。多个地址以英文逗号分隔。

**类型：** string

**起始版本：** 9

<!--Device-InterfaceConfiguration-ipAddr: string--><!--Device-InterfaceConfiguration-ipAddr: string-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

**系统接口：** 此接口为系统接口。

## mode

```TypeScript
mode: IPSetMode
```

以太网连接配置模式。

**类型：** [IPSetMode](arkts-network-ethernet-ipsetmode-e.md)

**起始版本：** 9

<!--Device-InterfaceConfiguration-mode: IPSetMode--><!--Device-InterfaceConfiguration-mode: IPSetMode-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

**系统接口：** 此接口为系统接口。

## modeIpv6

```TypeScript
modeIpv6?: IPSetMode
```

IPv6连接配置模式。未设置时继承mode字段的配置模式。

**类型：** [IPSetMode](arkts-network-ethernet-ipsetmode-e.md)

**起始版本：** 26.1.0

<!--Device-InterfaceConfiguration-modeIpv6?: IPSetMode--><!--Device-InterfaceConfiguration-modeIpv6?: IPSetMode-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

**系统接口：** 此接口为系统接口。

## netMask

```TypeScript
netMask: string
```

子网掩码（点分十进制）。多个地址以英文逗号分隔。

**类型：** string

**起始版本：** 9

<!--Device-InterfaceConfiguration-netMask: string--><!--Device-InterfaceConfiguration-netMask: string-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

**系统接口：** 此接口为系统接口。

## route

```TypeScript
route: string
```

静态路由。多个地址以英文逗号分隔。

**类型：** string

**起始版本：** 9

<!--Device-InterfaceConfiguration-route: string--><!--Device-InterfaceConfiguration-route: string-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

**系统接口：** 此接口为系统接口。
