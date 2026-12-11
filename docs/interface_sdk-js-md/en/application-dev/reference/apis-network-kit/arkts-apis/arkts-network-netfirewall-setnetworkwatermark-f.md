# setNetworkWaterMark

## Modules to Import

```TypeScript
import { netFirewall } from '@kit.NetworkKit';
```

## setNetworkWaterMark

```TypeScript
function setNetworkWaterMark(mark: number): void
```

Sets the network watermark for tcp communication.

**Since:** 26.1.0

**Required permissions:** ohos.permission.MANAGE_NET_FIREWALL

**Model restriction:** This API can be used only in the stage model.

<!--Device-netFirewall-function setNetworkWaterMark(mark: int): void--><!--Device-netFirewall-function setNetworkWaterMark(mark: int): void-End-->

**System capability:** SystemCapability.Communication.NetManager.NetFirewall

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| mark | number | Yes | Network water mark. <br>The value should be an integer. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [2100001](../errorcode-net-connection.md#2100001-invalid-parameter-value) | Invalid parameter value. |
| [2100002](../errorcode-net-connection.md#2100002-service-connection-failure) | Operation failed. Cannot connect to service. |
| [2100003](../errorcode-net-connection.md#2100003-system-internal-error) | System internal error. |
