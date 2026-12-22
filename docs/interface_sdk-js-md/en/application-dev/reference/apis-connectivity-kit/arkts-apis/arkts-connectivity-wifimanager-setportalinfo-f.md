# setPortalInfo

## Modules to Import

```TypeScript
import { wifiManager } from '@kit.ConnectivityKit';
```

## setPortalInfo

```TypeScript
function setPortalInfo(apInfo: string, portalState: number): void
```

Sets the Portal hotspot state. This API is used to report the authentication state of public Wi-Fi networks (such as networks in hotels and airports) that require authentication.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.SET_WIFI_INFO](../../../security/AccessToken/permissions-for-all.md#ohospermissionset_wifi_info)

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-wifiManager-function setPortalInfo(apInfo: string, portalState: int): void--><!--Device-wifiManager-function setPortalInfo(apInfo: string, portalState: int): void-End-->

**System capability:** SystemCapability.Communication.WiFi.STA

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| apInfo | string | Yes | Wi-Fi hotspot information. |
| portalState | number | Yes | Portal state to set. The value must be an integer greater than or equal to 0. Value description: 0: Authentication starts. 1: Authentication succeeds. 2: Rejected by the server. 3: Authentication times out. 4: Invalid authentication parameters. 9: Authentication fails for other reasons. If the value is invalid, error code 2501007 is thrown. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [2501007](../errorcode-wifi.md#2501007-parameter-verification-failed) | Parameter validation failed. |
| 2501008 | The app is not running in the foreground. |
