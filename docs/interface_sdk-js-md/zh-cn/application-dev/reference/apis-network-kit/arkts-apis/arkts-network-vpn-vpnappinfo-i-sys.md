# VpnAppInfo（系统接口）

```TypeScript
export interface VpnAppInfo
```

已获得VPN授权的应用信息。

**起始版本：** 26.1.0

<!--Device-vpn-export interface VpnAppInfo--><!--Device-vpn-export interface VpnAppInfo-End-->

**系统能力：** SystemCapability.Communication.NetManager.Vpn

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { vpn } from '@kit.NetworkKit';
```

## bundleName

```TypeScript
bundleName: string
```

VPN应用的包名。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-VpnAppInfo-bundleName: string--><!--Device-VpnAppInfo-bundleName: string-End-->

**系统能力：** SystemCapability.Communication.NetManager.Vpn

**系统接口：** 此接口为系统接口。

## isConnected

```TypeScript
isConnected: boolean
```

VPN应用是否已连接。true表示该应用至少有一条已建立的VPN连接，false表示该应用没有已建立的VPN连接。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-VpnAppInfo-isConnected: boolean--><!--Device-VpnAppInfo-isConnected: boolean-End-->

**系统能力：** SystemCapability.Communication.NetManager.Vpn

**系统接口：** 此接口为系统接口。
