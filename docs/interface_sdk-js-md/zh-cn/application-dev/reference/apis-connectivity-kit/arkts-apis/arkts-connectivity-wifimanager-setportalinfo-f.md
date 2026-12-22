# setPortalInfo

## 导入模块

```TypeScript
import { wifiManager } from '@kit.ConnectivityKit';
```

## setPortalInfo

```TypeScript
function setPortalInfo(apInfo: string, portalState: number): void
```

设置的Portal热点状态。本接口用于上报公共Wi-Fi网络（如酒店、机场等需要认证的网络）的认证状态。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.SET_WIFI_INFO](../../../security/AccessToken/permissions-for-all.md#ohospermissionset_wifi_info)

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-wifiManager-function setPortalInfo(apInfo: string, portalState: int): void--><!--Device-wifiManager-function setPortalInfo(apInfo: string, portalState: int): void-End-->

**系统能力：** SystemCapability.Communication.WiFi.STA

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| apInfo | string | 是 | Wi-Fi热点信息。 |
| portalState | number | 是 | 要设置的Portal状态。取值必须为大于等于 0 的整数，取值说明：0：认证开始。1：认证成功。2：服务端拒绝。3：认证超时。4：认证参数无效。9：其他原因失败。如果取值无效，则抛出错误码 2501007。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [2501007](../errorcode-wifi.md#2501007-参数校验失败) | Parameter validation failed. |
| [2501008](../errorcode-wifi.md#2501008-应用未在前台运行) | The app is not running in the foreground. |
