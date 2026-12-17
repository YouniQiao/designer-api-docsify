# @ohos.net.ethernet(Ethernet Connection Management)

The **ethernet** module provides Ethernet management functions such as configuring a network proxy and obtaining the network IP address.

**Since:** 9

<!--Device-unnamed-declare namespace ethernet--><!--Device-unnamed-declare namespace ethernet-End-->

**System capability:** SystemCapability.Communication.NetManager.Ethernet

## Modules to Import

```TypeScript
import { ethernet } from '@kit.NetworkKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [getEthernetDeviceInfos](arkts-network-ethernet-getethernetdeviceinfos-f.md#getethernetdeviceinfos-1) | Obtains the device information of the local Ethernet NIC.(for example, vendor name, product name, and maximum connection rate). Use Promise asynchronous callback. |
| [getIfaceConfig](arkts-network-ethernet-getifaceconfig-f.md#getifaceconfig-1) | This command is used to obtain the configuration information of a specified network adapter. Use callback asynchronous callback. |
| [getIfaceConfig](arkts-network-ethernet-getifaceconfig-f.md#getifaceconfig-2) | This command is used to obtain the configuration information of a specified network adapter. Use Promise asynchronous callbacks. |
| [getMacAddress](arkts-network-ethernet-getmacaddress-f.md#getmacaddress-1) | Obtains the names of all Ethernet NICs and the MAC address information of the corresponding NICs. This API uses a promise to return the result. |
| [off('interfaceStateChange')](arkts-network-ethernet-off-f.md#offinterfacestatechange) | Deregisters the event of monitoring the status change of the Ethernet adapter. |
| [on('interfaceStateChange')](arkts-network-ethernet-on-f.md#oninterfacestatechange) | Registers the event of listening on the status change of the Ethernet adapter. This event is triggered when an Ethernet card is added, removed, or the link activation status changes. After the listener is registered, the system does not receive the notification of the current network adapter status immediately. The callback is triggered only when the network adapter status changes. If the same callback function is invoked repeatedly, the callback function takes effect only once, and no repeated notification is received. To register multiple listeners, use different callback functions. Each callback function receives event notifications. |

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [disableEthernetInterface](arkts-network-ethernet-disableethernetinterface-f-sys.md#disableethernetinterface-1) | Disable the ethernet interface. |
| [enableEthernetInterface](arkts-network-ethernet-enableethernetinterface-f-sys.md#enableethernetinterface-1) | Enable the ethernet interface. |
| [getAllActiveIfaces](arkts-network-ethernet-getallactiveifaces-f-sys.md#getallactiveifaces-1) | Obtains the active network interfaces. This API uses an asynchronous callback to return the result. |
| [getAllActiveIfaces](arkts-network-ethernet-getallactiveifaces-f-sys.md#getallactiveifaces-2) | Obtains the active network interfaces. This API uses a promise to return the result. |
| [isEthernetEnabled](arkts-network-ethernet-isethernetenabled-f-sys.md#isethernetenabled-1) | Check whether the global ethernet switch is enabled. |
| [isIfaceActive](arkts-network-ethernet-isifaceactive-f-sys.md#isifaceactive-1) | Checks whether the interface is active. This API uses an asynchronous callback to return the result. |
| [isIfaceActive](arkts-network-ethernet-isifaceactive-f-sys.md#isifaceactive-2) | Checks whether the interface is active. This API uses a promise to return the result. |
| [setIfaceConfig](arkts-network-ethernet-setifaceconfig-f-sys.md#setifaceconfig-1) | Sets the network interface configuration. This API uses an asynchronous callback to return the result. |
| [setIfaceConfig](arkts-network-ethernet-setifaceconfig-f-sys.md#setifaceconfig-2) | Sets the network interface configuration. This API uses a promise to return the result. |
<!--DelEnd-->

### Interfaces

| Name | Description |
| --- | --- |
| [EthernetDeviceInfos](arkts-network-ethernet-ethernetdeviceinfos-i.md) | Defines Ethernet device information. |
| [InterfaceConfiguration](arkts-network-ethernet-interfaceconfiguration-i.md) | Defines the network configuration for the Ethernet connection. |
| [InterfaceStateInfo](arkts-network-ethernet-interfacestateinfo-i.md) | Listens for status changes of an Ethernet NIC. |
| [MacAddressInfo](arkts-network-ethernet-macaddressinfo-i.md) | Defines the name and MAC address of an Ethernet NIC. |

### Types

| Name | Description |
| --- | --- |
| [HttpProxy](arkts-network-ethernet-httpproxy-t.md) | Defines the network proxy configuration. |

### Enums

| Name | Description |
| --- | --- |
| [DeviceConnectionType](arkts-network-ethernet-deviceconnectiontype-e.md) | Enumerates Ethernet device connection modes. |
| [IPSetMode](arkts-network-ethernet-ipsetmode-e.md) | Defines the configuration mode of the Ethernet connection. |
