# getAllowedOpticalDiscDriveBurnUsbDevicesForAccount

## 导入模块

```TypeScript
import { usbManager } from '@kit.MDMKit';
```

## getAllowedOpticalDiscDriveBurnUsbDevicesForAccount

```TypeScript
function getAllowedOpticalDiscDriveBurnUsbDevicesForAccount(accountId: number, policyType?: common.QueryPolicy): Promise<Array<UsbDevice>>
```

获取指定用户的外置USB光驱刻录设备可用名单。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ENTERPRISE_MANAGE_USB](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_usb)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-usbManager-function getAllowedOpticalDiscDriveBurnUsbDevicesForAccount(accountId: number, policyType?: common.QueryPolicy): Promise<Array<UsbDevice>>--><!--Device-usbManager-function getAllowedOpticalDiscDriveBurnUsbDevicesForAccount(accountId: number, policyType?: common.QueryPolicy): Promise<Array<UsbDevice>>-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| accountId | number | 是 | 用户ID，取值范围：大于等于0。 |
| policyType | [common.QueryPolicy](arkts-mdm-common-querypolicy-e.md) | 否 | 查询策略。通过policyType指定查询策略，默认值为common.QueryPolicy.SELF，表示查询当前设备管理应用设置的策略；传入common.QueryPolicy.ALL时，可查询当前设备设置的策略。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;Array&lt;[UsbDevice](arkts-mdm-usbmanager-usbdevice-i.md)&gt;&gt; | Promise对象，返回允许的USB设备数组。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) | The administrator application does not have permission to manage the device. |
| [9200006](../errorcode-enterpriseDeviceManager.md#9200006-指定的用户id非法) | The specified account ID is invalid. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
