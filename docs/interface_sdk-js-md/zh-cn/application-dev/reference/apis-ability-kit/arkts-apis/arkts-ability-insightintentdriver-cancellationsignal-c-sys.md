# CancellationSignal（系统接口）

```TypeScript
class CancellationSignal
```

取消信号，用于主动取消正在执行中的意图。调用方创建实例后，通过[ExecuteParam.cancellationSignal](arkts-ability-insightintentdriver-executeparam-i-sys.md#cancellationsignal)传入insightIntentDriver.execute，即可在后续调用cancel()方法取消该次执行。cancel()方法具有幂等性（仅首次调用生效），返回void且不会抛出异常。若绑定的执行任务不存在或已结束，调用cancel()将执行静默空操作(no-op)；最终执行结果一律通过execute()返回的Promise收敛（取消完成后，Promise会以错误码16000139拒绝）。

**起始版本：** 26.1.0

<!--Device-insightIntentDriver-class CancellationSignal--><!--Device-insightIntentDriver-class CancellationSignal-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { insightIntentDriver } from '@kit.AbilityKit';
```

## cancel

```TypeScript
cancel(): void
```

取消与当前信号绑定的执行中意图（若存在）。调用本方法会立即置位本地取消标志（无需等待IPC往返，调用后isCancelled()会立刻返回true），随后向系统提交取消请求，系统将沿用与超时相同的取消链路进行处理。本方法在取消请求提交后即可返回，不会阻塞等待实现方完成资源清理。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-CancellationSignal-cancel(): void--><!--Device-CancellationSignal-cancel(): void-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |

## constructor

```TypeScript
constructor()
```

创建一个CancellationSignal实例。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-CancellationSignal-constructor()--><!--Device-CancellationSignal-constructor()-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |

## isCancelled

```TypeScript
isCancelled(): boolean
```

检查本信号是否已被取消。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-CancellationSignal-isCancelled(): boolean--><!--Device-CancellationSignal-isCancelled(): boolean-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 若cancel()已被调用则为true。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
