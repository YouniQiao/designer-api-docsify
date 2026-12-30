# @ohos.distributed.softbusBase(This module provides the capabilities for device perception and near-field cross-device data transmission.)

The **softbusBase** module provides APIs for device perception, including starting and stopping perception advertising, starting and stopping perception scanning, switching an advertiser to high frequency, and obtaining the list of discovered devices. With these APIs, a system application can carry a custom payload in perception advertising to wake up surrounding collaborative devices, and scan to discover surrounding perception devices. The module also provides APIs for near-field cross-device data transmission. After devices are successfully connected (using the same account and with Bluetooth enabled), system applications can establish connections between devices through Wi-Fi, Bluetooth, or other communication modes to implement cross-device data (in bytes) transmission.

**Since:** 26.0.1

<!--Device-unnamed-declare namespace softbusBase--><!--Device-unnamed-declare namespace softbusBase-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { softbusBase } from '@kit.DistributedServiceKit';
```

## Summary

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [close](arkts-distributedservice-softbusbase-close-f-sys.md#close-1) | Disconnect with the specified socket. |
| [connect](arkts-distributedservice-softbusbase-connect-f-sys.md#connect-1) | Connect to another device via socket with the specified connection options. |
| [createSocket](arkts-distributedservice-softbusbase-createsocket-f-sys.md#createsocket-1) | Initialize the connection socket based on the provided information. |
| [getPerceptionDeviceList](arkts-distributedservice-softbusbase-getperceptiondevicelist-f-sys.md#getperceptiondevicelist-1) | Obtains the list of devices discovered by perception scanning. Before calling this API, call [startPerceptionScan](arkts-distributedservice-softbusbase-startperceptionscan-f-sys.md) to start scanning. After the scanning is stopped by calling [stopPerceptionScan](arkts-distributedservice-softbusbase-stopperceptionscan-f-sys.md), the discovered device list is cleared. |
| [listen](arkts-distributedservice-softbusbase-listen-f-sys.md#listen-1) | Accept connection request and prepare the connection environment. |
| [offClose](arkts-distributedservice-softbusbase-offclose-f-sys.md#offclose-1) | Unregister the callback for disconnection events. |
| [offConnect](arkts-distributedservice-softbusbase-offconnect-f-sys.md#offconnect-1) | Unregister the callback for connection events. |
| [offReceiveBytes](arkts-distributedservice-softbusbase-offreceivebytes-f-sys.md#offreceivebytes-1) | Unregister the callback for receiving byte data events. |
| [onClose](arkts-distributedservice-softbusbase-onclose-f-sys.md#onclose-1) | Register a callback for disconnection events. |
| [onConnect](arkts-distributedservice-softbusbase-onconnect-f-sys.md#onconnect-1) | Register a callback for connection events. |
| [onReceiveBytes](arkts-distributedservice-softbusbase-onreceivebytes-f-sys.md#onreceivebytes-1) | Register a callback for receiving byte data events. |
| [sendBytes](arkts-distributedservice-softbusbase-sendbytes-f-sys.md#sendbytes-1) | Send byte data through the specified socket. |
| [setPerceptionAdvHighFreq](arkts-distributedservice-softbusbase-setperceptionadvhighfreq-f-sys.md#setperceptionadvhighfreq-1) | Switches an active perception advertiser to high frequency for 10 seconds. After the high-frequency period expires, the advertising automatically restores to the previous frequency. The custom payload can be updated at the same time. |
| [startPerceptionAdv](arkts-distributedservice-softbusbase-startperceptionadv-f-sys.md#startperceptionadv-1) | Starts perception advertising or updates the custom payload carried in the advertising of the current owner. After the advertising is started, surrounding devices that are scanning can discover the current device. |
| [startPerceptionScan](arkts-distributedservice-softbusbase-startperceptionscan-f-sys.md#startperceptionscan-1) | Starts perception scanning for the current owner. After the scanning is started, surrounding devices that are advertising can be discovered. The discovered devices can be obtained by calling [getPerceptionDeviceList](arkts-distributedservice-softbusbase-getperceptiondevicelist-f-sys.md). |
| [stopPerceptionAdv](arkts-distributedservice-softbusbase-stopperceptionadv-f-sys.md#stopperceptionadv-1) | Stops perception advertising of the current owner. After the advertising is stopped, surrounding devices can no longer discover the current device through scanning. |
| [stopPerceptionScan](arkts-distributedservice-softbusbase-stopperceptionscan-f-sys.md#stopperceptionscan-1) | Stops perception scanning and clears the discovered device list of the current owner. After the scanning is stopped, the previously discovered device list is cleared and can no longer be obtained by calling [getPerceptionDeviceList](arkts-distributedservice-softbusbase-getperceptiondevicelist-f-sys.md). |
<!--DelEnd-->

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [ConnectionConfig](arkts-distributedservice-softbusbase-connectionconfig-i-sys.md) | Connection Options Type-Value pair. |
| [EventCallbackInfo](arkts-distributedservice-softbusbase-eventcallbackinfo-i-sys.md) | Event Callback Information. |
| [PeerSocketInfo](arkts-distributedservice-softbusbase-peersocketinfo-i-sys.md) | Peer socket Information. |
| [PerceptionDeviceInfo](arkts-distributedservice-softbusbase-perceptiondeviceinfo-i-sys.md) | Defines the device information discovered by perception scanning, including the device type, device ID, and custom data carried in the advertising. |
| [SocketInfo](arkts-distributedservice-softbusbase-socketinfo-i-sys.md) | Session Information. |
<!--DelEnd-->

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [PerceptionCycle](arkts-distributedservice-softbusbase-perceptioncycle-e-sys.md) | Defines the keepalive cycle level for perception scanning. A higher level indicates a shorter keepalive cycle. |
| [PerceptionType](arkts-distributedservice-softbusbase-perceptiontype-e-sys.md) | Defines the perception service type. |
| [QosType](arkts-distributedservice-softbusbase-qostype-e-sys.md) | Quality of Service (QoS) Types. |
| [TransDataType](arkts-distributedservice-softbusbase-transdatatype-e-sys.md) | Transfer data type. |
<!--DelEnd-->
