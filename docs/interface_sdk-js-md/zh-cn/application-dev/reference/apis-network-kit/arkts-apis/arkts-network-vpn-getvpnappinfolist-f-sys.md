# getVpnAppInfoList（系统接口）

## 导入模块

```TypeScript
import { vpn } from '@kit.NetworkKit';
```

## getVpnAppInfoList

```TypeScript
function getVpnAppInfoList(): Promise<Array<VpnAppInfo>>
```

获取全部已授权的VPN信息。使用Promise异步返回结果。查询范围为调用此接口的应用进程所属的设备本地用户。结果包含已连接和未连接的授权VPN应用，按应用包名去重。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.MANAGE_VPN](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_vpn)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-vpn-function getVpnAppInfoList(): Promise<Array<VpnAppInfo>>--><!--Device-vpn-function getVpnAppInfoList(): Promise<Array<VpnAppInfo>>-End-->

**系统能力：** SystemCapability.Communication.NetManager.Vpn

**系统接口：** 此接口为系统接口。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;Array&lt;[VpnAppInfo](arkts-network-vpn-vpnappinfo-i-sys.md)&gt;&gt; | Promise对象，返回VPN应用信息列表。没有符合条件的应用时返回空数组。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [19900002](../errorcode-net-vpn.md#19900002-系统内部错误) | System internal error. |
