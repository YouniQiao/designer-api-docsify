# getRemoteDeviceSymbolName（系统接口）

## 导入模块

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## getRemoteDeviceSymbolName

```TypeScript
function getRemoteDeviceSymbolName(deviceId: string): string
```

获取对端蓝牙设备的图标符号名称。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-connection-function getRemoteDeviceSymbolName(deviceId: string): string--><!--Device-connection-function getRemoteDeviceSymbolName(deviceId: string): string-End-->

**系统能力：** SystemCapability.Communication.Bluetooth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| deviceId | string | 是 | 表示对端设备的MAC地址，由12个十六进制字符和5个冒号（:）组成，例如："11:22:33:AA:BB:FF"。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回对端设备图标的符号名称。若对端设备无图标符号名称信息，则返回空字符串。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [2900003](../errorcode-bluetoothManager.md#2900003-蓝牙开关关闭) | Bluetooth disabled. |
| [2900015](../errorcode-bluetoothManager.md#2900015-参数格式与规范不一致) | The parameter format is incorrect or the value is out of range. |
| [2900099](../errorcode-bluetoothManager.md#2900099-操作失败) | Operation failed. Possible causes: <br>1. The remote device is not found; <br>2. Internal system error, for example, IPC error. |
