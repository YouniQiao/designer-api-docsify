# setAutoModeEnabled（系统接口）

## 导入模块

```TypeScript
import { brightness } from '@kit.BasicServicesKit';
```

## setAutoModeEnabled

```TypeScript
function setAutoModeEnabled(enable: boolean): void
```

设置屏幕ID为0的屏幕是否使能自动亮度调节模式。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-brightness-function setAutoModeEnabled(enable: boolean): void--><!--Device-brightness-function setAutoModeEnabled(enable: boolean): void-End-->

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | boolean | 是 | 是否使能自动亮度调节模式。true表示使能自动亮度调节模式，false表示不使能。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [4700101](../errorcode-brightness.md#4700101-连接服务失败) | Failed to connect to the service. |


## setAutoModeEnabled

```TypeScript
function setAutoModeEnabled(enable: boolean, displayId: number): void
```

设置指定屏幕是否使能自动亮度调节模式。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-brightness-function setAutoModeEnabled(enable: boolean, displayId: int): void--><!--Device-brightness-function setAutoModeEnabled(enable: boolean, displayId: int): void-End-->

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | boolean | 是 | 是否使能自动亮度调节模式。true表示使能自动亮度调节模式，false表示不使能。 |
| displayId | number | 是 | 屏幕ID。<br>取值范围：[0,10000]。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [4700101](../errorcode-brightness.md#4700101-连接服务失败) | Failed to connect to the service. |
