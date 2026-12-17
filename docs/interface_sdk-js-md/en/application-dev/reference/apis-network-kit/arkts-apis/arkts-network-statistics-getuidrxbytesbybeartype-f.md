# getUidRxBytesByBearType

## Modules to Import

```TypeScript
import { statistics } from '@kit.NetworkKit';
```

## getUidRxBytesByBearType

```TypeScript
function getUidRxBytesByBearType(uid: number): Promise<NetBytesByBearType>
```

Obtains, by network type, the total downlink traffic (in bytes) of a specified application, counted from the latest system startup to the time when this API is called. This API uses a promise to return the result.

> **NOTE:** 
> 
> - Currently, only the downlink traffic of cellular and Wi-Fi networks can be obtained.The returned object always contains the keys corresponding to the cellular and Wi-Fi network types, and the value is 0 when no traffic is generated on the corresponding network type.
> - The cellular traffic of multi-SIM devices is aggregated into the key corresponding to the cellular network.
> - The sum of the traffic of all network types may be different from the value returned by [getUidRxBytes()](arkts-network-statistics-getuidrxbytes-f.md), because the latter counts the traffic of all network types (such as Ethernet). Due to the difference in kernel statistics, a slight deviation may exist between the two values.
> - The ohos.permission.GET_NETWORK_STATS permission is required only when the value of uid is different from the UID of the caller. In other words, the permission is required only when querying the traffic of another application.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.GET_NETWORK_STATS](../../../security/AccessToken/restricted-permissions.md#ohospermissionget_network_stats)

**Model restriction:** This API can be used only in the stage model.

<!--Device-statistics-function getUidRxBytesByBearType(uid: int): Promise<NetBytesByBearType>--><!--Device-statistics-function getUidRxBytesByBearType(uid: int): Promise<NetBytesByBearType>-End-->

**System capability:** SystemCapability.Communication.NetManager.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| uid | number | Yes | UID of the application to query. The ohos.permission.GET_NETWORK_STATS permission is required for querying the traffic of another application. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[NetBytesByBearType](arkts-network-statistics-netbytesbybeartype-t.md)&gt; | Promise used to return the downlink traffic (in bytes) by network type. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call this API. |
| [2100002](../errorcode-net-connection.md#2100002-service-connection-failure) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-system-internal-error) | System internal error. |
