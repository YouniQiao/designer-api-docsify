# DeferThrottleCallback

```TypeScript
interface DeferThrottleCallback
```

DeferThrottleCallback是[NavigationThrottle](arkts-arkweb-webview-navigationthrottle-i.md)回调返回[NavigationThrottleAction](arkts-arkweb-webview-navigationthrottleaction-e.md).DEFER后使用的异步决策句柄，作为四阶段回调的第二个参数传入。回调返回DEFER时导航挂起，应用可调用`proceed()`恢复导航或`cancel()`取消导航，适用于弹窗确认、云端校验等长耗时决策场景。

> **说明：** 
> 
> - 仅回调返回DEFER后调用有效；未处于DEFER状态时调用被安全忽略，不抛出异常。
> - 同一DeferThrottleCallback仅首次调用生效，后续调用被安全忽略。
> - DEFER无内置超时，导航持续挂起直至应用调用proceed()/cancel()或Web组件销毁。
> - Web组件销毁后句柄失效，调用被安全忽略，不会产生崩溃。

**起始版本：** 26.1.0

<!--Device-webview-interface DeferThrottleCallback--><!--Device-webview-interface DeferThrottleCallback-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## 导入模块

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## cancel

```TypeScript
cancel(): void
```

取消被挂起的导航。取消后本次导航终止，页面保持当前文档，最终结果与回调同步返回CANCEL一致。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-DeferThrottleCallback-cancel(): void--><!--Device-DeferThrottleCallback-cancel(): void-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## proceed

```TypeScript
proceed(): void
```

恢复被挂起的导航。恢复后导航从挂起点继续，最终结果与回调同步返回PROCEED一致。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-DeferThrottleCallback-proceed(): void--><!--Device-DeferThrottleCallback-proceed(): void-End-->

**系统能力：** SystemCapability.Web.Webview.Core
