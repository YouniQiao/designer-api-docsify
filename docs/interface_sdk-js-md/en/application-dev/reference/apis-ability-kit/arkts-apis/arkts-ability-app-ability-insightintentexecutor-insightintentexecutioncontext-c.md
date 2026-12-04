# InsightIntentExecutionContext

```TypeScript
declare class InsightIntentExecutionContext
```

Per-execution context injected by the framework. It applies to the execution entry (onExecuteXXX) of [InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md), the onExecute overloads of [InsightIntentEntryExecutor](arkts-ability-app-ability-insightintententryexecutor-insightintententryexecutor-c.md), and the static method decorated by [@InsightIntentFunctionMethod](arkts-ability-app-ability-insightintentdecorator-insightintentfunctionmethod-d.md#insightintentfunctionmethod) that declares a trailing parameter. Only when the intent declares the cancellable capability (**cancellable** set to **true**) does the framework create and inject this context (intents that do not declare the capability never receive an instance). Declaring the cancellable capability is the only switch that enables the entire per-execution capability chain.

This class is the per-execution counterpart of [InsightIntentContext](arkts-ability-app-ability-insightintentcontext-insightintentcontext-c.md) (the latter is bound to the executor instance and shared across executions): it exposes per-execution capabilities that the executor instance itself does not expose, especially the cancellation capability.

**Since:** 26.1.0

<!--Device-unnamed-declare class InsightIntentExecutionContext--><!--Device-unnamed-declare class InsightIntentExecutionContext-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## Modules to Import

```TypeScript
import { InsightIntentExecutor } from '@kit.AbilityKit';
```

## cancellationSignal

```TypeScript
readonly cancellationSignal: InsightIntentCancellationSignal
```

Cancellation signal proxy rebuilt by the system in the implementer process. Register a cancellation listener through [setOnCancelListener](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#setoncancellistener) to receive cancellation notifications (caller/user/timeout/system); poll [isCancelled](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#iscancelled) in synchronous loops.

**Type:** [InsightIntentCancellationSignal](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-InsightIntentExecutionContext-readonly cancellationSignal: InsightIntentCancellationSignal--><!--Device-InsightIntentExecutionContext-readonly cancellationSignal: InsightIntentCancellationSignal-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core
