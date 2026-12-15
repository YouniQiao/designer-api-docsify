# InterfaceStateInfo

```TypeScript
export interface InterfaceStateInfo
```

监听以太网卡状态变化。

**起始版本：** 26.1.0

<!--Device-ethernet-export interface InterfaceStateInfo--><!--Device-ethernet-export interface InterfaceStateInfo-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

## 导入模块

```TypeScript
import { ethernet } from '@kit.NetworkKit';
```

## active

```TypeScript
active: boolean
```

以太网卡是否处于激活状态。true表示激活，false表示未激活。该字段仅反映链路状态，不代表网卡已配置IP地址。

**类型：** boolean

**起始版本：** 26.1.0

<!--Device-InterfaceStateInfo-active: boolean--><!--Device-InterfaceStateInfo-active: boolean-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

## iface

```TypeScript
iface: string
```

以太网卡名称。

**类型：** string

**起始版本：** 26.1.0

<!--Device-InterfaceStateInfo-iface: string--><!--Device-InterfaceStateInfo-iface: string-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet
