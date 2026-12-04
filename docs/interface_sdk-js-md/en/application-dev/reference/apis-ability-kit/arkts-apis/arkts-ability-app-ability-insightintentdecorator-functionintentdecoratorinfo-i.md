# FunctionIntentDecoratorInfo

```TypeScript
declare interface FunctionIntentDecoratorInfo extends IntentDecoratorInfo
```

Parameter type of the [@InsightIntentFunctionMethod](arkts-ability-app-ability-insightintentdecorator-insightintentfunctionmethod-d.md#insightintentfunctionmethod) decorator. All properties inherit from [IntentDecoratorInfo](arkts-ability-app-ability-insightintentdecorator-intentdecoratorinfo-i.md).

**Inheritance/Implementation:** FunctionIntentDecoratorInfo extends [IntentDecoratorInfo](arkts-ability-app-ability-insightintentdecorator-intentdecoratorinfo-i.md)

**Since:** 20

<!--Device-unnamed-declare interface FunctionIntentDecoratorInfo extends IntentDecoratorInfo--><!--Device-unnamed-declare interface FunctionIntentDecoratorInfo extends IntentDecoratorInfo-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## Modules to Import

```TypeScript
import { InsightIntentLink, InsightIntentPage, InsightIntentFunctionMethod, InsightIntentFunction, InsightIntentEntry, LinkParamCategory, InsightIntentForm, InsightIntentEntity } from '@kit.AbilityKit';
```

## cancellable

```TypeScript
cancellable?: boolean
```

Declares whether the intent supports canceling the execution. Default value: **false**. When set to **true**, the intent is brought into the system cancellation mechanism, and its execution can be cancelled by the caller or the system (for example, timeout and resource constraints). If the decorated static method declares a last parameter of type [InsightIntentExecutionContext](arkts-ability-app-ability-insightintentexecutor-insightintentexecutioncontext-c.md), the framework recognizes the signature as cancellation-aware: the trailing parameter is not included in the intent parameter schema, and the framework injects a context instance at each execution, so that the method can perceive the cancellation state by registering setOnCancelListener or polling isCancelled. When not set or set to **false**, the intent does not support cancellation, and the framework does not inject a context instance. Default value: **false**.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-FunctionIntentDecoratorInfo-cancellable?: boolean--><!--Device-FunctionIntentDecoratorInfo-cancellable?: boolean-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## permissions

```TypeScript
permissions?: string[]
```

Optional list of permissions required to invoke this intent. This is for caller-side query/reference only. The system does not enforce these permissions automatically. Permission validation must be implemented on the intent provider (server side).

**Type:** string[]

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-FunctionIntentDecoratorInfo-permissions?: string[]--><!--Device-FunctionIntentDecoratorInfo-permissions?: string[]-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core
