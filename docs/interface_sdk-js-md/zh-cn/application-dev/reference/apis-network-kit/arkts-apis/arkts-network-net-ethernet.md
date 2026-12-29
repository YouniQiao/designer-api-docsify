# @ohos.net.ethernet(以太网连接管理)

本模块提供以太网连接管理能力，包括有线网络能力、获取有线网络的IP地址等信息。

**起始版本：** 9

<!--Device-unnamed-declare namespace ethernet--><!--Device-unnamed-declare namespace ethernet-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

## 导入模块

```TypeScript
import { ethernet } from '@kit.NetworkKit';
```

## 汇总

### 函数

| 名称 | 说明 |
| --- | --- |
| [getEthernetDeviceInfos](arkts-network-ethernet-getethernetdeviceinfos-f.md#getethernetdeviceinfos-1) | 获取本机以太网网卡的设备信息（如供应商名称、产品名称、最大连接速率等）。使用Promise异步回调。 |
| [getEthernetIfaceConfig](arkts-network-ethernet-getethernetifaceconfig-f.md#getethernetifaceconfig-1) | 获取指定以太网网卡的IP配置信息。使用Promise异步回调。 |
| [getMacAddress](arkts-network-ethernet-getmacaddress-f.md#getmacaddress-1) | 获取所有以太网网卡名称及对应网卡的MAC地址信息，使用Promise异步回调。 |
| [off('interfaceStateChange')](arkts-network-ethernet-off-f.md#offinterfacestatechange) | 注销监听以太网卡状态变化的事件。 |
| [on('interfaceStateChange')](arkts-network-ethernet-on-f.md#oninterfacestatechange) | 注册监听以太网卡状态变化的事件。 |

<!--Del-->
### 函数（系统接口）

| 名称 | 说明 |
| --- | --- |
| [disableEthernetInterface](arkts-network-ethernet-disableethernetinterface-f-sys.md#disableethernetinterface-1) | 禁用以太网接口。 |
| [enableEthernetInterface](arkts-network-ethernet-enableethernetinterface-f-sys.md#enableethernetinterface-1) | 启用以太网接口。 |
| [getAllActiveIfaces](arkts-network-ethernet-getallactiveifaces-f-sys.md#getallactiveifaces-1) | 获取活动的网络接口。使用callback异步回调。 |
| [getAllActiveIfaces](arkts-network-ethernet-getallactiveifaces-f-sys.md#getallactiveifaces-2) | 获取活动的网络接口。使用Promise异步回调。 |
| [getIfaceConfig](arkts-network-ethernet-getifaceconfig-f-sys.md#getifaceconfig-1) | 获取指定网卡的配置信息。使用callback异步回调。 |
| [getIfaceConfig](arkts-network-ethernet-getifaceconfig-f-sys.md#getifaceconfig-2) | 获取指定网卡的配置信息。使用Promise异步回调。 |
| [isEthernetEnabled](arkts-network-ethernet-isethernetenabled-f-sys.md#isethernetenabled-1) | 检查全局以太网开关是否启用。 |
| [isIfaceActive](arkts-network-ethernet-isifaceactive-f-sys.md#isifaceactive-1) | 判断接口是否已激活。使用callback异步回调。 |
| [isIfaceActive](arkts-network-ethernet-isifaceactive-f-sys.md#isifaceactive-2) | 判断接口是否已激活。使用Promise异步回调。 |
| [setIfaceConfig](arkts-network-ethernet-setifaceconfig-f-sys.md#setifaceconfig-1) | 设置网络接口配置信息。使用callback异步回调。 |
| [setIfaceConfig](arkts-network-ethernet-setifaceconfig-f-sys.md#setifaceconfig-2) | 设置网络接口配置信息。使用Promise异步回调。 |
<!--DelEnd-->

### 接口

| 名称 | 说明 |
| --- | --- |
| [EthernetDeviceInfos](arkts-network-ethernet-ethernetdeviceinfos-i.md) | 以太网设备信息。 |
| [EthernetIfaceConfig](arkts-network-ethernet-ethernetifaceconfig-i.md) | 以太网接口配置信息。 |
| [InterfaceStateInfo](arkts-network-ethernet-interfacestateinfo-i.md) | 监听以太网卡状态变化。 |
| [IpInfo](arkts-network-ethernet-ipinfo-i.md) | IP配置信息。 |
| [MacAddressInfo](arkts-network-ethernet-macaddressinfo-i.md) | 以太网网卡名称及MAC地址信息。 |

<!--Del-->
### 接口（系统接口）

| 名称 | 说明 |
| --- | --- |
| [InterfaceConfiguration](arkts-network-ethernet-interfaceconfiguration-i-sys.md) | 以太网连接配置网络信息。 |
<!--DelEnd-->

### 类型

| 名称 | 说明 |
| --- | --- |
| [HttpProxy](arkts-network-ethernet-httpproxy-t.md) | 网络代理配置信息。 |
| [NetAddress](arkts-network-ethernet-netaddress-t.md) | 网络地址信息。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [DeviceConnectionType](arkts-network-ethernet-deviceconnectiontype-e.md) | 以太网设备连接模式。 |
| [IPSetMode](arkts-network-ethernet-ipsetmode-e.md) | 以太网连接模式。 |
