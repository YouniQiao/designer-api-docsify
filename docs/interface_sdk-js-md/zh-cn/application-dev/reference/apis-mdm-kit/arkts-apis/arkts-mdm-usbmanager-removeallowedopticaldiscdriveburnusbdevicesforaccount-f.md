# removeAllowedOpticalDiscDriveBurnUsbDevicesForAccount

## 导入模块

```TypeScript
import { usbManager } from '@kit.MDMKit';
```

## removeAllowedOpticalDiscDriveBurnUsbDevicesForAccount

```TypeScript
function removeAllowedOpticalDiscDriveBurnUsbDevicesForAccount(usbDevices: Array<UsbDevice>, accountId: number): Promise<void>
```

为指定用户移除外置USB光驱刻录设备可用名单，单次最多移除10000条可用名单数据。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ENTERPRISE_MANAGE_USB](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_usb)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-usbManager-function removeAllowedOpticalDiscDriveBurnUsbDevicesForAccount(usbDevices: Array<UsbDevice>, accountId: number): Promise<void>--><!--Device-usbManager-function removeAllowedOpticalDiscDriveBurnUsbDevicesForAccount(usbDevices: Array<UsbDevice>, accountId: number): Promise<void>-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| usbDevices | Array&lt;[UsbDevice](arkts-mdm-usbmanager-usbdevice-i.md)&gt; | 是 | 待移除的指定用户的外置USB光驱刻录设备数组。数组长度上限为10000，且不能为空。 |
| accountId | number | 是 | 用户ID，取值范围：大于等于0。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) | The administrator application does not have permission to manage the device. |
| [9200006](../errorcode-enterpriseDeviceManager.md#9200006-指定的用户id非法) | The specified account ID is invalid. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-参数校验失败) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
| [9200019](../errorcode-enterpriseDeviceManager.md#9200019-策略列表超限) | The policy list has exceeded the limit. |
