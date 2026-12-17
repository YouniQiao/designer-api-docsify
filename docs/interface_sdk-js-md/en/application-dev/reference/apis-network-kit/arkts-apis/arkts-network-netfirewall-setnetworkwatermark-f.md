# setNetworkWaterMark

## Modules to Import

```TypeScript
import { netFirewall } from '@kit.NetworkKit';
```

## setNetworkWaterMark

```TypeScript
function setNetworkWaterMark(mark: number): void
```

Set the network watermark carried in outgoing TCP packets.

Inject a watermark into the reserved TCP flags field so that all outgoing TCP packets of the local device carry a unique flag. The peer security server can identify the packet source based on the watermark.

> **Note:** 
> 
> 1. This interface is supported only by PC/2in1 products. When other products invoke this interface, error code 801 is reported.
> 2. After the watermark function is enabled, TCP traffic forwarded or shared(such as hotspot and USB sharing) by the device will also be marked with the network watermark of the device.
> 3. If this interface is not invoked, packets do not carry watermarks by default, which is equivalent to disabled.Setting mark to 0(watermark value 0) is different from the "not set" state. The packet reserved bit will inject watermark 0. If mark is set to 8, the watermark is disabled.
> 4. The setting of this interface takes effect immediately after it is restarted. If an interface is invoked multiple times, the last invocation overwrites the previous invocation.

**Required Permissions **:ohos.permission.MANAGE_NET_FIREWALL

**Since:** 26.1.0

**Required permissions:** [ohos.permission.MANAGE_NET_FIREWALL](../../../security/AccessToken/permissions-for-enterprise-apps.md#ohospermissionmanage_net_firewall)

**Model restriction:** This API can be used only in the stage model.

<!--Device-netFirewall-function setNetworkWaterMark(mark: int): void--><!--Device-netFirewall-function setNetworkWaterMark(mark: int): void-End-->

**System capability:** SystemCapability.Communication.NetManager.NetFirewall

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| mark | number | Yes | Network watermark. Value range: [0, 8]: <br>- [0, 7]: valid watermark value carried in TCP packets. <br>- 8: Disable the watermark. <br>-Other values: The error code 2100001 is returned. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [2100001](../errorcode-net-connection.md#2100001-invalid-parameter-value) | Invalid parameter value. |
| [2100002](../errorcode-net-connection.md#2100002-service-connection-failure) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-system-internal-error) | System internal error. |
