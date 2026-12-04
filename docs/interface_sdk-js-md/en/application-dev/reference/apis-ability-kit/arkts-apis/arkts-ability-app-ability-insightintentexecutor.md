# @ohos.app.ability.InsightIntentExecutor(Base Class for Intent Execution)

the application side. After the system (intent invocation entry, AI entry, or another application) initiates a call by
 intent name, the framework starts the corresponding component of the application and invokes the implementation method
 during the component lifecycle. The application completes the business logic and returns the execution result. This
 module handles the link in which intents are received and executed by the application.


## Modules to Import

```TypeScript
import { InsightIntentExecutor } from '@kit.AbilityKit';
```

## Summary

### Classes

| Name | Description |
| --- | --- |
| [InsightIntentCancellationSignal](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md) | Cancellation signal proxy rebuilt by the system in the implementer process and passed to the execution entry (onExecuteXXX) of [InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md). It takes effect only for intents that declare the cancellable capability (the **cancellable** field set to **true**), and its signal reflects the cancellation state of the current execution in real time. The implementer only needs to register the cancellation listener in place within the execution entry and capture the business context of the current execution directly through the closure, without maintaining a per-execution mapping table on the executor instance. |
| [InsightIntentExecutionContext](arkts-ability-app-ability-insightintentexecutor-insightintentexecutioncontext-c.md) | Per-execution context injected by the framework. It applies to the execution entry (onExecuteXXX) of [InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md), the onExecute overloads of [InsightIntentEntryExecutor](arkts-ability-app-ability-insightintententryexecutor-insightintententryexecutor-c.md), and the static method decorated by [@InsightIntentFunctionMethod](arkts-ability-app-ability-insightintentdecorator-insightintentfunctionmethod-d.md#insightintentfunctionmethod) that declares a trailing parameter. Only when the intent declares the cancellable capability (**cancellable** set to **true**) does the framework create and inject this context (intents that do not declare the capability never receive an instance). Declaring the cancellable capability is the only switch that enables the entire per-execution capability chain. |
| [InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md) | The module provides the base class for intent execution. You can use this module to interface with the [InsightIntent framework](../../../application-models/insight-intent-overview.md) on the device side and implement intent service logic through [configuration files](../../../application-models/insight-intent-config-development.md). In addition to developing intents via configuration files, intents can also be developed using decorators. For API version 20 and later, you are advised to [develop intents using decorators](../../../application-models/insight-intent-decorator-development.md). |
