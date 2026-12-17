# onP2pServiceDiscovery

## Modules to Import

```TypeScript
import { wifiManager } from '@kit.ConnectivityKit';
```

## onP2pServiceDiscovery

```TypeScript
function onP2pServiceDiscovery(callback: Callback<P2pServiceDiscoveryInfo>): void
```

Subscribes to generic service response events from peer devices.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.GET_WIFI_INFO](../../../security/AccessToken/permissions-for-all.md#ohospermissionget_wifi_info)

**Model restriction:** This API can be used only in the stage model.

<!--Device-wifiManager-function onP2pServiceDiscovery(callback: Callback<P2pServiceDiscoveryInfo>): void--><!--Device-wifiManager-function onP2pServiceDiscovery(callback: Callback<P2pServiceDiscoveryInfo>): void-End-->

**System capability:** SystemCapability.Communication.WiFi.P2P

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[P2pServiceDiscoveryInfo](arkts-connectivity-wifimanager-p2pservicediscoveryinfo-t.md)&gt; | Yes | Callback invoked when a service discovery response is received from a peer device. If the application has the ohos.permission.GET_WIFI_PEERS_MAC permission, deviceAddress of WifiP2pDevice in the callback is the real device address. Otherwise, it is replaced with 00:00:00:00:00:00. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. |
| [2801000](../errorcode-wifi.md#2801000-p2p-module-error) | Operation failed. |
