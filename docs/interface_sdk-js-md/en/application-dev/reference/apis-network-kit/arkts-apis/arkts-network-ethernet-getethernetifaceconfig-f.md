# getEthernetIfaceConfig

## Modules to Import

```TypeScript
import { ethernet } from '@kit.NetworkKit';
```

## getEthernetIfaceConfig

```TypeScript
function getEthernetIfaceConfig(iface: string): Promise<EthernetIfaceConfig>
```

Obtains the IP configuration of the specified Ethernet NIC. This API uses a promise to return the result.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.GET_NETWORK_INFO](../../../security/AccessToken/permissions-for-all.md#ohospermissionget_network_info)

**Model restriction:** This API can be used only in the stage model.

<!--Device-ethernet-function getEthernetIfaceConfig(iface: string): Promise<EthernetIfaceConfig>--><!--Device-ethernet-function getEthernetIfaceConfig(iface: string): Promise<EthernetIfaceConfig>-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| iface | string | Yes | Ethernet NIC name, for example, eth0. Returns 2201005 when a non-Ethernet NIC or name does not exist. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[EthernetIfaceConfig](arkts-network-ethernet-ethernetifaceconfig-i.md)&gt; | Promise used to return the interface configuration. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [2200001](../errorcode-net-ethernet.md#2200001-invalid-parameter-value) | Invalid parameter value. |
| [2200002](../errorcode-net-ethernet.md#2200002-service-connection-failure) | Failed to connect to the service. |
| [2200003](../errorcode-net-ethernet.md#2200003-system-internal-error) | System internal error. |
| [2201005](../errorcode-net-ethernet.md#2201005-device-information-not-exist) | Device information does not exist. |
