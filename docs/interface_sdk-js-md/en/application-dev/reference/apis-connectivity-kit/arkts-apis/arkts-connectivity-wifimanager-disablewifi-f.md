# disableWifi

## Modules to Import

```TypeScript
import { wifiManager } from '@kit.ConnectivityKit';
```

## disableWifi

```TypeScript
function disableWifi(): void
```

Disable Wi-Fi.

**Since:** 20

**Required permissions:** [ohos.permission.SET_WIFI_INFO](../../../security/AccessToken/permissions-for-all.md#ohospermissionset_wifi_info) and ([ohos.permission.MANAGE_WIFI_CONNECTION](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_wifi_connection) or [ohos.permission.MANAGE_ENTERPRISE_WIFI_CONNECTION](../../../security/AccessToken/permissions-for-enterprise-apps.md#ohospermissionmanage_enterprise_wifi_connection))

<!--Device-wifiManager-function disableWifi(): void--><!--Device-wifiManager-function disableWifi(): void-End-->

**System capability:** SystemCapability.Communication.WiFi.STA

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. |
| [2501000](../errorcode-wifi.md#2501000-sta-internal-error) | Operation failed. |
| [2501004](../errorcode-wifi.md#2501004-failed-to-close-the-service) | Operation failed because the service is being opened. |

**Examples**

```TypeScript
import { wifiManager } from '@kit.ConnectivityKit';

  try {
    wifiManager.disableWifi();
  }catch(error){
    console.error(`disableWifi failed. ${error.message}`);
  }
```
