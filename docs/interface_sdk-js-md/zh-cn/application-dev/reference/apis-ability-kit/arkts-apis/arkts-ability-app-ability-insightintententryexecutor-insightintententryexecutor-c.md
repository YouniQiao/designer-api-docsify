# InsightIntentEntryExecutor

```TypeScript
declare class InsightIntentEntryExecutor<T>
```

本模块提供[@InsightIntentEntry](../../../reference/apis-ability-kit/js-apis-app-ability-InsightIntentDecorator.md#insightintententry)装饰器的意图执行基类，必须与@InsightIntentEntry装饰器联合使用。开发者需要在继承该基类的子类中，实现[onExecute()](#onexecute)意图执行回调，并使用@ InsightIntentEntry装饰器来装饰子类。

**起始版本：** 20

<!--Device-unnamed-declare class InsightIntentEntryExecutor<T>--><!--Device-unnamed-declare class InsightIntentEntryExecutor<T>-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## 导入模块

```TypeScript
import { InsightIntentEntryExecutor } from '@kit.AbilityKit';
```

## onExecute

```TypeScript
onExecute(): Promise<insightIntent.IntentResult<T>>
```

当AI入口触发意图执行时，系统拉起绑定的Ability组件，触发回调，开发者在此实现意图操作。使用Promise异步回调。

**起始版本：** 20

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本20开始，该接口支持在原子化服务中使用。

<!--Device-InsightIntentEntryExecutor-onExecute(): Promise<insightIntent.IntentResult<T>>--><!--Device-InsightIntentEntryExecutor-onExecute(): Promise<insightIntent.IntentResult<T>>-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.AbilityCore

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;[insightIntent.IntentResult](arkts-ability-insightintent-intentresult-i.md)&lt;T&gt;&gt; | Promise对象。返回[insightIntent.IntentResult<T>](arkts-ability-insightintent-intentresult-i.md)对象，表示意图执行结果。 |

## onExecute

```TypeScript
onExecute(executionContext: InsightIntentExecutionContext): Promise<insightIntent.IntentResult<T>>
```

当AI入口触发意图执行时，系统拉起绑定的Ability组件并触发本回调，同时传入按次隔离的执行上下文。子类应重写本重载以接收取消通知（包括调用方取消、用户取消、超时或系统取消），并建议方法内部通过该上下文注册取消监听器（利用闭包捕获本次执行的业务上下文）。**触发与注入条件**：仅当意图在[EntryIntentDecoratorInfo](arkts-ability-app-ability-insightintentdecorator-entryintentdecoratorinfo-i.md)中声明了可取消能力（**cancellable**为true）时，系统才会在实现方进程重建并注入executionContext，同时该意图纳入取消链路。无论取消源自调用方（通过insightIntentDriver.execute并经ExecuteParam.cancellationSignal传入CancellationSignal）还是系统侧（如超时或资源约束），上下文中的cancellationSignal都会同步反映取消状态并触发监听器。若子类未重写本重载，默认实现会自动回退到无上下文版本的[onExecute](#onexecute)，存量代码可正常兼容运行（仅不感知取消状态）。若意图未声明可取消能力，系统不会注入执行上下文，而是直接调用无参的[onExecute](#onexecute)入口。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-InsightIntentEntryExecutor-onExecute(executionContext: InsightIntentExecutionContext): Promise<insightIntent.IntentResult<T>>--><!--Device-InsightIntentEntryExecutor-onExecute(executionContext: InsightIntentExecutionContext): Promise<insightIntent.IntentResult<T>>-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.AbilityCore

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| executionContext | [InsightIntentExecutionContext](arkts-ability-app-ability-insightintentexecutor-insightintentexecutioncontext-c.md) | 是 | 系统在实现方进程重建的按次执行上下文，仅当意图声明了可取消能力时注入。通过setOnCancelListener注册取消监听器，接收取消通知（调用方/用户/超时/系统）；在同步循环中轮询isCancelled。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;[insightIntent.IntentResult](arkts-ability-insightintent-intentresult-i.md)&lt;T&gt;&gt; | Promise对象。返回insightIntent.IntentResult<T>。表示意图执行结果。 |

## context

```TypeScript
context: InsightIntentContext
```

表示意图执行上下文。

**类型：** [InsightIntentContext](arkts-ability-app-ability-insightintentcontext-insightintentcontext-c.md)

**起始版本：** 20

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本20开始，该接口支持在原子化服务中使用。

<!--Device-InsightIntentEntryExecutor-context: InsightIntentContext--><!--Device-InsightIntentEntryExecutor-context: InsightIntentContext-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## executeMode

```TypeScript
executeMode: insightIntent.ExecuteMode
```

表示意图执行模式。即拉起绑定的Ability组件时支持的执行模式。

**类型：** [insightIntent.ExecuteMode](arkts-ability-insightintent-executemode-e.md)

**起始版本：** 20

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本20开始，该接口支持在原子化服务中使用。

<!--Device-InsightIntentEntryExecutor-executeMode: insightIntent.ExecuteMode--><!--Device-InsightIntentEntryExecutor-executeMode: insightIntent.ExecuteMode-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## uiExtensionSession

```TypeScript
uiExtensionSession?: UIExtensionContentSession
```

表示UIExtensionContentSession实例对象，和[onSessionCreate](arkts-ability-app-ability-uiextensionability-uiextensionability-c.md#onsessioncreate)接口的UIExtensionContentSession实例是同一个，可用于加载意图执行的页面。仅当executeMode字段取值为UI_EXTENSION_ABILITY（即意图执行需要拉起UIExtensionAbility时），该属性生效。

**类型：** [UIExtensionContentSession](arkts-ability-app-ability-uiextensioncontentsession-uiextensioncontentsession-c.md)

**起始版本：** 20

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本20开始，该接口支持在原子化服务中使用。

<!--Device-InsightIntentEntryExecutor-uiExtensionSession?: UIExtensionContentSession--><!--Device-InsightIntentEntryExecutor-uiExtensionSession?: UIExtensionContentSession-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## windowStage

```TypeScript
windowStage?: window.WindowStage
```

表示windowStage实例对象，和[onWindowStageCreate](arkts-ability-app-ability-uiability-uiability-c.md#onwindowstagecreate)接口的windowStage实例是同一个，可用于加载意图执行的页面。仅当executeMode字段取值为UI_ABILITY_FOREGROUND（即意图执行需要将UIAbility显示在前台时），该属性生效。

**类型：** [window.WindowStage](../../apis-arkui/arkts-apis/arkts-arkui-window-windowstage-i.md)

**起始版本：** 20

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本20开始，该接口支持在原子化服务中使用。

<!--Device-InsightIntentEntryExecutor-windowStage?: window.WindowStage--><!--Device-InsightIntentEntryExecutor-windowStage?: window.WindowStage-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core
