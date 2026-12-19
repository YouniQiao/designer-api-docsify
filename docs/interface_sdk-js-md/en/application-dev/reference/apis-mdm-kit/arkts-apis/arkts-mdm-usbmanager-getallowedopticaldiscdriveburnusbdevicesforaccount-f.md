# getAllowedOpticalDiscDriveBurnUsbDevicesForAccount

## Modules to Import

```TypeScript
import { usbManager } from '@kit.MDMKit';
```

## getAllowedOpticalDiscDriveBurnUsbDevicesForAccount

```TypeScript
function getAllowedOpticalDiscDriveBurnUsbDevicesForAccount(accountId: number, policyType?: common.QueryPolicy): Promise<Array<UsbDevice>>
```

This interface is used to obtain the list of available external USB CD-ROM recording devices for a specified user.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ENTERPRISE_MANAGE_USB](../../../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_manage_usb)

**Model restriction:** This API can be used only in the stage model.

<!--Device-usbManager-function getAllowedOpticalDiscDriveBurnUsbDevicesForAccount(accountId: number, policyType?: common.QueryPolicy): Promise<Array<UsbDevice>>--><!--Device-usbManager-function getAllowedOpticalDiscDriveBurnUsbDevicesForAccount(accountId: number, policyType?: common.QueryPolicy): Promise<Array<UsbDevice>>-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| accountId | number | Yes | User ID. The value is greater than or equal to 0. |
| policyType | [common.QueryPolicy](arkts-mdm-common-querypolicy-e.md) | No | Specifies the query policy. The default value is common.QueryPolicy.SELF, indicating that the policy set by the current device management application is queried. When common.QueryPolicy.ALL is transferred, the policy set on the current device can be queried. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;Array&lt;[UsbDevice](arkts-mdm-usbmanager-usbdevice-i.md)&gt;&gt; | Promise object that returns an array of allowed USB devices. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200006](../errorcode-enterpriseDeviceManager.md#9200006-invalid-user-id) | The specified account ID is invalid. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
