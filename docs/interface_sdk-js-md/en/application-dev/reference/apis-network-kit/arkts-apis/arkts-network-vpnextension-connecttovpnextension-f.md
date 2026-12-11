# connectToVpnExtension

## Modules to Import

```TypeScript
import { vpnExtension } from '@kit.NetworkKit';
```

## connectToVpnExtension

```TypeScript
function connectToVpnExtension(want: Want): Promise<VpnConnection>
```

Takes over a VPN extension ability of this application that is still running after the app's main process restarts. This API uses a promise to return the result.

> **NOTE:** 
> 
> To call this API, the extension must have been started with the `systemProxyKeepalive` parameter of
> [vpnExtension.startVpnExtensionAbility()]
> [startVpnExtensionAbility](arkts-network-vpnextension-startvpnextensionability-f.md#startvpnextensionability-2)
> set to `true`.
> <br>After the takeover succeeds, you can use the returned
> [VpnConnection](arkts-network-vpnextension-vpnconnection-i.md) instance to manage existing VPN
> connections, for example, calling [destroy()]
> [destroy](arkts-network-vpnextension-vpnconnection-i.md#destroy) to destroy a connection. The takeover
> itself does not create VPN connections.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-vpnExtension-function connectToVpnExtension(want: Want): Promise<VpnConnection>--><!--Device-vpnExtension-function connectToVpnExtension(want: Want): Promise<VpnConnection>-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| want | [Want](../../apis-ability-kit/arkts-apis/arkts-ability-app-ability-want-want-c.md) | Yes | Information identifying the VPN extension ability to take over. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[VpnConnection](arkts-network-vpnextension-vpnconnection-i.md)&gt; | Promise that returns a VpnConnection instance for managing existing VPN connections. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [2200002](../errorcode-net-ethernet.md#2200002-service-connection-failure) | Operation failed. Cannot connect to service. |
