# @ohos.bluetooth.connection(Bluetooth Connection Module)

The **connection** module provides capabilities such as Bluetooth device pairing, connection, status query, device scanning and discovery, scanning mode setting, battery level information obtaining, and event subscription. It is applicable to scenarios where Bluetooth device discovery, pairing, connection, and information query need to be implemented in an app.

**Since:** 10

<!--Device-unnamed-declare namespace connection--><!--Device-unnamed-declare namespace connection-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [cancelPairedDevice](arkts-connectivity-connection-cancelpaireddevice-f.md#cancelpaireddevice-1) | Removes a paired remote device. This API uses an asynchronous callback to return the result. |
| [cancelPairedDevice](arkts-connectivity-connection-cancelpaireddevice-f.md#cancelpaireddevice-2) | Removes a paired remote device. This API uses a promise to return the result. |
| [cancelPairingDevice](arkts-connectivity-connection-cancelpairingdevice-f.md#cancelpairingdevice-1) | Cancels the pairing of a device. Unlike **cancelPairedDevice** which is used to delete a paired device, this API is used to cancel an ongoing pairing process. This API uses an asynchronous callback to return the result. |
| [cancelPairingDevice](arkts-connectivity-connection-cancelpairingdevice-f.md#cancelpairingdevice-2) | Cancels the pairing of a device. Unlike **cancelPairedDevice** which is used to delete a paired device, this API is used to cancel an ongoing pairing process. This API uses a promise to return the result. |
| [connectAllowedProfiles](arkts-connectivity-connection-connectallowedprofiles-f.md#connectallowedprofiles-1) | Connects to the profiles (including A2DP, HFP, HID, and PAN) supported by the peer device. The Bluetooth subsystem identifies the profile types supported by the peer device. This API uses an asynchronous callback to return the result. |
| [connectAllowedProfiles](arkts-connectivity-connection-connectallowedprofiles-f.md#connectallowedprofiles-2) | Connects to the profiles (including A2DP, HFP, HID, and PAN) supported by the peer device. The Bluetooth subsystem identifies the profile types supported by the peer device. This API uses a promise to return the result. |
| [disconnectAllowedProfiles](arkts-connectivity-connection-disconnectallowedprofiles-f.md#disconnectallowedprofiles-1) | Disconnects the profiles supported by the peer device. This API uses a promise to return the result. |
| [getBluetoothScanMode](arkts-connectivity-connection-getbluetoothscanmode-f.md#getbluetoothscanmode-1) | Obtains the Bluetooth scan mode. Used together with [onScanModeChange](arkts-connectivity-connection-onscanmodechange-f.md#onscanmodechange-1), this API can listen for Bluetooth scan mode change events in real time. |
| [getLastConnectionTime](arkts-connectivity-connection-getlastconnectiontime-f.md#getlastconnectiontime-1) | Obtains the time of the last connection to the peer Bluetooth device. This API uses a promise to return the result asynchronously. |
| [getLocalName](arkts-connectivity-connection-getlocalname-f.md#getlocalname-1) | Obtains the name of the local Bluetooth device. |
| [getPairedDevices](arkts-connectivity-connection-getpaireddevices-f.md#getpaireddevices-1) | Obtains the address set of paired Bluetooth devices. |
| [getPairState](arkts-connectivity-connection-getpairstate-f.md#getpairstate-1) | Obtains the pairing state of the peer Bluetooth device. |
| [getProfileConnectionState](arkts-connectivity-connection-getprofileconnectionstate-f.md#getprofileconnectionstate-1) | Obtains the connection state of a Bluetooth profile. The parameter ProfileId is optional. |
| [getRemoteDeviceBatteryInfo](arkts-connectivity-connection-getremotedevicebatteryinfo-f.md#getremotedevicebatteryinfo-1) | Obtains the battery information of the peer Bluetooth device. This API uses a promise to return the result asynchronously. |
| [getRemoteDeviceClass](arkts-connectivity-connection-getremotedeviceclass-f.md#getremotedeviceclass-1) | Obtains the class of the peer Bluetooth device. |
| [getRemoteDeviceName](arkts-connectivity-connection-getremotedevicename-f.md#getremotedevicename-1) | Obtains the name of the peer Bluetooth device. |
| [getRemoteDeviceName](arkts-connectivity-connection-getremotedevicename-f.md#getremotedevicename-2) | Obtains the name of the peer Bluetooth device, where alias is an optional parameter. |
| [getRemoteDeviceTransport](arkts-connectivity-connection-getremotedevicetransport-f.md#getremotedevicetransport-1) | Obtains the transport type of the peer Bluetooth device. |
| [getRemoteProfileUuids](arkts-connectivity-connection-getremoteprofileuuids-f.md#getremoteprofileuuids-1) | Obtains the profile protocol capabilities of the peer Bluetooth device, distinguished by UUID. This API uses an asynchronous callback to return the result. |
| [getRemoteProfileUuids](arkts-connectivity-connection-getremoteprofileuuids-f.md#getremoteprofileuuids-2) | Obtains the profile protocol capabilities of the peer Bluetooth device, which are distinguished by UUID. This API uses a promise to return the result. |
| [getVirtualAddressByHash](arkts-connectivity-connection-getvirtualaddressbyhash-f.md#getvirtualaddressbyhash-1) | Obtains the corresponding [virtual MAC address](../../../connectivity/bluetooth/bluetooth-overview.md#bluetooth-device-address-type) based on the hash value of the [actual MAC address](../../../connectivity/bluetooth/bluetooth-overview.md#bluetooth-device-address-type) of a paired device. |
| [isBluetoothDiscovering](arkts-connectivity-connection-isbluetoothdiscovering-f.md#isbluetoothdiscovering-1) | Checks whether the local Bluetooth device is in the Device Scan state. |
| [off('bluetoothDeviceFind')](arkts-connectivity-connection-off-f.md#offbluetoothdevicefind) | Unsubscribes from Bluetooth device scan result reporting events. |
| [off('discoveryResult')](arkts-connectivity-connection-off-f.md#offdiscoveryresult) | Unsubscribes from Bluetooth device scan result reporting events. |
| [off('bondStateChange')](arkts-connectivity-connection-off-f.md#offbondstatechange) | Unsubscribes from the Bluetooth pairing state change event. |
| [off('pinRequired')](arkts-connectivity-connection-off-f.md#offpinrequired) | Unsubscribes from the pairing request event. |
| [off('batteryChange')](arkts-connectivity-connection-off-f.md#offbatterychange) | Unsubscribes from the battery information change event of the peer device. |
| [offAclStateChange](arkts-connectivity-connection-offaclstatechange-f.md#offaclstatechange-1) | Unsubscribes from the Bluetooth ACL link connection state change event. |
| [offScanModeChange](arkts-connectivity-connection-offscanmodechange-f.md#offscanmodechange-1) | Unsubscribes from the Bluetooth scan mode change event. |
| [on('bluetoothDeviceFind')](arkts-connectivity-connection-on-f.md#onbluetoothdevicefind) | Subscribes to the Bluetooth device scan result reporting event. This API uses an asynchronous callback to return the result. |
| [on('discoveryResult')](arkts-connectivity-connection-on-f.md#ondiscoveryresult) | Subscribes to the Bluetooth device scan result reporting event. This API uses an asynchronous callback to return the result. |
| [on('bondStateChange')](arkts-connectivity-connection-on-f.md#onbondstatechange) | Subscribes to Bluetooth pairing status change events. This API uses an asynchronous callback to return the result. |
| [on('pinRequired')](arkts-connectivity-connection-on-f.md#onpinrequired) | Subscribes to the pairing request event. This API uses an asynchronous callback to return the result. |
| [on('batteryChange')](arkts-connectivity-connection-on-f.md#onbatterychange) | Subscribes to the battery information change event of the peer device. This API uses an asynchronous callback to return the result. |
| [onAclStateChange](arkts-connectivity-connection-onaclstatechange-f.md#onaclstatechange-1) | Subscribes to the Bluetooth ACL link connection status change event. If this event is subscribed to, a callback containing the address and connection status of the corresponding device will be received when the Bluetooth ACL link is connected or disconnected. This API uses an asynchronous callback to return the result. |
| [onScanModeChange](arkts-connectivity-connection-onscanmodechange-f.md#onscanmodechange-1) | Subscribes to the Bluetooth scan mode change event. This API uses an asynchronous callback to return the result. After [setBluetoothScanMode](arkts-connectivity-connection-setbluetoothscanmode-f.md) is called to change the current Bluetooth scan mode, if this event is subscribed, the callback function carrying the latest scan mode is invoked. |
| [pairDevice](arkts-connectivity-connection-pairdevice-f.md#pairdevice-1) | Initiates the pairing process with a peer Bluetooth device. This API uses an asynchronous callback to return the result. |
| [pairDevice](arkts-connectivity-connection-pairdevice-f.md#pairdevice-2) | Initiates the pairing process with a peer Bluetooth device. This API uses a promise to return the result asynchronously. |
| [pairDevice](arkts-connectivity-connection-pairdevice-f.md#pairdevice-3) | Initiates the pairing process with a peer Bluetooth device. This API uses a promise to return the result asynchronously. |
| [setBluetoothScanMode](arkts-connectivity-connection-setbluetoothscanmode-f.md#setbluetoothscanmode-1) | Sets the Bluetooth scan mode to determine whether the local device can be connected or discovered. Used together with [onScanModeChange](arkts-connectivity-connection-onscanmodechange-f.md#onscanmodechange-1), this API allows real-time listening for Bluetooth scan mode change events. |
| [setDevicePairingConfirmation](arkts-connectivity-connection-setdevicepairingconfirmation-f.md#setdevicepairingconfirmation-1) | Confirms the result of a pairing request after receiving the pairing request event from the peer Bluetooth device. |
| [setDevicePinCode](arkts-connectivity-connection-setdevicepincode-f.md#setdevicepincode-1) | During Bluetooth pairing, a dialog box prompts the user to enter a personal identification number (PIN). Call this API to set the PIN and complete Bluetooth pairing. This API uses an asynchronous callback to return the result. |
| [setDevicePinCode](arkts-connectivity-connection-setdevicepincode-f.md#setdevicepincode-2) | Sets the PIN used to complete Bluetooth pairing. This API uses a promise to return the result. |
| [setRemoteDeviceName](arkts-connectivity-connection-setremotedevicename-f.md#setremotedevicename-1) | Sets the name of the peer Bluetooth device. The name cannot be an empty string; setting it to an empty string will fail. This API uses a promise to return the result asynchronously. |
| [startBluetoothDiscovery](arkts-connectivity-connection-startbluetoothdiscovery-f.md#startbluetoothdiscovery-1) | Starts Bluetooth scanning to discover peer Bluetooth devices. |
| [stopBluetoothDiscovery](arkts-connectivity-connection-stopbluetoothdiscovery-f.md#stopbluetoothdiscovery-1) | Stops Bluetooth scanning. |
| [setLocalName](arkts-connectivity-connection-setlocalname-f.md#setlocalname-1) | Sets the name of the local Bluetooth device. The name cannot be an empty string; otherwise, the operation fails. |

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [controlDeviceAction](arkts-connectivity-connection-controldeviceaction-f-sys.md#controldeviceaction-1) | Sends a control command to Bluetooth headsets during scanning. This API uses a promise to return the result. |
| [disconnectAllowedProfiles](arkts-connectivity-connection-disconnectallowedprofiles-f-sys.md#disconnectallowedprofiles-1) | Disconnects all connected profiles for a remote device. This API uses an asynchronous callback to return the result. |
| [generateLocalOobData](arkts-connectivity-connection-generatelocaloobdata-f-sys.md#generatelocaloobdata-1) | Obtains the out-of-band ([OOB](../../../connectivity/bluetooth/terminology.md#oob)) communication data of the local device. After the generated OOB data is transmitted to the peer device through the out-of-band channel, the peer device can use the data to initiate a pairing process through [pairDeviceOutOfBand](arkts-connectivity-connection-pairdeviceoutofband-f-sys.md). This API uses a promise to return the result. |
| [getBleMacByBrMac](arkts-connectivity-connection-getblemacbybrmac-f-sys.md#getblemacbybrmac-1) | Obtains the real BLE address of a paired remote device based on its real BR address. |
| [getCarKeyDfxData](arkts-connectivity-connection-getcarkeydfxdata-f-sys.md#getcarkeydfxdata-1) | Obtains maintenance and debugging data of the car key, for example, maintenance and debugging data related to Bluetooth car key connection and pairing. |
| [getLocalProfileUuids](arkts-connectivity-connection-getlocalprofileuuids-f-sys.md#getlocalprofileuuids-1) | Obtains the profile UUIDs of the local device. This API uses an asynchronous callback to return the result. |
| [getLocalProfileUuids](arkts-connectivity-connection-getlocalprofileuuids-f-sys.md#getlocalprofileuuids-2) | Obtains the profile UUIDs of the local device. This API uses a promise to return the result. |
| [getRemoteDeviceSymbolName](arkts-connectivity-connection-getremotedevicesymbolname-f-sys.md#getremotedevicesymbolname-1) | Obtains the icon name of the peer Bluetooth device. |
| [getRemoteDeviceType](arkts-connectivity-connection-getremotedevicetype-f-sys.md#getremotedevicetype-1) | Obtains the custom type of a remote Bluetooth device set by **setRemoteDeviceType**. This API uses a promise to return the result. Starting from API version 18, this API does not verify the ohos.permission.ACCESS_BLUETOOTH permission. |
| [getRemoteProductId](arkts-connectivity-connection-getremoteproductid-f-sys.md#getremoteproductid-1) | Obtains the product ID of a remote Bluetooth device. |
| [pairCredibleDevice](arkts-connectivity-connection-paircredibledevice-f-sys.md#paircredibledevice-1) | Pairs a trusted device whose address is obtained in a non-Bluetooth scan mode (such as using NFC). This API uses an asynchronous callback to return the result. You can obtain the Bluetooth pairing status from the callback of [on('bondStateChange')](arkts-connectivity-connection-on-f.md#onbondstatechange). |
| [pairCredibleDevice](arkts-connectivity-connection-paircredibledevice-f-sys.md#paircredibledevice-2) | Pairs a trusted device whose address is obtained in a non-Bluetooth scan mode (such as using NFC). This API uses a promise to return the result. You can obtain the Bluetooth pairing status from the callback of [on('bondStateChange')](arkts-connectivity-connection-on-f.md#onbondstatechange). |
| [pairDeviceOutOfBand](arkts-connectivity-connection-pairdeviceoutofband-f-sys.md#pairdeviceoutofband-1) | Initiates pairing with the peer Bluetooth device through the out-of-band ([OOB](../../../connectivity/bluetooth/terminology.md#oob)) communication mechanism. The OOB data required by this API can be generated by [generateLocalOobData](arkts-connectivity-connection-generatelocaloobdata-f-sys.md) and transmitted to the local end through the out-of-band channel. This API uses a promise to return the result. |
| [setCarKeyDfxData](arkts-connectivity-connection-setcarkeydfxdata-f-sys.md#setcarkeydfxdata-1) | Notifies the Bluetooth module of the event that a vehicle key is used to add or delete a card, so that the Bluetooth module can record the corresponding maintenance and debugging (DFX) data for subsequent fault locating. |
| [setRemoteDeviceType](arkts-connectivity-connection-setremotedevicetype-f-sys.md#setremotedevicetype-1) | Sets the custom type for a remote Bluetooth device. This API is applicable to scenarios where Bluetooth settings or device management apps display or process devices by type (such as cars, headsets, and hearing aids). This API uses a promise to return the result. |
| [startPairOutOfBand](arkts-connectivity-connection-startpairoutofband-f-sys.md#startpairoutofband-1) | Starts pairing with the specific remote Bluetooth device using the Out Of Band mechanism. This function is asynchronous, and the pairing status is obtained by listening to the bondStateChange event. If both p192Data and p256Data are not used, the function call will fail. If both p192Data and p256Data are used simultaneously, p256Data takes effect. |
| [updateCloudBluetoothDevice](arkts-connectivity-connection-updatecloudbluetoothdevice-f-sys.md#updatecloudbluetoothdevice-1) | Updates cloud devices in Bluetooth settings. This API is applicable to device change restoration or cross-device synchronization scenarios, where the paired device information on the cloud needs to be synchronized to the local Bluetooth settings. This API uses a promise to return the result. |
<!--DelEnd-->

### Interfaces

| Name | Description |
| --- | --- |
| [AclStateResult](arkts-connectivity-connection-aclstateresult-i.md) | Describes the parameter structure of the ACL connection state. |
| [BatteryInfo](arkts-connectivity-connection-batteryinfo-i.md) | Describes the battery level of a device. |
| [BondStateParam](arkts-connectivity-connection-bondstateparam-i.md) | Describes the parameter structure of the pairing state result. |
| [DeviceClass](arkts-connectivity-connection-deviceclass-i.md) | Describes the type of a Bluetooth device. |
| [DiscoveryResult](arkts-connectivity-connection-discoveryresult-i.md) | Scan result reported after a device is discovered. |
| [PinRequiredParam](arkts-connectivity-connection-pinrequiredparam-i.md) | Describes the parameter structure of a pairing request. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [BatteryInfo](arkts-connectivity-connection-batteryinfo-i-sys.md) | Describes the battery level of a device. |
| [ControlDeviceActionParams](arkts-connectivity-connection-controldeviceactionparams-i-sys.md) | Defines the configuration parameters of the control command. |
| [OobData](arkts-connectivity-connection-oobdata-i-sys.md) | Represents the data object used for OOB pairing. |
| [PinRequiredParam](arkts-connectivity-connection-pinrequiredparam-i-sys.md) | Describes the parameter structure of a pairing request. |
| [TrustedPairedDevice](arkts-connectivity-connection-trustedpaireddevice-i-sys.md) | Defines the cloud device information. |
| [TrustedPairedDevices](arkts-connectivity-connection-trustedpaireddevices-i-sys.md) | Defines the cloud device list. |
<!--DelEnd-->

### Types

| Name | Description |
| --- | --- |
| [BluetoothAddress](arkts-connectivity-connection-bluetoothaddress-t.md) | Defines the address information of a Bluetooth device, including the address and address type. |
| [MajorClass](arkts-connectivity-connection-majorclass-t.md) | Enumerates the types of Bluetooth devices. This is a standard field in the Bluetooth protocol. |
| [MajorMinorClass](arkts-connectivity-connection-majorminorclass-t.md) | Subtype of the Bluetooth device, further classified based on [MajorClass](arkts-connectivity-constant-majorclass-e.md). A standard Bluetooth protocol field. |
| [ProfileConnectionState](arkts-connectivity-connection-profileconnectionstate-t.md) | Connection state of the Profile protocol of a Bluetooth device. The Profile protocols include A2DP (Advanced Audio Distribution Profile), HFP (Hands-Free Profile), and HID (Human Interface Device). |
| [ProfileId](arkts-connectivity-connection-profileid-t.md) | Enumerates the Bluetooth profile protocols. |
| [ProfileUuids](arkts-connectivity-connection-profileuuids-t.md) | UUID of the Bluetooth Profile protocol. |

### Enums

| Name | Description |
| --- | --- |
| [AclState](arkts-connectivity-connection-aclstate-e.md) | Enumerates the ACL connection states. |
| [BluetoothTransport](arkts-connectivity-connection-bluetoothtransport-e.md) | Enumerates the device transport types. |
| [BondState](arkts-connectivity-connection-bondstate-e.md) | Enumerates the bond states. |
| [DeviceChargeState](arkts-connectivity-connection-devicechargestate-e.md) | Enumerates the current charging states of a device. |
| [HashAlgorithmType](arkts-connectivity-connection-hashalgorithmtype-e.md) | Enumerates the hash algorithm types. |
| [ScanMode](arkts-connectivity-connection-scanmode-e.md) | Enumerates the scan modes. The mode determines whether the device is discoverable or connectable. |
| [UnbondCause](arkts-connectivity-connection-unbondcause-e.md) | Enumerates the causes of pairing failure. |

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [CarKeyActionType](arkts-connectivity-connection-carkeyactiontype-e-sys.md) | Enumerates the operations performed by the car key. |
| [ControlObject](arkts-connectivity-connection-controlobject-e-sys.md) | Enumerates control objects. |
| [ControlType](arkts-connectivity-connection-controltype-e-sys.md) | Enumerates control types. |
| [ControlTypeValue](arkts-connectivity-connection-controltypevalue-e-sys.md) | Enumerates control actions. |
| [DeviceRole](arkts-connectivity-connection-devicerole-e-sys.md) | Enumerates Bluetooth device roles during connection. |
| [DeviceType](arkts-connectivity-connection-devicetype-e-sys.md) | Enumerates the custom types of a remote Bluetooth device. |
| [PinType](arkts-connectivity-connection-pintype-e-sys.md) | Enumerates the Bluetooth pairing types. |
<!--DelEnd-->
