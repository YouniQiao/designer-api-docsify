# FunctionIntentDecoratorInfo

```TypeScript
declare interface FunctionIntentDecoratorInfo extends IntentDecoratorInfo
```

[@InsightIntentFunctionMethod](arkts-ability-app-ability-insightintentdecorator-insightintentfunctionmethod-d.md#insightintentfunctionmethod)装饰器的参数类型，当前全部属性均继承自[IntentDecoratorInfo](arkts-ability-app-ability-insightintentdecorator-intentdecoratorinfo-i.md)。

**继承/实现关系：** FunctionIntentDecoratorInfo extends [IntentDecoratorInfo](arkts-ability-app-ability-insightintentdecorator-intentdecoratorinfo-i.md)

**起始版本：** 20

<!--Device-unnamed-declare interface FunctionIntentDecoratorInfo extends IntentDecoratorInfo--><!--Device-unnamed-declare interface FunctionIntentDecoratorInfo extends IntentDecoratorInfo-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## 导入模块

```TypeScript
import { InsightIntentLink, InsightIntentPage, InsightIntentFunctionMethod, InsightIntentFunction, InsightIntentEntry, LinkParamCategory, InsightIntentForm, InsightIntentEntity } from '@kit.AbilityKit';
```

## cancellable

```TypeScript
cancellable?: boolean
```

声明当前意图是否支持取消执行，默认值为false。设置为**true**时，意图接入系统取消机制，支持由调用方或系统（如超时、资源受限）触发取消。若被装饰的静态方法在最后一个参数声明了InsightIntentExecutionContext类型，框架会将该签名识别为可取消感知：此尾参不纳入意图参数schema，框架在每次执行时自动注入上下文实例，方法即可通过注册setOnCancelListener或轮询isCancelled感知取消状态。未设置或设置为**false**时，意图不支持取消，框架也不会注入上下文实例。默认值：false。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-FunctionIntentDecoratorInfo-cancellable?: boolean--><!--Device-FunctionIntentDecoratorInfo-cancellable?: boolean-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## permissions

```TypeScript
permissions?: string[]
```

调用该意图所需的权限列表，为可选字段。该字段仅用于调用方查询或参考。系统不会自动校验这些权限。权限校验必须由意图提供方（服务端）实现。

**类型：** string[]

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-FunctionIntentDecoratorInfo-permissions?: string[]--><!--Device-FunctionIntentDecoratorInfo-permissions?: string[]-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core
