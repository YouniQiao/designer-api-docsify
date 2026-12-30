# @ohos.distributed.softbusBase(This module provides the capabilities for device perception and near-field cross-device data transmission.)

**softbusBase**模块提供设备感知的API，包括启动感知和停止感知广播、启动和停止感知扫描、广告主切换到高频、获取发现的设备列表。通过这些API，系统应用程序可以在感知广告中携带自定义负载以唤醒周围的协作设备，也可以通过扫描发现周围的感知设备。该模块还提供近场跨设备数据传输的API。设备成功连接后（使用同一账号并开启蓝牙），系统应用程序可以通过Wi-Fi、蓝牙或其他通信模式在设备之间建立连接，实现跨设备数据（字节）传输。

**起始版本：** 26.0.1

<!--Device-unnamed-declare namespace softbusBase--><!--Device-unnamed-declare namespace softbusBase-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { softbusBase } from '@kit.DistributedServiceKit';
```

## 汇总

<!--Del-->
### 函数（系统接口）

| 名称 | 说明 |
| --- | --- |
| [close](arkts-distributedservice-softbusbase-close-f-sys.md#close-1) | 断开与指定socket的连接。 |
| [connect](arkts-distributedservice-softbusbase-connect-f-sys.md#connect-1) | 使用指定的连接选项通过socket连接到另一台设备。 |
| [createSocket](arkts-distributedservice-softbusbase-createsocket-f-sys.md#createsocket-1) | 根据提供的信息初始化连接socket。 |
| [getPerceptionDeviceList](arkts-distributedservice-softbusbase-getperceptiondevicelist-f-sys.md#getperceptiondevicelist-1) | 获取感知扫描发现的设备列表。在调用该接口之前，请先调用[startPerceptionScan](arkts-distributedservice-softbusbase-startperceptionscan-f-sys.md)开始扫描。调用[stopPerceptionScan](arkts-distributedservice-softbusbase-stopperceptionscan-f-sys.md)停止扫描后，已发现设备列表将被清除。如果未发现任何设备，或在调用[startPerceptionScan](arkts-distributedservice-softbusbase-startperceptionscan-f-sys.md)之前，返回空数组。 |
| [listen](arkts-distributedservice-softbusbase-listen-f-sys.md#listen-1) | 接受连接请求并准备连接环境。 |
| [offClose](arkts-distributedservice-softbusbase-offclose-f-sys.md#offclose-1) | 取消注册断开连接事件的回调。 |
| [offConnect](arkts-distributedservice-softbusbase-offconnect-f-sys.md#offconnect-1) | 取消注册连接事件的回调。 |
| [offReceiveBytes](arkts-distributedservice-softbusbase-offreceivebytes-f-sys.md#offreceivebytes-1) | 取消注册接收字节数据事件的回调。 |
| [onClose](arkts-distributedservice-softbusbase-onclose-f-sys.md#onclose-1) | 注册断开连接事件的回调。 |
| [onConnect](arkts-distributedservice-softbusbase-onconnect-f-sys.md#onconnect-1) | 注册连接事件的回调。 |
| [onReceiveBytes](arkts-distributedservice-softbusbase-onreceivebytes-f-sys.md#onreceivebytes-1) | 注册接收字节数据事件的回调。 |
| [sendBytes](arkts-distributedservice-softbusbase-sendbytes-f-sys.md#sendbytes-1) | 通过指定的socket发送字节数据。 |
| [setPerceptionAdvHighFreq](arkts-distributedservice-softbusbase-setperceptionadvhighfreq-f-sys.md#setperceptionadvhighfreq-1) | 将活跃感知广播切换为高频，持续10s。高频期到期后，广播会自动恢复到之前的频率。自定义负载可以同时更新。 |
| [startPerceptionAdv](arkts-distributedservice-softbusbase-startperceptionadv-f-sys.md#startperceptionadv-1) | 启动感知广播或更新当前所有者的广告中携带的自定义负载。广播开始，周围正在扫描的设备可以发现当前设备。 |
| [startPerceptionScan](arkts-distributedservice-softbusbase-startperceptionscan-f-sys.md#startperceptionscan-1) | 开始对当前owner进行感知扫描。启动扫描后，周围广播的设备可以被发现。发现的设备可以通过调用[getPerceptionDeviceList](arkts-distributedservice-softbusbase-getperceptiondevicelist-f-sys.md)获取。 |
| [stopPerceptionAdv](arkts-distributedservice-softbusbase-stopperceptionadv-f-sys.md#stopperceptionadv-1) | 停止当前所有者的感知广播。停止广播后，周边设备将无法通过扫描发现当前设备。 |
| [stopPerceptionScan](arkts-distributedservice-softbusbase-stopperceptionscan-f-sys.md#stopperceptionscan-1) | 停止感知扫描，清除当前所有者的已发现设备列表。停止扫描后，以前发现的设备列表将被清除，并且无法再通过调用[getPerceptionDeviceList](arkts-distributedservice-softbusbase-getperceptiondevicelist-f-sys.md)获取。 |
<!--DelEnd-->

<!--Del-->
### 接口（系统接口）

| 名称 | 说明 |
| --- | --- |
| [ConnectionConfig](arkts-distributedservice-softbusbase-connectionconfig-i-sys.md) | 连接选项键值对。 |
| [EventCallbackInfo](arkts-distributedservice-softbusbase-eventcallbackinfo-i-sys.md) | 事件回调信息。 |
| [PeerSocketInfo](arkts-distributedservice-softbusbase-peersocketinfo-i-sys.md) | 对端socket信息。 |
| [PerceptionDeviceInfo](arkts-distributedservice-softbusbase-perceptiondeviceinfo-i-sys.md) | 定义感知扫描发现的设备信息，包括设备类型、设备ID、自定义广告中携带的数据。 |
| [SocketInfo](arkts-distributedservice-softbusbase-socketinfo-i-sys.md) | 会话信息。 |
<!--DelEnd-->

<!--Del-->
### 枚举（系统接口）

| 名称 | 说明 |
| --- | --- |
| [PerceptionCycle](arkts-distributedservice-softbusbase-perceptioncycle-e-sys.md) | 定义感知扫描的保活周期级别。级别越高，保活周期越短。 |
| [PerceptionType](arkts-distributedservice-softbusbase-perceptiontype-e-sys.md) | 定义感知业务类型。 |
| [QosType](arkts-distributedservice-softbusbase-qostype-e-sys.md) | 服务质量（QoS）类型。 |
| [TransDataType](arkts-distributedservice-softbusbase-transdatatype-e-sys.md) | 传输数据类型。 |
<!--DelEnd-->
