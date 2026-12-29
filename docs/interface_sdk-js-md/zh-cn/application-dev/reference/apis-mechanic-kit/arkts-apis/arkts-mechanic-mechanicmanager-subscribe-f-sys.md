# subscribe（系统接口）

## 导入模块

```TypeScript
import { mechanicManager } from '@kit.MechanicKit';
```

## subscribe

```TypeScript
function subscribe(events: MechEventType[], callback: Callback<MechEvent>): void
```

订阅指定的具身设备事件。当已订阅的任一事件发生时触发回调。典型触发场景包括：机械设备吸附到底座（[DEVICE_ADSORBED](arkts-mechanic-mechanicmanager-mecheventtype-e-sys.md#device_adsorbed)）、机械设备从底座脱离（[DEVICE_UNADSORBED](arkts-mechanic-mechanicmanager-mecheventtype-e-sys.md#device_unadsorbed)）、机械设备在移动过程中遇到悬崖（[REACH_CLIFF](arkts-mechanic-mechanicmanager-mecheventtype-e-sys.md#reach_cliff)）、机械设备在移动过程中遇到障碍物（[REACH_OBSTACLE](arkts-mechanic-mechanicmanager-mecheventtype-e-sys.md#reach_obstacle)），以及机械设备电量过低（[LOW_POWER](arkts-mechanic-mechanicmanager-mecheventtype-e-sys.md#low_power)）。

**起始版本：** 26.0.0

<!--Device-mechanicManager-function subscribe(events: MechEventType[], callback: Callback<MechEvent>): void--><!--Device-mechanicManager-function subscribe(events: MechEventType[], callback: Callback<MechEvent>): void-End-->

**系统能力：** SystemCapability.Mechanic.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| events | [MechEventType](arkts-mechanic-mechanicmanager-mecheventtype-e-sys.md)[] | 是 | 订阅的事件列表。 |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[MechEvent](arkts-mechanic-mechanicmanager-mechevent-i-sys.md)&gt; | 是 | 当已订阅的任一事件发生时触发的回调函数，返回事件类型及对应的设备ID。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Not system application. |
| [33300001](../errorcode-mechanic.md#33300001-系统错误) | Service exception. |
| [33300002](../errorcode-mechanic.md#33300002-设备未连接) | Device not connected. |
| [33300003](../errorcode-mechanic.md#33300003-功能不支持) | Feature not supported. |

<!--Del-->
**示例**

```TypeScript
let eventsSet: Set<mechanicManager.MechEventType> = new Set();
let events = Array.from(eventsSet);
try {
  mechanicManager.subscribe(events, (event: mechanicManager.MechEvent) => {
    console.info('subscribe callback');
  });
} catch (e) {
  console.error(`Code is ${e.code}, message is ${e.message}`);
}
```

<!--DelEnd-->
