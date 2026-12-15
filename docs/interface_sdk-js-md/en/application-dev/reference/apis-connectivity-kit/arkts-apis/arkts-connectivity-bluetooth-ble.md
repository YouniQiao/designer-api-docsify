# @ohos.bluetooth.ble(Bluetooth BLE Module)

The **ble** module provides [Bluetooth Low Energy (BLE)](../../../connectivity/bluetooth/terminology.md#ble) capabilities, including BLE scan, BLE advertising, and [Generic Attribute Profile (GATT)](../../../connectivity/bluetooth/terminology.md#gatt)-based connection and data transmission. It is applicable to low-power short-range wireless communication scenarios such as wearables, health monitoring, and Internet of Things (IoT) device interconnection. This module can reduce device power consumption and prolong battery life.

> **NOTE:** 
> 
> - You can use [util.generateRandomUUID](../../apis-arkts/arkts-apis/arkts-arkts-util-generaterandomuuid-f.md) to generate a [UUID](../../../connectivity/bluetooth/terminology.md#uuid) wherever necessary.

**Since:** 10

<!--Device-unnamed-declare namespace ble--><!--Device-unnamed-declare namespace ble-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [createBleScanner](arkts-connectivity-ble-createblescanner-f.md#createblescanner-1) | Creates a [BleScanner](arkts-connectivity-ble-blescanner-i.md) instance, which can be used to initiate or stop the BLE scan. |
| [createGattClientDevice](arkts-connectivity-ble-creategattclientdevice-f.md#creategattclientdevice-1) | Creates a [GattClientDevice](arkts-connectivity-ble-gattclientdevice-i.md) instance, which represents the client in a GATT connection. |
| [createGattClientDevice](arkts-connectivity-ble-creategattclientdevice-f.md#creategattclientdevice-2) | Creates a [GattClientDevice](arkts-connectivity-ble-gattclientdevice-i.md) instance, which represents the client in a GATT connection. You can use [GattSetting](arkts-connectivity-ble-gattsetting-i.md) to set GATT connection parameters. |
| [createGattServer](arkts-connectivity-ble-creategattserver-f.md#creategattserver-1) | Creates a [GattServer](arkts-connectivity-ble-gattserver-i.md) instance, which represents the server in a GATT connection. |
| [disableAdvertising](arkts-connectivity-ble-disableadvertising-f.md#disableadvertising-1) | Disables BLE advertising based on the specified **advertisingId**. This API uses an asynchronous callback to return the result. |
| [disableAdvertising](arkts-connectivity-ble-disableadvertising-f.md#disableadvertising-2) | Disables BLE advertising based on the specified **advertisingId**. This API uses a promise to return the result. |
| [enableAdvertising](arkts-connectivity-ble-enableadvertising-f.md#enableadvertising-1) | Enables BLE advertising based on the specified **advertisingId**. This API uses an asynchronous callback to return the result. |
| [enableAdvertising](arkts-connectivity-ble-enableadvertising-f.md#enableadvertising-2) | Enables BLE advertising based on the specified **advertisingId**. This API uses a promise to return the result. |
| [getConnectedBLEDevices](arkts-connectivity-ble-getconnectedbledevices-f.md#getconnectedbledevices-1) | Obtains the BLE devices that have been connected to the local device via GATT. |
| [getConnectedBLEDevices](arkts-connectivity-ble-getconnectedbledevices-f.md#getconnectedbledevices-2) | Obtains the BLE devices that have been connected to the local device via GATT according to the specified profile type. |
| [off('advertisingStateChange')](arkts-connectivity-ble-off-f.md#offadvertisingstatechange) | Unsubscribes from BLE advertising status. No BLE advertising state change events will be received when BLE advertising is stopped or started. |
| [off('BLEDeviceFind')](arkts-connectivity-ble-off-f.md#offbledevicefind) | Unsubscribes from BLE scan result reporting events. |
| [on('advertisingStateChange')](arkts-connectivity-ble-on-f.md#onadvertisingstatechange) | Subscribes to BLE advertising status. This API uses an asynchronous callback to return the result. |
| [on('BLEDeviceFind')](arkts-connectivity-ble-on-f.md#onbledevicefind) | Subscribes to BLE scan result reporting events. This API uses an asynchronous callback to return the result. |
| [startAdvertising](arkts-connectivity-ble-startadvertising-f.md#startadvertising-1) | Starts sending BLE advertising packets. |
| [startAdvertising](arkts-connectivity-ble-startadvertising-f.md#startadvertising-2) | Starts sending BLE advertising packets for the first time. This API uses an asynchronous callback to return the result. |
| [startAdvertising](arkts-connectivity-ble-startadvertising-f.md#startadvertising-3) | Starts sending BLE advertising packets for the first time. This API uses a promise to return the result. |
| [startBLEScan](arkts-connectivity-ble-startblescan-f.md#startblescan-1) | Starts BLE scanning. |
| [stopAdvertising](arkts-connectivity-ble-stopadvertising-f.md#stopadvertising-1) | Stops sending BLE advertising packets. |
| [stopAdvertising](arkts-connectivity-ble-stopadvertising-f.md#stopadvertising-2) | Stops sending BLE advertising packets. This API uses an asynchronous callback to return the result. |
| [stopAdvertising](arkts-connectivity-ble-stopadvertising-f.md#stopadvertising-3) | Stops sending BLE advertising packets. This API uses a promise to return the result. |
| [stopBLEScan](arkts-connectivity-ble-stopblescan-f.md#stopblescan-1) | Stops BLE scanning. |

### Interfaces

| Name | Description |
| --- | --- |
| [AdvertiseData](arkts-connectivity-ble-advertisedata-i.md) | Defines the BLE advertising packet data, which can also be used in the response to a scan request. Both traditional advertising and extended advertising are supported. The maximum length of a traditional advertising packet is 31 bytes, and the maximum length of an extended advertising packet is determined by the Bluetooth chip capability. The advertising will fail if the maximum length is exceeded. |
| [AdvertiseSetting](arkts-connectivity-ble-advertisesetting-i.md) | Defines the BLE advertising parameters. |
| [AdvertisingDisableParams](arkts-connectivity-ble-advertisingdisableparams-i.md) | Defines the parameters for disabling BLE advertising. |
| [AdvertisingEnableParams](arkts-connectivity-ble-advertisingenableparams-i.md) | Defines the parameters for enabling BLE advertising. |
| [AdvertisingParams](arkts-connectivity-ble-advertisingparams-i.md) | Defines the parameters for initial BLE advertising. |
| [AdvertisingStateChangeInfo](arkts-connectivity-ble-advertisingstatechangeinfo-i.md) | Defines the BLE advertising status information. |
| [BLECharacteristic](arkts-connectivity-ble-blecharacteristic-i.md) | Defines the structure of GATT characteristic, which is the core data unit of [GattService](arkts-connectivity-ble-gattservice-i.md). |
| [BLEConnectionChangeState](arkts-connectivity-ble-bleconnectionchangestate-i.md) | Defines the connection status of the GATT profile. |
| [BLEDescriptor](arkts-connectivity-ble-bledescriptor-i.md) | Defines the structure of GATT descriptor, which is the data unit of [BLECharacteristic](arkts-connectivity-ble-blecharacteristic-i.md) and is used to describe the additional information and properties of the characteristic. |
| [BleScanner](arkts-connectivity-ble-blescanner-i.md) | Represents the BLE scanner class, which provides scan-related APIs. |
| [CharacteristicReadRequest](arkts-connectivity-ble-characteristicreadrequest-i.md) | Defines the structure of characteristic read request sent from the client. |
| [CharacteristicWriteRequest](arkts-connectivity-ble-characteristicwriterequest-i.md) | Defines the structure of characteristic write request sent from the client. |
| [CongestionChangeState](arkts-connectivity-ble-congestionchangestate-i.md) | Describes the GATT flow control congestion state of a GATT connection. |
| [DescriptorReadRequest](arkts-connectivity-ble-descriptorreadrequest-i.md) | Defines the structure of descriptor read request sent from the client. |
| [DescriptorWriteRequest](arkts-connectivity-ble-descriptorwriterequest-i.md) | Defines the structure of descriptor write request sent from the client. |
| [GattClientDevice](arkts-connectivity-ble-gattclientdevice-i.md) | Represents a GATT client class. It provides APIs for connecting to and transmitting data with the server. |
| [GattPermissions](arkts-connectivity-ble-gattpermissions-i.md) | Defines the permissions required for GATT characteristic or descriptor read/write operations. |
| [GattProperties](arkts-connectivity-ble-gattproperties-i.md) | Describes the properties supported by a GATT characteristic. The properties determine how the characteristic and its descriptors are used and accessed. |
| [GattServer](arkts-connectivity-ble-gattserver-i.md) | Represents a GATT server. |
| [GattService](arkts-connectivity-ble-gattservice-i.md) | Defines the structure of GATT service, which can contain multiple [BLECharacteristics](arkts-connectivity-ble-blecharacteristic-i.md) and other dependent services. |
| [GattSetting](arkts-connectivity-ble-gattsetting-i.md) | Describes the parameters of a GATT connection. |
| [ManufactureData](arkts-connectivity-ble-manufacturedata-i.md) | Defines the manufacturer data in the BLE advertising packet data. |
| [NotifyCharacteristic](arkts-connectivity-ble-notifycharacteristic-i.md) | Defines the structure of characteristic notification. |
| [PhyValue](arkts-connectivity-ble-phyvalue-i.md) | Enumerates the physical channel types of the link. |
| [ScanFilter](arkts-connectivity-ble-scanfilter-i.md) | Defines the scan filters for BLE advertising packet data. Only advertising packets that meet the filter criteria are reported. |
| [ScanOptions](arkts-connectivity-ble-scanoptions-i.md) | Defines the scan options. |
| [ScanReport](arkts-connectivity-ble-scanreport-i.md) | Defines the scan report. |
| [ScanResult](arkts-connectivity-ble-scanresult-i.md) | Defines the scan result to be reported upon scanning advertising packets that meet the filter criteria. |
| [ServerResponse](arkts-connectivity-ble-serverresponse-i.md) | Defines the structure of server response to a read/write request from the client. |
| [ServiceData](arkts-connectivity-ble-servicedata-i.md) | Represents the service data in the BLE advertising packet data. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [GattClientDevice](arkts-connectivity-ble-gattclientdevice-i-sys.md) | Represents a GATT client class. It provides APIs for connecting to and transmitting data with the server. |
| [GattRspContext](arkts-connectivity-ble-gattrspcontext-i-sys.md) | Information reported by the Bluetooth subsystem to the application after the client calls the [writeCharacteristicValueWithContext](arkts-connectivity-ble-gattclientdevice-i-sys.md#writecharacteristicvaluewithcontext) API and receives a response from the server. |
| [ScanEnhanceMode](arkts-connectivity-ble-scanenhancemode-i-sys.md) | Describes the configuration of scan enhance mode. |
| [ScanFilter](arkts-connectivity-ble-scanfilter-i-sys.md) | Defines the scan filters for BLE advertising packet data. Only advertising packets that meet the filter criteria are reported. |
| [ScanOptions](arkts-connectivity-ble-scanoptions-i-sys.md) | Defines the scan options. |
<!--DelEnd-->

### Types

| Name | Description |
| --- | --- |
| [BluetoothAddress](arkts-connectivity-ble-bluetoothaddress-t.md) | Defines the address information of a Bluetooth device, including the address and address type. |
| [BluetoothTransport](arkts-connectivity-ble-bluetoothtransport-t.md) | Represents the transport type of the remote device. |
| [ProfileConnectionState](arkts-connectivity-ble-profileconnectionstate-t.md) | Defines the profile connection status of the Bluetooth device. |

### Enums

| Name | Description |
| --- | --- |
| [AdvertisingState](arkts-connectivity-ble-advertisingstate-e.md) | Enumerates BLE advertising states. |
| [BlePhy](arkts-connectivity-ble-blephy-e.md) | Enumerates the types of the physical channel of the BLE device. |
| [BleProfile](arkts-connectivity-ble-bleprofile-e.md) | Enumerates the profile types of the local device. |
| [CodedPhyMode](arkts-connectivity-ble-codedphymode-e.md) | Enumerates the coding modes for the physical channel whose type is **BLE_PHY_CODED**. |
| [ConnectionParam](arkts-connectivity-ble-connectionparam-e.md) | Enumerates connection parameter types. |
| [GattDisconnectReason](arkts-connectivity-ble-gattdisconnectreason-e.md) | Enumerates the reasons of GATT disconnection. |
| [GattWriteType](arkts-connectivity-ble-gattwritetype-e.md) | Enumerates GATT characteristic write modes. |
| [MatchMode](arkts-connectivity-ble-matchmode-e.md) | Enumerates the hardware match modes of BLE scan filters. |
| [PhyType](arkts-connectivity-ble-phytype-e.md) | Enumerates the physical channels that are used to receive BLE advertising packets. |
| [ScanDuty](arkts-connectivity-ble-scanduty-e.md) | Enumerates scan modes. |
| [ScanReportMode](arkts-connectivity-ble-scanreportmode-e.md) | Enumerates scan result reporting modes. |
| [ScanReportType](arkts-connectivity-ble-scanreporttype-e.md) | Enumerates scan report types. |

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [EnhanceMode](arkts-connectivity-ble-enhancemode-e-sys.md) | Scan enhance mode. |
<!--DelEnd-->
