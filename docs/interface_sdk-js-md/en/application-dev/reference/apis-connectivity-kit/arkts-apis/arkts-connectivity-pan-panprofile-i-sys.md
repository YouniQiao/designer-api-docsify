# PanProfile (System API)

```TypeScript
interface PanProfile extends BaseProfile
```

Represents a Bluetooth PAN communication instance. It provides capabilities such as querying the PAN support status and network sharing status of the local device. This class is applicable to Bluetooth PAN sharing scenarios.

<br>- Before using any API of **PanProfile**, you need to create an instance of this class by using [createPanProfile](arkts-connectivity-pan-createpanprofile-f.md). <br>- This class is inherited from [BaseProfile](arkts-connectivity-baseprofile-baseprofile-i.md). Therefore, you can use the APIs in its parent class.

**Inheritance/Implementation:** PanProfile extends [BaseProfile](arkts-connectivity-pan-baseprofile-t.md)

**Since:** 10

<!--Device-pan-interface PanProfile extends BaseProfile--><!--Device-pan-interface PanProfile extends BaseProfile-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { pan } from '@kit.ConnectivityKit';
```

## connect

```TypeScript
connect(deviceId: string): void
```

Sends a PAN service connection request to a specified device when the local device acts as a PANU. Ensure that the peer device has enabled the network access point (NAP) capability. This method is applicable when the local device needs to connect to a remote NAP device through the Bluetooth PAN to access the network. For example, devices share an Internet connection via Bluetooth.

<br>- You can call [on('connectionStateChange')](arkts-connectivity-baseprofile-baseprofile-i.md#onconnectionstatechange) to subscribe to connection status change events. <br>- If the connection is no longer needed, call [disconnect](#disconnect) for disconnection.

**Since:** 26.0.0

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-PanProfile-connect(deviceId: string): void--><!--Device-PanProfile-connect(deviceId: string): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| deviceId | string | Yes | MAC address of the remote device. For example: "XX:XX:XX:XX:XX:XX". |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900003 | Bluetooth disabled. |
| 2900004 | Remote Device profile not supported. |
| 2900099 | Operation failed. |

<!--Del-->
**Examples**

```TypeScript
try {
    let panProfile: pan.PanProfile = pan.createPanProfile();
    panProfile.connect('XX:XX:XX:XX:XX:XX');
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

<!--DelEnd-->

## disconnect

```TypeScript
disconnect(deviceId: string): void
```

Disconnects from the PAN service of the currently connected device and releases related resources when the local device acts as a PANU. This method is applicable when you need to disconnect from the Bluetooth PAN when network services are no longer needed to be obtained through the Bluetooth PAN.

<br>- You can call [on('connectionStateChange')](arkts-connectivity-baseprofile-baseprofile-i.md#onconnectionstatechange) to subscribe to connection status change events and check whether the disconnection is successful.

**Since:** 10

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-PanProfile-disconnect(deviceId: string): void--><!--Device-PanProfile-disconnect(deviceId: string): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| deviceId | string | Yes | Address of the peer device, for example, "XX:XX:XX:XX:XX:XX". |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | [Sync] Parameter error. Possible causes: <br>1. Mandatory parameters are left unspecified; <br>2. Incorrect parameter types; <br>3. Parameter verification failed. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900003 | Bluetooth disabled. |
| 2900004 | Profile not supported. |
| 2900099 | Operation failed. |

<!--Del-->
**Examples**

```TypeScript
try {
    let panProfile: pan.PanProfile = pan.createPanProfile();
    panProfile.disconnect('XX:XX:XX:XX:XX:XX');
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
```

<!--DelEnd-->

## setTethering

```TypeScript
setTethering(enable: boolean): void
```

Sets the tethering status when the local device is used as the network access point (NAP).

<br>- When tethering is not enabled for the local device, the PAN service of the local device cannot be connected by using the peer device as the PANU. <br>- Before calling this API, you are advised to call [isTetheringOn](arkts-connectivity-pan-panprofile-i.md#istetheringon) to check the current tethering status. <br>- After tethering is enabled, you can subscribe to the [on('connectionStateChange')](arkts-connectivity-baseprofile-baseprofile-i.md#onconnectionstatechange) event to detect the connection of the peer device as the PANU.

**Since:** 10

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth) and [ohos.permission.MANAGE_BLUETOOTH](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-PanProfile-setTethering(enable: boolean): void--><!--Device-PanProfile-setTethering(enable: boolean): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| enable | boolean | Yes | Whether to enable network sharing. The value **true** means to enable network sharing, and **false** means the opposite. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900003 | Bluetooth disabled. |
| 2900004 | Profile not supported. |
| 2900099 | Operation failed. |

<!--Del-->
**Examples**

```TypeScript
try {
    let panProfile: pan.PanProfile = pan.createPanProfile();
    panProfile.setTethering(false);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
```

<!--DelEnd-->
