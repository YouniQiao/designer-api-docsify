# connectAllowedProfiles

## Modules to Import

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## connectAllowedProfiles

```TypeScript
function connectAllowedProfiles(deviceId: string, callback: AsyncCallback<void>): void
```

Connects to the profiles (including A2DP, HFP, HID, and PAN) supported by the peer device. The Bluetooth subsystem identifies the profile types supported by the peer device. This API uses an asynchronous callback to return the result.

<br>- For versions earlier than API version 26.0.0, call [connection.pairDevice](arkts-connectivity-connection-pairdevice-f.md) to initiate pairing first. This API can be called only once within 30 seconds after each pairing is initiated. <br>- Starting from API version 26.0.0, there is no time limit for calling this API for A2DP and HFP. You can call this API at any time after calling [connection.pairDevice](arkts-connectivity-connection-pairdevice-f.md) to initiate pairing. For HID, this API still needs to be called within 30 seconds after each pairing is initiated. <br>- Upon successful pairing, you are advised to call [getRemoteProfileUuids](arkts-connectivity-connection-getremoteprofileuuids-f.md) to query the profiles supported by the target device. This API is called only if the target device supports the profile required by the application. <br>- This API must be used together with [connection.disconnectAllowedProfiles](arkts-connectivity-connection-disconnectallowedprofiles-f.md). <br>- Starting from API version 21, this API can be used to perform profile connection using the actual MAC address of the peer device.

**Since:** 16

**Required permissions:** 
- API version 16 and later: [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)
- API versions 11 to 15: N/A

**Model restriction:** This API can be used only in the stage model.

<!--Device-connection-function connectAllowedProfiles(deviceId: string, callback: AsyncCallback<void>): void--><!--Device-connection-function connectAllowedProfiles(deviceId: string, callback: AsyncCallback<void>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| deviceId | string | Yes | MAC address of the peer device to connect, for example, "XX:XX:XX:XX:XX:XX". |
| callback | [AsyncCallback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-asynccallback-i.md)&lt;void&gt; | Yes | Callback used to return the result. If the connection is initiated successfully, **err** is **undefined**. Otherwise, **err** is an error object. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | [Sync] Parameter error. Possible causes: <br>1. Mandatory parameters are left unspecified; <br>2. Incorrect parameter types; <br>3. Parameter verification failed. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900003 | Bluetooth disabled. |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';
try {
  connection.connectAllowedProfiles('68:13:24:79:4C:8C', (err: BusinessError) => {
    if (err) {
      console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
      return;
    }
    console.info('connectAllowedProfiles');
  });
} catch (err) {
  console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```


## connectAllowedProfiles

```TypeScript
function connectAllowedProfiles(deviceId: string): Promise<void>
```

Connects to the profiles (including A2DP, HFP, HID, and PAN) supported by the peer device. The Bluetooth subsystem identifies the profile types supported by the peer device. This API uses a promise to return the result.

<br>- For versions earlier than API version 26.0.0, call [connection.pairDevice](arkts-connectivity-connection-pairdevice-f.md) to initiate pairing first. This API can be called only once within 30 seconds after each pairing is initiated. <br>- Starting from API version 26.0.0, there is no time limit for calling this API for A2DP and HFP. You can call this API at any time after calling [connection.pairDevice](arkts-connectivity-connection-pairdevice-f.md) to initiate pairing. For HID, this API still needs to be called within 30 seconds after each pairing is initiated. <br>- Upon successful pairing, you are advised to call [getRemoteProfileUuids](arkts-connectivity-connection-getremoteprofileuuids-f.md) to query the profiles supported by the target device. This API is called only if the target device supports the profile required by the application. <br>- This API must be used together with [connection.disconnectAllowedProfiles](arkts-connectivity-connection-disconnectallowedprofiles-f.md). <br>- Starting from API version 21, this API can be used to perform profile connection using the actual MAC address of the peer device.

**Since:** 16

**Required permissions:** 
- API version 16 and later: [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)
- API versions 11 to 15: N/A

**Model restriction:** This API can be used only in the stage model.

<!--Device-connection-function connectAllowedProfiles(deviceId: string): Promise<void>--><!--Device-connection-function connectAllowedProfiles(deviceId: string): Promise<void>-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| deviceId | string | Yes | MAC address of the peer device to connect, for example, "XX:XX:XX:XX:XX:XX". |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | [Sync] Parameter error. Possible causes: <br>1. Mandatory parameters are left unspecified; <br>2. Incorrect parameter types; <br>3. Parameter verification failed. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900003 | Bluetooth disabled. |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';
try {
  connection.connectAllowedProfiles('68:13:24:79:4C:8C').then(() => {
      console.info('connectAllowedProfiles');
    }, (err: BusinessError) => {
      console.error('connectAllowedProfiles:errCode' + err.code + ', errMessage: ' + err.message);
  });
} catch (err) {
  console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
