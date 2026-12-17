# HandsFreeHfProfile (System API)

```TypeScript
interface HandsFreeHfProfile extends BaseProfile
```

Represents the [HF](../../../connectivity/bluetooth/terminology.md#hf) role in Bluetooth call audio.

<br>- This class is inherited from [BaseProfile](arkts-connectivity-baseprofile-baseprofile-i.md). Therefore, you can use the APIs in its parent class. <br>- Before using the APIs of this class, you need to construct an instance of this class by calling [createHfpHfProfile](arkts-connectivity-hfp-createhfphfprofile-f.md). <br>- The counterpart of the HF role is the [HFP AG](../../../connectivity/bluetooth/terminology.md#hfp-ag) role.

**Inheritance/Implementation:** HandsFreeHfProfile extends [BaseProfile](arkts-connectivity-hfp-baseprofile-t.md)

**Since:** 26.0.0

<!--Device-hfp-interface HandsFreeHfProfile extends BaseProfile--><!--Device-hfp-interface HandsFreeHfProfile extends BaseProfile-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { hfp } from '@kit.ConnectivityKit';
```

## connect

```TypeScript
connect(deviceId: string): void
```

Connects to the HFP service of a device. For example, this API is used when you need to proactively connect Bluetooth earphones or an in-vehicle device to a phone for a hands-free call.

You need to register the callback using the [BaseProfile.on('connectionStateChange')](arkts-connectivity-baseprofile-baseprofile-i.md#onconnectionstatechange) API to detect the connection status change of the HFP profile of the device.

**Since:** 26.0.0

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HandsFreeHfProfile-connect(deviceId: string): void--><!--Device-HandsFreeHfProfile-connect(deviceId: string): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| deviceId | string | Yes | MAC address of the remote device, for example, "XX:XX:XX:XX:XX:XX". |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900003 | Bluetooth disabled. |
| 2900004 | Profile not supported. |
| 2900099 | Internal system error. For example, IPC error. |

<!--Del-->
**Examples**

```TypeScript
try {
    let hf = hfp.createHfpHfProfile();
    hf.connect('XX:XX:XX:XX:XX:XX');
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

<!--DelEnd-->

## disconnect

```TypeScript
disconnect(deviceId: string): void
```

Disconnects the HFP connection of a device.

You need to register the callback using the [BaseProfile.on('connectionStateChange')](arkts-connectivity-baseprofile-baseprofile-i.md#onconnectionstatechange) API to detect the connection status change of the HFP profile of the device.

**Since:** 26.0.0

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HandsFreeHfProfile-disconnect(deviceId: string): void--><!--Device-HandsFreeHfProfile-disconnect(deviceId: string): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| deviceId | string | Yes | MAC address of the remote device, for example, "XX:XX:XX:XX:XX:XX". |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900003 | Bluetooth disabled. |
| 2900004 | Profile not supported. |
| 2900099 | Internal system error. For example, IPC error. |

<!--Del-->
**Examples**

```TypeScript
try {
    let hf = hfp.createHfpHfProfile();
    hf.disconnect('XX:XX:XX:XX:XX:XX');
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

<!--DelEnd-->
