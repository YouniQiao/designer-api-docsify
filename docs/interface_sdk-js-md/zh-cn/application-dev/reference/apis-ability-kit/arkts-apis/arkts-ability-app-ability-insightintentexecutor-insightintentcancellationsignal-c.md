# InsightIntentCancellationSignal

```TypeScript
declare class InsightIntentCancellationSignal
```

系统在实现方进程中重建的取消信号代理，通过[InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md)的执行接口传入。仅对声明了可取消能力（**cancellable**为true）的意图生效，其signal实时反映本次执行的取消状态。实现方只需在执行接口内就地注册取消监听器，直接通过闭包捕获本次执行的业务上下文，无需在执行器实例上按执行维度自行维护映射表。若取消通知先于setOnCancelListener注册到达，框架会在注册时立刻补调一次监听器。监听器在本次执行期间保持注册状态，待执行结束收敛时由框架自动注销。监听器返回void；若资源清理需要异步完成，请在监听器内部启动异步清理任务，并在完成后通过[insightIntentProvider.sendExecuteResult](arkts-ability-insightintentprovider-sendexecuteresult-f.md)回传执行结果（需在系统宽限期内完成）。

**起始版本：** 26.1.0

<!--Device-unnamed-declare class InsightIntentCancellationSignal--><!--Device-unnamed-declare class InsightIntentCancellationSignal-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## 导入模块

```TypeScript
import { InsightIntentExecutor } from '@kit.AbilityKit';
```

## isCancelled

```TypeScript
isCancelled(): boolean
```

检查本次执行是否已被取消。标志由系统侧取消链路置位。在监听器无法及时送达的同步循环中轮询本接口。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-InsightIntentCancellationSignal-isCancelled(): boolean--><!--Device-InsightIntentCancellationSignal-isCancelled(): boolean-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 若本次执行已被取消或收到取消请求则为true。 |

## setOnCancelListener

```TypeScript
setOnCancelListener(listener: insightIntent.CancelListenerCallback): void
```

为本次执行注册取消监听器。应在执行接口内注册；闭包捕获本次执行的业务上下文（订单ID、任务句柄等）；

若取消先于本调用到达，则注册时立即补调监听器。监听器在执行收敛前保持注册状态。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-InsightIntentCancellationSignal-setOnCancelListener(listener: insightIntent.CancelListenerCallback): void--><!--Device-InsightIntentCancellationSignal-setOnCancelListener(listener: insightIntent.CancelListenerCallback): void-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| listener | [insightIntent.CancelListenerCallback](arkts-ability-insightintent-cancellistenercallback-t.md) | 是 | 取消监听器。**reason**用于差异化清理（如USER_CANCELLED回滚未完成的工作、SYSTEM释放占用的资源）。 |
