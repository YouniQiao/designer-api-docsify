# VpnAppInfo (System API)

```TypeScript
export interface VpnAppInfo
```

Information about an authorized VPN app.

**Since:** 26.1.0

<!--Device-vpn-export interface VpnAppInfo--><!--Device-vpn-export interface VpnAppInfo-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { vpn } from '@kit.NetworkKit';
```

## bundleName

```TypeScript
bundleName: string
```

Bundle name of the VPN app.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-VpnAppInfo-bundleName: string--><!--Device-VpnAppInfo-bundleName: string-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

**System API:** This is a system API.

## isConnected

```TypeScript
isConnected: boolean
```

Whether the VPN app is connected. The value is true if the app has at least one established VPN connection and false if it has none.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-VpnAppInfo-isConnected: boolean--><!--Device-VpnAppInfo-isConnected: boolean-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

**System API:** This is a system API.
