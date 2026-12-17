# getVpnAppInfoList (System API)

## Modules to Import

```TypeScript
import { vpn } from '@kit.NetworkKit';
```

## getVpnAppInfoList

```TypeScript
function getVpnAppInfoList(): Promise<Array<VpnAppInfo>>
```

Gets information about all authorized VPN apps. This API uses a promise to return the result. The query is scoped to the local device user that the calling app process belongs to. The result includes connected and disconnected authorized VPN apps, with one entry per bundle name.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.MANAGE_VPN](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_vpn)

**Model restriction:** This API can be used only in the stage model.

<!--Device-vpn-function getVpnAppInfoList(): Promise<Array<VpnAppInfo>>--><!--Device-vpn-function getVpnAppInfoList(): Promise<Array<VpnAppInfo>>-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

**System API:** This is a system API.

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;Array&lt;[VpnAppInfo](arkts-network-vpn-vpnappinfo-i-sys.md)&gt;&gt; | Promise used to return the list of VPN app information. The array is empty if no apps match. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [19900002](../errorcode-net-vpn.md#19900002-system-internal-error) | System internal error. |
