# addAllowedOpticalDiscDriveBurnUsbDevicesForAccount

## Modules to Import

```TypeScript
import { usbManager } from '@kit.MDMKit';
```

## addAllowedOpticalDiscDriveBurnUsbDevicesForAccount

```TypeScript
function addAllowedOpticalDiscDriveBurnUsbDevicesForAccount(usbDevices: Array<UsbDevice>, accountId: number): Promise<void>
```

This interface is used to add a list of available USB CD-ROM recording devices for a specified user. A maximum of 10000 records can be added at a time.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ENTERPRISE_MANAGE_USB](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_usb)

**Model restriction:** This API can be used only in the stage model.

<!--Device-usbManager-function addAllowedOpticalDiscDriveBurnUsbDevicesForAccount(usbDevices: Array<UsbDevice>, accountId: number): Promise<void>--><!--Device-usbManager-function addAllowedOpticalDiscDriveBurnUsbDevicesForAccount(usbDevices: Array<UsbDevice>, accountId: number): Promise<void>-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| usbDevices | Array&lt;[UsbDevice](arkts-mdm-usbmanager-usbdevice-i.md)&gt; | Yes | Array of external USB CD-ROM recording devices of a specified user to be added. The maximum length of the array is 10000 and cannot be empty. |
| accountId | number | Yes | User ID. The value is greater than or equal to 0. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise object. No result is returned. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200006](../errorcode-enterpriseDeviceManager.md#9200006-invalid-user-id) | The specified account ID is invalid. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-parameter-verification-failed) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
| [9200019](../errorcode-enterpriseDeviceManager.md#9200019-policy-list-exceeds-the-limit) | The policy list has exceeded the limit. |
