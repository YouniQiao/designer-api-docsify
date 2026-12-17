# setNetworkInterfaceState

## Modules to Import

```TypeScript
import { networkManager } from '@kit.MDMKit';
```

## setNetworkInterfaceState

```TypeScript
function setNetworkInterfaceState(interfaceName: string, interfaceState: common.NetworkInterfaceState): Promise<void>
```

Sets the network interface state. This API is suitable for enterprise network management scenarios, such as enabling or disabling specific network interfaces, implementing network access control, and optimizing network resource allocation. It helps enterprises centrally manage network connections and ensure that network access complies with enterprise security policies.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ENTERPRISE_MANAGE_NETWORK](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_network)

**Model restriction:** This API can be used only in the stage model.

<!--Device-networkManager-function setNetworkInterfaceState(interfaceName: string, interfaceState: common.NetworkInterfaceState): Promise<void>--><!--Device-networkManager-function setNetworkInterfaceState(interfaceName: string, interfaceState: common.NetworkInterfaceState): Promise<void>-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| interfaceName | string | Yes | Network interface name. |
| interfaceState | [common.NetworkInterfaceState](arkts-mdm-common-networkinterfacestate-e.md) | Yes | Network interface state to set. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-parameter-verification-failed) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
| 9201080 | The network interface does not exist. |
