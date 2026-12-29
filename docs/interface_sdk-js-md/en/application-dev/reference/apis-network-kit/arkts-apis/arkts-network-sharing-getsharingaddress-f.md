# getSharingAddress

## Modules to Import

```TypeScript
import { sharing } from '@kit.NetworkKit';
```

## getSharingAddress

```TypeScript
function getSharingAddress(type: SharingIfaceType): Promise<Array<NetAddress>>
```

Obtains the shared IP address of a specified network sharing type. Use Promise asynchronous callback.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.GET_NETWORK_INFO](../../../security/AccessToken/permissions-for-all.md#ohospermissionget_network_info)

**Model restriction:** This API can be used only in the stage model.

<!--Device-sharing-function getSharingAddress(type: SharingIfaceType): Promise<Array<NetAddress>>--><!--Device-sharing-function getSharingAddress(type: SharingIfaceType): Promise<Array<NetAddress>>-End-->

**System capability:** SystemCapability.Communication.NetManager.NetSharing

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | [SharingIfaceType](arkts-network-sharing-sharingifacetype-e.md) | Yes | Network sharing status. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;Array&lt;[NetAddress](arkts-network-sharing-netaddress-t.md)&gt;&gt; | Promise object that returns ${Array<NetAddress>}. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [2200001](../errorcode-net-ethernet.md#2200001-invalid-parameter-value) | Invalid parameter value. |
| [2200002](../errorcode-net-ethernet.md#2200002-service-connection-failure) | Operation failed. Cannot connect to service. |
| [2200003](../errorcode-net-ethernet.md#2200003-system-internal-error) | System internal error. |
