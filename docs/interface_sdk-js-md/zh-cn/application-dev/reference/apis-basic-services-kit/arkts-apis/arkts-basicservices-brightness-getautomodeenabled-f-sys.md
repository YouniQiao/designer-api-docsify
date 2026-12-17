# getAutoModeEnabled（系统接口）

## 导入模块

```TypeScript
import { brightness } from '@kit.BasicServicesKit';
```

## getAutoModeEnabled

```TypeScript
function getAutoModeEnabled(): boolean
```

查询屏幕ID为0的屏幕是否使能自动亮度调节模式。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-brightness-function getAutoModeEnabled(): boolean--><!--Device-brightness-function getAutoModeEnabled(): boolean-End-->

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**系统接口：** 此接口为系统接口。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 查询结果：如果使能自动亮度调节模式，则为**true**；否则为**false**。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [4700101](../errorcode-brightness.md#4700101-连接服务失败) | Failed to connect to the service. |


## getAutoModeEnabled

```TypeScript
function getAutoModeEnabled(displayId: number): boolean
```

查询指定屏幕是否使能自动亮度调节模式。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-brightness-function getAutoModeEnabled(displayId: int): boolean--><!--Device-brightness-function getAutoModeEnabled(displayId: int): boolean-End-->

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| displayId | number | 是 | 屏幕ID。<br>取值范围：[0,10000]。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 查询结果：如果使能自动亮度调节模式，则为**true**；否则为**false**。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [4700101](../errorcode-brightness.md#4700101-连接服务失败) | Failed to connect to the service. |
