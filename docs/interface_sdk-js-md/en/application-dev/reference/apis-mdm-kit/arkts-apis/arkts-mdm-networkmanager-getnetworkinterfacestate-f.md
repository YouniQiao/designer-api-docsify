# getNetworkInterfaceState

## Modules to Import

```TypeScript
import { networkManager } from '@kit.MDMKit';
```

## getNetworkInterfaceState

```TypeScript
function getNetworkInterfaceState(interfaceName: string): Promise<common.NetworkInterfaceState>
```

Obtains the network interface state. This API is suitable for enterprise network management scenarios, such as querying the current network interface status, auditing network connection states, and troubleshooting network issues. It helps enterprises understand device network connection status, facilitating centralized management of network resources.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ENTERPRISE_MANAGE_NETWORK](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_network)

**Model restriction:** This API can be used only in the stage model.

<!--Device-networkManager-function getNetworkInterfaceState(interfaceName: string): Promise<common.NetworkInterfaceState>--><!--Device-networkManager-function getNetworkInterfaceState(interfaceName: string): Promise<common.NetworkInterfaceState>-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| interfaceName | string | Yes | Network interface name. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[common.NetworkInterfaceState](arkts-mdm-common-networkinterfacestate-e.md)&gt; | Promise used to return the network interface state. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-parameter-verification-failed) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
| 9201080 | The network interface does not exist. |
