# InsightIntentCancellationSignal

```TypeScript
declare class InsightIntentCancellationSignal
```

Cancellation signal proxy rebuilt by the system in the implementer process and passed to the execution entry (onExecuteXXX) of [InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md). It takes effect only for intents that declare the cancellable capability (the **cancellable** field set to **true**), and its signal reflects the cancellation state of the current execution in real time. The implementer only needs to register the cancellation listener in place within the execution entry and capture the business context of the current execution directly through the closure, without maintaining a per-execution mapping table on the executor instance.

If the cancellation notification arrives before setOnCancelListener is registered, the framework immediately invokes the listener once upon registration. The listener remains registered during the current execution and is automatically unregistered by the framework when the execution converges. The listener returns void. If the resource cleanup must be completed asynchronously, start an asynchronous cleanup task within the listener and return the execution result through [insightIntentProvider.sendExecuteResult](arkts-ability-insightintentprovider-sendexecuteresult-f.md) (within the system grace period).

**Since:** 26.1.0

<!--Device-unnamed-declare class InsightIntentCancellationSignal--><!--Device-unnamed-declare class InsightIntentCancellationSignal-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## Modules to Import

```TypeScript
import { InsightIntentExecutor } from '@kit.AbilityKit';
```

## isCancelled

```TypeScript
isCancelled(): boolean
```

Checks whether the current execution has been cancelled. The flag is set by the system-side cancellation chain. Poll this method in synchronous loops where the listener cannot be delivered in time.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-InsightIntentCancellationSignal-isCancelled(): boolean--><!--Device-InsightIntentCancellationSignal-isCancelled(): boolean-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**Return value:**

| Type | Description |
| --- | --- |
| boolean | True if the current execution has been cancelled or a cancellation request has been received. |

## setOnCancelListener

```TypeScript
setOnCancelListener(listener: insightIntent.CancelListenerCallback): void
```

Registers a cancellation listener for the current execution. This should be done within the onExecuteXXX execution entry: the closure captures the business context of the current execution (order ID, task handle, etc.).

If the cancellation arrives before this call, the listener is invoked immediately upon registration. The listener remains registered until the execution converges.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-InsightIntentCancellationSignal-setOnCancelListener(listener: insightIntent.CancelListenerCallback): void--><!--Device-InsightIntentCancellationSignal-setOnCancelListener(listener: insightIntent.CancelListenerCallback): void-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| listener | [insightIntent.CancelListenerCallback](arkts-ability-insightintent-cancellistenercallback-t.md) | Yes | Cancellation listener. **reason** is used for differentiated cleanup (for example, USER_CANCELLED rolls back unfinished work and SYSTEM releases occupied resources). |
