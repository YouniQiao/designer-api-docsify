# InterfaceStateInfo

```TypeScript
export interface InterfaceStateInfo
```

Listens for status changes of an Ethernet NIC.

**Since:** 26.1.0

<!--Device-ethernet-export interface InterfaceStateInfo--><!--Device-ethernet-export interface InterfaceStateInfo-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet

## Modules to Import

```TypeScript
import { ethernet } from '@kit.NetworkKit';
```

## active

```TypeScript
active: boolean
```

Indicates whether the Ethernet card is activated. true: activated; false: deactivated. This field indicates only the link status. It does not indicate that an IP address has been configured for the network adapter.

**Type:** boolean

**Since:** 26.1.0

<!--Device-InterfaceStateInfo-active: boolean--><!--Device-InterfaceStateInfo-active: boolean-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet

## iface

```TypeScript
iface: string
```

Name of the Ethernet NIC.

**Type:** string

**Since:** 26.1.0

<!--Device-InterfaceStateInfo-iface: string--><!--Device-InterfaceStateInfo-iface: string-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet
