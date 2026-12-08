# DeferThrottleCallback

```TypeScript
interface DeferThrottleCallback
```

Provides an asynchronous decision handle for the [NavigationThrottle](arkts-arkweb-webview-navigationthrottle-i.md) callbacks. Each callback receives this handle as its second parameter. When it returns [NavigationThrottleAction](arkts-arkweb-webview-navigationthrottleaction-e.md).DEFER, navigation pauses. Call `proceed()` to resume it or `cancel()` to cancel it. Use this handle for time-consuming decisions such as confirmation dialogs or cloud-side validation.

> **NOTE:** 
> 
> - The handle takes effect only while navigation is deferred. Calls outside this state are ignored without throwing an exception.
> - Only the first call on a handle takes effect. Later calls are ignored.
> - There is no built-in timeout. Navigation stays suspended until `proceed()` or `cancel()` is called or the
> **Web** component is destroyed.
> - Destroying the **Web** component invalidates the handle. Later calls are ignored without crashing.

**Since:** 26.1.0

<!--Device-webview-interface DeferThrottleCallback--><!--Device-webview-interface DeferThrottleCallback-End-->

**System capability:** SystemCapability.Web.Webview.Core

## Modules to Import

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## cancel

```TypeScript
cancel(): void
```

Cancels suspended navigation and keeps the current page document. The result is the same as returning `CANCEL` synchronously from the callback.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-DeferThrottleCallback-cancel(): void--><!--Device-DeferThrottleCallback-cancel(): void-End-->

**System capability:** SystemCapability.Web.Webview.Core

## proceed

```TypeScript
proceed(): void
```

Resumes suspended navigation from the point where it was paused. The result is the same as returning `PROCEED` synchronously from the callback.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-DeferThrottleCallback-proceed(): void--><!--Device-DeferThrottleCallback-proceed(): void-End-->

**System capability:** SystemCapability.Web.Webview.Core
