# InsightIntentExecutionContext

```TypeScript
declare class InsightIntentExecutionContext
```

框架在单次执行维度上注入的执行上下文，适用于[InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md)的执行接口、[InsightIntentEntryExecutor](arkts-ability-app-ability-insightintententryexecutor-insightintententryexecutor-c.md)的onExecute重载，以及声明了尾参的[@InsightIntentFunctionMethod](arkts-ability-app-ability-insightintentdecorator-insightintentfunctionmethod-d.md#insightintentfunctionmethod)静态方法。仅当意图声明了可取消能力（**cancellable**为true）时，框架才会创建并注入此上下文（未声明该能力的意图不会获取该实例）。声明可取消能力是开启整条按次执行能力链路的唯一开关。

该类是[InsightIntentContext](arkts-ability-app-ability-insightintentcontext-insightintentcontext-c.md)在按执行维度的对应物（后者绑定在执行器实例上、跨执行共享）：提供执行器实例本身不暴露的按次执行能力，尤其是取消能力。

**起始版本：** 26.1.0

<!--Device-unnamed-declare class InsightIntentExecutionContext--><!--Device-unnamed-declare class InsightIntentExecutionContext-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## 导入模块

```TypeScript
import { InsightIntentExecutor } from '@kit.AbilityKit';
```

## cancellationSignal

```TypeScript
readonly cancellationSignal: InsightIntentCancellationSignal
```

系统在实现方进程重建的取消信号代理。通过[setOnCancelListener](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#setoncancellistener)注册取消监听器，接收取消通知（调用方/用户/超时/系统）；在同步循环中轮询[isCancelled](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#iscancelled)。

**类型：** [InsightIntentCancellationSignal](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-InsightIntentExecutionContext-readonly cancellationSignal: InsightIntentCancellationSignal--><!--Device-InsightIntentExecutionContext-readonly cancellationSignal: InsightIntentCancellationSignal-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core
