# @ohos.bluetooth.hid(Bluetooth HID Module)

The **hid** module provides Bluetooth capabilities based on Bluetooth Classic's [Human Interface Device Profile (HID)](../../../connectivity/bluetooth/terminology.md#hid), such as obtaining the Bluetooth connection status.

When the local device is registered as an HID device, you can use the APIs provided by [HidDeviceProfile](arkts-connectivity-hid-hiddeviceprofile-i.md). The local device can connect to and interact with only classic Bluetooth devices.

**Since:** 10

<!--Device-unnamed-declare namespace hid--><!--Device-unnamed-declare namespace hid-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { hid } from '@kit.ConnectivityKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [createHidDeviceProfile](arkts-connectivity-hid-createhiddeviceprofile-f.md#createhiddeviceprofile-1) | Creates a Bluetooth [HID device](../../../connectivity/bluetooth/terminology.md#hid-device) instance. Through this instance, you can use the local device as the HID device and implement functions such as obtaining the Bluetooth HID connection status. |
| [createHidHostProfile](arkts-connectivity-hid-createhidhostprofile-f.md#createhidhostprofile-1) | Creates a Bluetooth [HID host](../../../connectivity/bluetooth/terminology.md#hid-host) instance. Through this instance, you can use the local device as the HID host and implement functions such as obtaining the Bluetooth HID connection status. |

### Interfaces

| Name | Description |
| --- | --- |
| [GetReportData](arkts-connectivity-hid-getreportdata-i.md) | Describes the events for sending [GET_REPORT](../../../connectivity/bluetooth/terminology.md#hid) transmission requests by an HID host to an HID device. |
| [HidDeviceProfile](arkts-connectivity-hid-hiddeviceprofile-i.md) | Represents the [HID Device](../../../connectivity/bluetooth/terminology.md#hid-device) role in Bluetooth HID communication. |
| [HidDeviceQos](arkts-connectivity-hid-hiddeviceqos-i.md) | Describes the QoS parameters of an HID device. This API defines the traffic control, delay guarantee, and reliability policy of an HID data transmission channel, optimizing Bluetooth transmission performance and ensuring real-time responsiveness of the device. |
| [HidDeviceSdp](arkts-connectivity-hid-hiddevicesdp-i.md) | Describes the service registration configuration of an HID device in the service discovery protocol ([SDP](../../../connectivity/bluetooth/terminology.md#sdp)). This API defines the identity, capability description, and protocol characteristics of an HID device, which are key parameters for an HID host to discover, identify, and connect an HID device. |
| [InterruptData](arkts-connectivity-hid-interruptdata-i.md) | Describes the interrupt data received from an HID host. |
| [ProtocolData](arkts-connectivity-hid-protocoldata-i.md) | Describes the communication protocol data received from an HID host. |
| [SetReportData](arkts-connectivity-hid-setreportdata-i.md) | Describes the events for sending [SET_REPORT](../../../connectivity/bluetooth/terminology.md#hid) transmission requests by an HID host to an HID device. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [HidHostProfile](arkts-connectivity-hid-hidhostprofile-i-sys.md) | The **HidHostProfile** class provides functions such as connecting to and disconnecting from Bluetooth HID devices. It is applicable to scenarios where the system app manages Bluetooth HID devices. Before using the **HidHostProfile** APIs, you need to create an instance of this class by using [createHidHostProfile()](arkts-connectivity-hid-createhidhostprofile-f.md). |
<!--DelEnd-->

### Types

| Name | Description |
| --- | --- |
| [BaseProfile](arkts-connectivity-hid-baseprofile-t.md) | Defines the **BaseProfile** API, which provides common capabilities such as subscription to connection status and connection status obtaining. |
| [BluetoothAddress](arkts-connectivity-hid-bluetoothaddress-t.md) | Defines the address information of a Bluetooth device, including the address and address type. |

### Enums

| Name | Description |
| --- | --- |
| [ErrorReason](arkts-connectivity-hid-errorreason-e.md) | Enumerates error causes. |
| [ProtocolType](arkts-connectivity-hid-protocoltype-e.md) | Enumerates the protocol types for communication between an HID device and an HID host. |
| [ReportType](arkts-connectivity-hid-reporttype-e.md) | Enumerates report types. |
| [ServiceType](arkts-connectivity-hid-servicetype-e.md) | Enumerates the service types of the connection between an HID host and an HID device. |
| [Subclass](arkts-connectivity-hid-subclass-e.md) | Enumerates HID device types. |
