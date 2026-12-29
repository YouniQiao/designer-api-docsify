# on

## 导入模块

```TypeScript
import { mechanicManager } from '@kit.MechanicKit';
```

## on('attachStateChange')

```TypeScript
function on(type: 'attachStateChange', callback: Callback<AttachStateChangeInfo>): void
```

注册连接状态变化事件的回调监听，等待连接状态变化。使用callback异步回调。

**起始版本：** 20

<!--Device-mechanicManager-function on(type: 'attachStateChange', callback: Callback<AttachStateChangeInfo>): void--><!--Device-mechanicManager-function on(type: 'attachStateChange', callback: Callback<AttachStateChangeInfo>): void-End-->

**系统能力：** SystemCapability.Mechanic.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | 'attachStateChange' | 是 | 注册监听事件的类型。取值为：'attachStateChange'。 |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[AttachStateChangeInfo](arkts-mechanic-mechanicmanager-attachstatechangeinfo-i.md)&gt; | 是 | 回调函数，返回机械体设备连接变化信息。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [33300001](../errorcode-mechanic.md#33300001-系统错误) | Service exception. |

**示例**

```TypeScript
// 判断当前设备是否支持对特定设备类型的机械体设备控制（isControlSupported()接口API起始版本：26.0.0）
let isSupported: boolean = mechanicManager.isControlSupported();
if (!isSupported) {
  console.info('The control function is not supported.');
  return;
}
// 定义连接状态变化回调函数，result为设备连接状态变化信息
let callback = (result: mechanicManager.AttachStateChangeInfo) => {
  console.info(`'callback result:' ${result}`);
};

// 打印日志，表示开始注册监听
console.info('Register');
// 注册"attachStateChange"事件监听，当设备连接状态变化时触发callback回调
mechanicManager.on("attachStateChange", callback);
// 打印日志，表示注册监听成功
console.info('Succeeded in registering callback.');
```


## on('trackingStateChange')

```TypeScript
function on(type: 'trackingStateChange', callback: Callback<TrackingEventInfo>): void
```

注册摄像头跟踪状态变化事件的回调监听。当摄像头跟踪状态发生变化时（例如：用户启用摄像头跟踪，取值为TrackingEvent.CAMERA_TRACKING_USER_ENABLED；用户禁用摄像头跟踪，取值为TrackingEvent.CAMERA_TRACKING_USER_DISABLED；摄像头跟踪构图变更，取值为TrackingEvent.CAMERA_TRACKING_LAYOUT_CHANGED）在状态变化完成后执行回调，返回本次跟踪事件信息。使用callback异步回调。

**起始版本：** 20

<!--Device-mechanicManager-function on(type: 'trackingStateChange', callback: Callback<TrackingEventInfo>): void--><!--Device-mechanicManager-function on(type: 'trackingStateChange', callback: Callback<TrackingEventInfo>): void-End-->

**系统能力：** SystemCapability.Mechanic.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | 'trackingStateChange' | 是 | 注册监听事件的类型。取值为：'trackingStateChange'。 |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[TrackingEventInfo](arkts-mechanic-mechanicmanager-trackingeventinfo-i.md)&gt; | 是 | 回调函数，在摄像头跟踪状态变化完成后调用，返回跟踪事件信息。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [33300001](../errorcode-mechanic.md#33300001-系统错误) | Service exception. |

**示例**

```TypeScript
// 判断当前设备是否支持对特定设备类型的机械体设备控制（isControlSupported()接口API起始版本：26.0.0）
let isSupported: boolean = mechanicManager.isControlSupported();
if (!isSupported) {
  console.info('The control function is not supported.');
  return;
}
// 定义跟踪状态变化回调函数，result为跟踪事件信息
let callback = (result: mechanicManager.TrackingEventInfo) => {
  console.info(`'callback result:' ${result}`);
};

console.info('Register');
// 注册"trackingStateChange"事件监听，当跟踪状态变化时触发callback回调
mechanicManager.on("trackingStateChange", callback);
console.info('Succeeded in registering callback.');
```
