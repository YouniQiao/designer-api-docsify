# onAutoModeChangeByDisplayId（系统接口）

## 导入模块

```TypeScript
import { brightness } from '@kit.BasicServicesKit';
```

## onAutoModeChangeByDisplayId

```TypeScript
function onAutoModeChangeByDisplayId(displayId: number, callback: Callback<boolean>): void
```

注册指定屏幕自动亮度调节模式变化事件的监听器。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-brightness-function onAutoModeChangeByDisplayId(displayId: int, callback: Callback<boolean>): void--><!--Device-brightness-function onAutoModeChangeByDisplayId(displayId: int, callback: Callback<boolean>): void-End-->

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| displayId | number | 是 | 屏幕ID。<br>取值范围：[0,10000]。 |
| callback | [Callback](arkts-basicservices-base-callback-i.md)&lt;boolean&gt; | 是 | 回调函数。返回true表示自动亮度调节模式已开启；返回false表示自动亮度调节模式已关闭。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [4700101](../errorcode-brightness.md#4700101-连接服务失败) | Failed to connect to the service. |
