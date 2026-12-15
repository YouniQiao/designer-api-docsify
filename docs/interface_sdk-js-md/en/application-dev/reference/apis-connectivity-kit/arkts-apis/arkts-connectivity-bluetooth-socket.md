# @ohos.bluetooth.socket(Bluetooth Socket Module)

The **socket** module provides the Bluetooth socket function, which can be used to implement inter-device connection and data transmission. When two devices communicate via Bluetooth sockets, they can be distinguished as client and server based on their respective functions.

The supported socket connections can be classified into two types, namely, [Radio Frequency Communication Protocol (RFCOMM)](../../../connectivity/bluetooth/terminology.md#rfcomm) and [Logical Link Control and Adaptation Protocol (L2CAP)](../../../connectivity/bluetooth/terminology.md#l2cap).

<br>- RFCOMM is also known as Serial Port Profile ([SPP](../../../connectivity/bluetooth/terminology.md#spp)) and applies to Bluetooth Classic, which is also referred to as [basic rate (BR)](../../../connectivity/bluetooth/terminology.md#br)/ [enhanced data rate (EDR)](../../../connectivity/bluetooth/terminology.md#edr). <br>- L2CAP applies to Bluetooth Classic (BR/EDR) and Bluetooth Low Energy ([BLE](../../../connectivity/bluetooth/terminology.md#ble)).

To create a client socket and initiate a connection to the server, use [socket.sppConnect](arkts-connectivity-socket-sppconnect-f.md).

To create a server socket and listen for the client connection, use [socket.sppListen](arkts-connectivity-socket-spplisten-f.md).

**Since:** 10

<!--Device-unnamed-declare namespace socket--><!--Device-unnamed-declare namespace socket-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { socket } from '@kit.ConnectivityKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [getDeviceId](arkts-connectivity-socket-getdeviceid-f.md#getdeviceid-1) | Obtains the Bluetooth address of the peer end in the socket connection. This API can be used on both the client and server. To use this API on the client, make sure that a connection has been established successfully after [socket.sppConnect](arkts-connectivity-socket-sppconnect-f.md) is called. To use this API on the server, make sure that a connection has been established successfully after [socket.sppAccept](arkts-connectivity-socket-sppaccept-f.md) is called. |
| [getL2capPsm](arkts-connectivity-socket-getl2cappsm-f.md#getl2cappsm-1) | Obtains the (Protocol/Service Multiplexer [PSM](../../../connectivity/bluetooth/terminology.md#psm)) value of the L2CAP socket on the server. The PSM value is used to identify a specific service data transmission channel. |
| [getMaxReceiveDataSize](arkts-connectivity-socket-getmaxreceivedatasize-f.md#getmaxreceivedatasize-1) | Obtains the maximum size of data that can be received on the current socket link type. This API can be used by both the client and server. When data is received through [socket.sppReadAsync](arkts-connectivity-socket-sppreadasync-f.md) or [socket.on('sppRead')](arkts-connectivity-socket-on-f.md#onsppread), the size of data received at a time cannot exceed the return value of this API. This limitation does not apply to the **SPP_RFCOMM** link type. For example, when a large amount of data needs to be received, such as file transfer and data synchronization, you can call this API to obtain the maximum amount of data that can be received at a time, so that the received data can be fragmented. |
| [getMaxTransmitDataSize](arkts-connectivity-socket-getmaxtransmitdatasize-f.md#getmaxtransmitdatasize-1) | Obtains the maximum size of data that can be sent on the current socket link type. This API can be used by both the client and server. When [socket.sppWrite](arkts-connectivity-socket-sppwrite-f.md) or [socket.sppWriteAsync](arkts-connectivity-socket-sppwriteasync-f.md) is called to send data, the size of data sent at a time cannot exceed the return value of this API. This limitation does not apply to the **SPP_RFCOMM** link type. For example, when a large amount of data needs to be sent, such as file transfer and audio/video data transmission, you can call this API to obtain the maximum amount of data that can be sent at a time, so that the data to be sent can be fragmented. |
| [isConnected](arkts-connectivity-socket-isconnected-f.md#isconnected-1) | Checks whether the current link is connected. This API can be used by both the client and server. |
| [off('sppRead')](arkts-connectivity-socket-off-f.md#offsppread) | Unsubscribes from socket read request events. |
| [on('sppRead')](arkts-connectivity-socket-on-f.md#onsppread) | Subscribes to socket read request events. This API can be used on both the client and server. After this API is called, the subscribed callback is invoked when data sent by the peer end is received. This API uses an asynchronous callback to return the result. |
| [sppAccept](arkts-connectivity-socket-sppaccept-f.md#sppaccept-1) | Accepts the socket connection request from the client. This API uses an asynchronous callback to return the result. |
| [sppCloseClientSocket](arkts-connectivity-socket-sppcloseclientsocket-f.md#sppcloseclientsocket-1) | Closes the specified client socket and disconnects the client from the server. This API can be used on both the client and server. |
| [sppCloseServerSocket](arkts-connectivity-socket-sppcloseserversocket-f.md#sppcloseserversocket-1) | Deletes the specified server socket. This API can only be used on the server. |
| [sppConnect](arkts-connectivity-socket-sppconnect-f.md#sppconnect-1) | Creates a client socket and sends a connection request to the specific service of the server. This API uses an asynchronous callback to return the result. |
| [sppListen](arkts-connectivity-socket-spplisten-f.md#spplisten-1) | Creates a server listening socket. This API uses an asynchronous callback to return the result. |
| [sppReadAsync](arkts-connectivity-socket-sppreadasync-f.md#sppreadasync-1) | Reads data sent by the peer end. This API can be used on both the client and server. This API uses a promise to return the result. When the connection is terminated, this API throws and returns an error code. |
| [sppWrite](arkts-connectivity-socket-sppwrite-f.md#sppwrite-1) | Sends data to the peer end. This API can be used on both the client and server. |
| [sppWriteAsync](arkts-connectivity-socket-sppwriteasync-f.md#sppwriteasync-1) | Sends data to the peer end. This API can be used on both the client and server. This API uses a promise to return the result. When the connection is terminated, this API throws and returns an error code. |

### Interfaces

| Name | Description |
| --- | --- |
| [SppOptions](arkts-connectivity-socket-sppoptions-i.md) | Defines the socket configuration parameters. |

### Enums

| Name | Description |
| --- | --- |
| [SppType](arkts-connectivity-socket-spptype-e.md) | Enumerates the Bluetooth socket types. |
