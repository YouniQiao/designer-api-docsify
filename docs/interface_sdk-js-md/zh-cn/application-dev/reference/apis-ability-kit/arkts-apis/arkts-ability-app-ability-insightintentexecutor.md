# @ohos.app.ability.InsightIntentExecutor(意图执行基类)

名发起调用后，框架负责拉起应用对应组件，并在组件生命周期中回调实现的方法，由应用完成业务逻辑并回传执行结果。该模块解决的是意图被
 应用承接并执行这一环。


## 导入模块

```TypeScript
import { InsightIntentExecutor } from '@kit.AbilityKit';
```

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [InsightIntentCancellationSignal](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md) | 系统在实现方进程中重建的取消信号代理，通过[InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md)的执行接口传入。仅对声明了可取消能力（**cancellable**为true）的意图生效，其signal实时反映本次执行的取消状态。实现方只需在执行接口内就地注册取消监听器，直接通过闭包捕获本次执行的业务上下文，无需在执行器实例上按执行维度自行维护映射表。若取消通知先于setOnCancelListener注册到达，框架会在注册时立刻补调一次监听器。监听器在本次执行期间保持注册状态，待执行结束收敛时由框架自动注销。监听器返回void；若资源清理需要异步完成，请在监听器内部启动异步清理任务，并在完成后通过[insightIntentProvider.sendExecuteResult](arkts-ability-insightintentprovider-sendexecuteresult-f.md)回传执行结果（需在系统宽限期内完成）。 |
| [InsightIntentExecutionContext](arkts-ability-app-ability-insightintentexecutor-insightintentexecutioncontext-c.md) | 框架在单次执行维度上注入的执行上下文，适用于[InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md)的执行接口、[InsightIntentEntryExecutor](arkts-ability-app-ability-insightintententryexecutor-insightintententryexecutor-c.md)的onExecute重载，以及声明了尾参的[@InsightIntentFunctionMethod](arkts-ability-app-ability-insightintentdecorator-insightintentfunctionmethod-d.md#insightintentfunctionmethod)静态方法。仅当意图声明了可取消能力（**cancellable**为true）时，框架才会创建并注入此上下文（未声明该能力的意图不会获取该实例）。声明可取消能力是开启整条按次执行能力链路的唯一开关。 |
| [InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md) | 本模块提供意图执行基类，开发者通过本模块对接端侧[意图框架](../../../application-models/insight-intent-overview.md)，[通过配置文件开发意图][configuration files](../../../application-models/insight-intent-config-development.md)实现意图的业务逻辑。 |
