# HidDeviceProfile

```TypeScript
interface HidDeviceProfile extends BaseProfile
```

Represents the [HID Device](../../../connectivity/bluetooth/terminology.md#hid-device) role in Bluetooth HID communication.

<br>- This class is inherited from [BaseProfile](arkts-connectivity-baseprofile-baseprofile-i.md). Therefore, you can use the APIs in its parent class. <br>- Before using the APIs of this class, you need to construct an instance of the class by calling [createHidDeviceProfile](arkts-connectivity-hid-createhiddeviceprofile-f.md). <br>- You can use this instance to operate the device, for example, call [registerHidDevice](#registerhiddevice) to register an HID device and call [sendReport](#sendreport) to send a report. <br>- The role corresponding to this instance role is [HID host](../../../connectivity/bluetooth/terminology.md#hid-host).

**Inheritance/Implementation:** HidDeviceProfile extends [BaseProfile](arkts-connectivity-hid-baseprofile-t.md)

**Since:** 23

<!--Device-hid-interface HidDeviceProfile extends BaseProfile--><!--Device-hid-interface HidDeviceProfile extends BaseProfile-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { hid } from '@kit.ConnectivityKit';
```

## connect

```TypeScript
connect(deviceId: BluetoothAddress): void
```

Initiates a connection to a specified HID host.

<br>- Before calling this API, call [registerHidDevice](#registerhiddevice) to register the HID device. <br>- You can call [on('connectionStateChange')](arkts-connectivity-baseprofile-baseprofile-i.md#onconnectionstatechange) to subscribe to connection status change events. <br>- When the connection is no longer needed, call [disconnect](#disconnect) to disconnect. In addition, calling [unregisterHidDevice](#unregisterhiddevice) to unregister also disconnects the existing HID host connection.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-connect(deviceId: BluetoothAddress): void--><!--Device-HidDeviceProfile-connect(deviceId: BluetoothAddress): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| deviceId | [BluetoothAddress](arkts-connectivity-hid-bluetoothaddress-t.md) | Yes | Address information of the peer Bluetooth device to be connected. **rawAddressType** is not involved in the HID device and does not need to be set. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900003 | Bluetooth disabled. |
| 2900004 | Remote Device profile not supported. |
| 2900099 | Operation failed. |
| [2903052](../errorcode-bluetoothManager.md#2903052-hid-not-registered) | App not register. |

**Examples**

```TypeScript
import { common } from '@kit.ConnectivityKit';

let device: common.BluetoothAddress = {
    "address": "11:22:33:44:55:66",
    "addressType": common.BluetoothAddressType.REAL,
}
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.connect(device);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## disconnect

```TypeScript
disconnect(): void
```

Disconnects from the HID host and releases related resources.

<br>- After the call is successful, the capability registration status of the current HID device is not affected. The application is still in the registration status and can call [connect](#connect) again to connect to a new HID host.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-disconnect(): void--><!--Device-HidDeviceProfile-disconnect(): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900003 | Bluetooth disabled. |
| 2900099 | Operation failed. |
| [2903052](../errorcode-bluetoothManager.md#2903052-hid-not-registered) | App not register. |

**Examples**

```TypeScript
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.disconnect();
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## offGetReport

```TypeScript
offGetReport(callback?: Callback<GetReportData>): void
```

Unsubscribes from the events for sending [GET_REPORT](../../../connectivity/bluetooth/terminology.md#hid) transmission requests by an HID host to an HID device.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-offGetReport(callback?: Callback<GetReportData>): void--><!--Device-HidDeviceProfile-offGetReport(callback?: Callback<GetReportData>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[GetReportData](arkts-connectivity-hid-getreportdata-i.md)&gt; | No | Callback to unregister. If this parameter is specified, it must be the same as the callback in [onGetReport](#ongetreport). If this parameter is not specified, all callbacks corresponding to the event type are unsubscribed. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
function onReceiveEvent(callback: hid.GetReportData) {
    console.info(`type: ${callback.type}, id: ${callback.id}, bufferSize: ${callback.bufferSize}`);
}
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.onGetReport(onReceiveEvent);
    hidDevice.offGetReport(onReceiveEvent);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## offInterruptDataReceived

```TypeScript
offInterruptDataReceived(callback?: Callback<InterruptData>): void
```

Unsubscribes from the events where an HID host sends data through the interrupt transfer channel.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-offInterruptDataReceived(callback?: Callback<InterruptData>): void--><!--Device-HidDeviceProfile-offInterruptDataReceived(callback?: Callback<InterruptData>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[InterruptData](arkts-connectivity-hid-interruptdata-i.md)&gt; | No | Callback to unregister. If this parameter is specified, it must be the same as the callback in [onInterruptDataReceived](#oninterruptdatareceived). If this parameter is not specified, all callbacks corresponding to the event type are unsubscribed. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
function onReceiveEvent(callback: hid.InterruptData) {
    console.info(`id: ${callback.id}, dataSize: ${callback.data.length}`);
}
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.onInterruptDataReceived(onReceiveEvent);
    hidDevice.offInterruptDataReceived(onReceiveEvent);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## offSetProtocol

```TypeScript
offSetProtocol(callback?: Callback<ProtocolData>): void
```

Unsubscribes from the events for sending [SET_PROTOCOL](../../../connectivity/bluetooth/terminology.md#hid) requests by an HID host to an HID device.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-offSetProtocol(callback?: Callback<ProtocolData>): void--><!--Device-HidDeviceProfile-offSetProtocol(callback?: Callback<ProtocolData>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[ProtocolData](arkts-connectivity-hid-protocoldata-i.md)&gt; | No | Callback to unregister. If this parameter is specified, it must be the same as the callback in [onSetProtocol](#onsetprotocol). If this parameter is not specified, all callbacks corresponding to the event type are unsubscribed. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
function onReceiveEvent(callback: hid.ProtocolData) {
    console.info(`protocol: ${callback.protocol}`);
}
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.onSetProtocol(onReceiveEvent);
    hidDevice.offSetProtocol(onReceiveEvent);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## offSetReport

```TypeScript
offSetReport(callback?: Callback<SetReportData>): void
```

Unsubscribes from the events for sending [SET_REPORT](../../../connectivity/bluetooth/terminology.md#hid) transmission requests by an HID host to an HID device.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-offSetReport(callback?: Callback<SetReportData>): void--><!--Device-HidDeviceProfile-offSetReport(callback?: Callback<SetReportData>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[SetReportData](arkts-connectivity-hid-setreportdata-i.md)&gt; | No | Callback to unregister. If this parameter is specified, it must be the same as the callback in [onSetReport](#onsetreport). If this parameter is not specified, all callbacks corresponding to the event type are unsubscribed. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
function onReceiveEvent(callback: hid.SetReportData) {
    console.info(`type: ${callback.type}, id: ${callback.id}, dataSize: ${callback.data.length}`);
}
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.onSetReport(onReceiveEvent);
    hidDevice.offSetReport(onReceiveEvent);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## offVirtualCableUnplug

```TypeScript
offVirtualCableUnplug(callback?: Callback<void>): void
```

Unsubscribes from the events where an HID host disconnects the virtual link from an HID device.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-offVirtualCableUnplug(callback?: Callback<void>): void--><!--Device-HidDeviceProfile-offVirtualCableUnplug(callback?: Callback<void>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;void&gt; | No | Callback to unregister. If this parameter is specified, it must be the same as the callback in [onVirtualCableUnplug](#onvirtualcableunplug). If this parameter is not specified, all callbacks corresponding to the event type are unsubscribed. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
function onReceiveEvent() {
    console.info(`onVirtualCableUnplug`);
}
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.onVirtualCableUnplug(onReceiveEvent);
    hidDevice.offVirtualCableUnplug(onReceiveEvent);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## onGetReport

```TypeScript
onGetReport(callback: Callback<GetReportData>): void
```

Subscribes to the events for sending [GET_REPORT](../../../connectivity/bluetooth/terminology.md#hid) transmission requests by an HID host to an HID device. This API uses an asynchronous callback to return the result. After receiving the callback, you can call the [replyReport](#replyreport) API to reply. When the received data does not meet the expectation, you can call the [reportError](#reporterror) API to reply.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-onGetReport(callback: Callback<GetReportData>): void--><!--Device-HidDeviceProfile-onGetReport(callback: Callback<GetReportData>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[GetReportData](arkts-connectivity-hid-getreportdata-i.md)&gt; | Yes | Callback used to return the received report data. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
function onReceiveEvent(callback: hid.GetReportData) {
    console.info(`type: ${callback.type}, id: ${callback.id}, bufferSize: ${callback.bufferSize}`);
}
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.onGetReport(onReceiveEvent);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## onInterruptDataReceived

```TypeScript
onInterruptDataReceived(callback: Callback<InterruptData>): void
```

Subscribes to the events where an HID host sends data through the interrupt transfer channel. This API uses an asynchronous callback to return the result. After receiving the interrupt data, the app can parse and process the data based on the report ID. For example, the app can process the output report (such as the keyboard LED status) delivered by the host.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-onInterruptDataReceived(callback: Callback<InterruptData>): void--><!--Device-HidDeviceProfile-onInterruptDataReceived(callback: Callback<InterruptData>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[InterruptData](arkts-connectivity-hid-interruptdata-i.md)&gt; | Yes | Callback used to return the received interrupt data. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
function onReceiveEvent(callback: hid.InterruptData) {
    console.info(`id: ${callback.id}, dataSize: ${callback.data.length}`);
}
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.onInterruptDataReceived(onReceiveEvent);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## onSetProtocol

```TypeScript
onSetProtocol(callback: Callback<ProtocolData>): void
```

Subscribes to the events for sending [SET_PROTOCOL](../../../connectivity/bluetooth/terminology.md#hid) requests by an HID host to an HID device. This API uses an asynchronous callback to return the result.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-onSetProtocol(callback: Callback<ProtocolData>): void--><!--Device-HidDeviceProfile-onSetProtocol(callback: Callback<ProtocolData>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[ProtocolData](arkts-connectivity-hid-protocoldata-i.md)&gt; | Yes | Callback used to return the received protocol data. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
function onReceiveEvent(callback: hid.ProtocolData) {
    console.info(`protocol: ${callback.protocol}`);
}
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.onSetProtocol(onReceiveEvent);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## onSetReport

```TypeScript
onSetReport(callback: Callback<SetReportData>): void
```

Subscribes to the events for sending [SET_REPORT](../../../connectivity/bluetooth/terminology.md#hid) transmission requests by an HID host to an HID device. This API uses an asynchronous callback to return the result. When the received data does not meet the expectation, you can call the [reportError](#reporterror) API to reply.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-onSetReport(callback: Callback<SetReportData>): void--><!--Device-HidDeviceProfile-onSetReport(callback: Callback<SetReportData>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[SetReportData](arkts-connectivity-hid-setreportdata-i.md)&gt; | Yes | Callback used to return the received report data. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
function onReceiveEvent(callback: hid.SetReportData) {
    console.info(`type: ${callback.type}, id: ${callback.id}, dataSize: ${callback.data.length}`);
}
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.onSetReport(onReceiveEvent);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## onVirtualCableUnplug

```TypeScript
onVirtualCableUnplug(callback: Callback<void>): void
```

Subscribes to the events where an HID host disconnects the virtual link from an HID device. This API uses an asynchronous callback to return the result.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-onVirtualCableUnplug(callback: Callback<void>): void--><!--Device-HidDeviceProfile-onVirtualCableUnplug(callback: Callback<void>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;void&gt; | Yes | Callback returned when the host disconnects the virtual link. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
function onReceiveEvent() {
    console.info(`onVirtualCableUnplug`);
}
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.onVirtualCableUnplug(onReceiveEvent);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## registerHidDevice

```TypeScript
registerHidDevice(sdp: HidDeviceSdp, inQos: HidDeviceQos, outQos: HidDeviceQos, callback: Callback<boolean>): void
```

Registers an HID device so that the application can communicate with an HID host (such as a computer or mobile phone). This API uses an asynchronous callback to return the result.

<br>- After calling this API to register the HID device successfully, the application can call the [connect](#connect) API to connect to the HID host. <br>- Only one application can successfully register an HID device at a time. If the same application registers the HID device repeatedly, the registration will fail. After the registration is successful, other applications will also fail to register the HID device. <br>- When the application no longer needs the HID device, it needs to call the [unregisterHidDevice](#unregisterhiddevice) API to unregister the HID device. <br>- When this API is called, the application must be in the foreground. Otherwise, the registration will fail. <br>- After the registration is successful, if the application transitions to the background, the HID device will be automatically unregistered. The registration status change is reported to the upper-layer application through a callback.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-registerHidDevice(sdp: HidDeviceSdp, inQos: HidDeviceQos, outQos: HidDeviceQos, callback: Callback<boolean>): void--><!--Device-HidDeviceProfile-registerHidDevice(sdp: HidDeviceSdp, inQos: HidDeviceQos, outQos: HidDeviceQos, callback: Callback<boolean>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| sdp | [HidDeviceSdp](arkts-connectivity-hid-hiddevicesdp-i.md) | Yes | Service capability record of an HID device, which defines the device type, descriptor, and other information. |
| inQos | [HidDeviceQos](arkts-connectivity-hid-hiddeviceqos-i.md) | Yes | QoS configuration of the input channel, which is used to define the data flow parameters from the peer end to the local end. |
| outQos | [HidDeviceQos](arkts-connectivity-hid-hiddeviceqos-i.md) | Yes | QoS configuration of the output channel, which is used to define the data flow parameters from the local end to the peer end. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;boolean&gt; | Yes | Callback used to return the registration status. **true** is returned if the HID device is registered; **false** otherwise. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900003 | Bluetooth disabled. |
| 2900099 | Operation failed. |
| [2903050](../errorcode-bluetoothManager.md#2903050-hid-is-not-in-the-foreground) | Application is not in the foreground. |
| [2903051](../errorcode-bluetoothManager.md#2903051-hid-has-been-registered) | Any app has been registered. |

**Examples**

```TypeScript
let descriptors: Uint8Array = new Uint8Array([
    // Descriptor example, which must comply with the USB HID specifications.
    0x05, 0x01,        // The device category is the universal desktop control.
    0x09, 0x06,        // The specific device is a keyboard.
    0xA1, 0x01,        // The application set starts.
    
    // Key field definition.
    0x05, 0x07,        // Switch to the keyboard/key area.
    0x19, 0x00,        // Define the minimum key code as 0 (no key).
    0x29, 0x01,        // Define the maximum key code as 1 (only two values are supported).
    0x15, 0x00,        // Logical minimum value 0 (lower limit of the data range).
    0x25, 0x01,        // Logical maximum value 1 (upper limit of the data range).
    0x75, 0x08,        // Each field contains eight bits.
    0x95, 0x01,        // There is only one field.
    0x81, 0x00,        // Define the input field: data field. The value is the key array.
    
    // End the device definition.
    0xC0               // The application set ends.
]);
// Use the keyboard as an example.
let sdp: hid.HidDeviceSdp = {
    "name": "testName",
    "description": "testDescription",
    "provider": "testProvider",
    "subclass": hid.Subclass.SUBCLASS_KEYBOARD,
    "descriptors": descriptors,
};
let inqos: hid.HidDeviceQos = {
    "serviceType": hid.ServiceType.SERVICE_BEST_EFFORT,
    "tokenRate": 0,
    "tokenBucketSize": 0,
    "peakBandwidth": 0,
    "latency": -1,
    "delayVariation": -1,
};
let outqos: hid.HidDeviceQos = {};
function registerStateCallback(callback: boolean) {
    console.info(`state: ${callback}`);
}

try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.registerHidDevice(sdp, inqos, outqos, registerStateCallback)
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## replyReport

```TypeScript
replyReport(type: ReportType, id: number, reportData: Uint8Array): void
```

Replies to a specific request from a connected HID host.

<br>- Before calling this API, ensure that [registerHidDevice](#registerhiddevice) has been called to complete the registration and [connect](#connect) has been called to establish a connection with the HID host. <br>- You can call [onGetReport](#ongetreport) to subscribe to events for receiving requests from hosts.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-replyReport(type: ReportType, id: int, reportData: Uint8Array): void--><!--Device-HidDeviceProfile-replyReport(type: ReportType, id: int, reportData: Uint8Array): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | [ReportType](arkts-connectivity-hid-reporttype-e.md) | Yes | Report type, which must be the same as the type received in the [onGetReport](#ongetreport) callback. |
| id | number | Yes | Report ID defined in the descriptor provided by [HidDeviceSdp](arkts-connectivity-hid-hiddevicesdp-i.md) during HID device registration, which is used to identify the report type. For a simple device without an ID, this parameter must be set to **0**. For a device that defines multiple report IDs, the corresponding ID value must be passed, which must be the same as the value defined in the descriptor. |
| reportData | Uint8Array | Yes | Report data. The content length and parsing mode must strictly match the format defined for the report ID in the descriptor. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900003 | Bluetooth disabled. |
| 2900099 | Operation failed. |
| [2903052](../errorcode-bluetoothManager.md#2903052-hid-not-registered) | App not register. |
| [2903053](../errorcode-bluetoothManager.md#2903053-hid-not-connected) | Device not connected. |

**Examples**

```TypeScript
let type = hid.ReportType.REPORT_TYPE_INPUT;
let id: number = 0;
let reportData: Uint8Array = new Uint8Array([0x00, 0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77]);
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.replyReport(type, id, reportData);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## reportError

```TypeScript
reportError(error: ErrorReason): void
```

Reports errors of a specific type to a connected HID host. This API is usually used to report an error when the data received from the [onGetReport](#ongetreport) or [onSetReport](#onsetreport) callback does not meet the expectation.

<br>- Before calling this API, ensure that [registerHidDevice](#registerhiddevice) has been called to complete the registration and [connect](#connect) has been called to establish a connection with the HID host.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-reportError(error: ErrorReason): void--><!--Device-HidDeviceProfile-reportError(error: ErrorReason): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| error | [ErrorReason](arkts-connectivity-hid-errorreason-e.md) | Yes | Type of the error to be reported to the HID host. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900003 | Bluetooth disabled. |
| 2900099 | Operation failed. |
| [2903052](../errorcode-bluetoothManager.md#2903052-hid-not-registered) | App not register. |
| [2903053](../errorcode-bluetoothManager.md#2903053-hid-not-connected) | Device not connected. |

**Examples**

```TypeScript
let error = hid.ErrorReason.RSP_SUCCESS;
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.reportError(error);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## sendReport

```TypeScript
sendReport(id: number, reportData: Uint8Array): void
```

Sends report data to a connected HID host.

<br>- Before calling this API, ensure that [registerHidDevice](#registerhiddevice) has been called to complete the registration and [connect](#connect) has been called to establish a connection with the HID host. <br>- The length and content of the report data must be the same as those defined by [HidDeviceSdp](arkts-connectivity-hid-hiddevicesdp-i.md) during HID device registration. Otherwise, the HID host cannot correctly parse the report data.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-sendReport(id: int, reportData: Uint8Array): void--><!--Device-HidDeviceProfile-sendReport(id: int, reportData: Uint8Array): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| id | number | Yes | Report ID defined in the descriptor provided by [HidDeviceSdp](arkts-connectivity-hid-hiddevicesdp-i.md) during HID device registration, which is used to identify the report type. For a simple device without an ID, this parameter must be set to **0**. For a device that defines multiple report IDs, the corresponding ID value must be passed, which must be the same as the value defined in the descriptor. |
| reportData | Uint8Array | Yes | Report data. The content length and parsing mode must strictly match the format defined for the report ID in the descriptor. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900003 | Bluetooth disabled. |
| 2900099 | Operation failed. |
| [2903052](../errorcode-bluetoothManager.md#2903052-hid-not-registered) | App not register. |
| [2903053](../errorcode-bluetoothManager.md#2903053-hid-not-connected) | Device not connected. |

**Examples**

```TypeScript
let reportData: Uint8Array = new Uint8Array([0x00, 0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77]);
let id: number = 0;
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.sendReport(id, reportData);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

## unregisterHidDevice

```TypeScript
unregisterHidDevice(): void
```

Unregisters an HID device and releases all related resources.

<br>- If the local end has established a connection with the HID host by calling [connect](#connect) before this API is called, the connection will be disconnected after this API is called.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceProfile-unregisterHidDevice(): void--><!--Device-HidDeviceProfile-unregisterHidDevice(): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900003 | Bluetooth disabled. |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
try {
    let hidDevice: hid.HidDeviceProfile = hid.createHidDeviceProfile();
    hidDevice.unregisterHidDevice();
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```
