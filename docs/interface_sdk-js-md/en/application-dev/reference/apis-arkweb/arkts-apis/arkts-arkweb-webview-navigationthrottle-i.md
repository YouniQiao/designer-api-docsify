# NavigationThrottle

```TypeScript
interface NavigationThrottle
```

Intercepts navigation requests at multiple phases. Implement this interface and call [setNavigationThrottle](arkts-arkweb-webview-webviewcontroller-c.md#setnavigationthrottle) to register it with the **Web** component. Use it to control external navigation, detect redirects, intercept downloads, or show a custom error page.

The four callbacks correspond to phases of the Chromium navigation pipeline.

| Callback | Trigger | Valid NavigationInfo fields |  
| --- | --- | --- |  
| `willStartRequest` | Navigation is about to start, for example after a link click or a change to `location.href`. | `url`, `isMainFrame`, `hasUserGesture`, `pageTransition`, `requestMethod`, `isRendererInitiated` |  
| `willRedirectRequest` | The server redirects navigation (301, 302, 307, or 308). | `url` (redirect target), `isMainFrame`, `hasUserGesture`, `isRedirect`, `pageTransition`, `requestMethod`, `isRendererInitiated`, `statusCode` |  
| `willProcessResponse` | The server response headers arrive. | `url`, `isMainFrame`, `statusCode`, `mimeType`, `contentDisposition` |  
| `willFailRequest` | Navigation fails, for example because of a network disconnect or certificate error. | `url`, `isMainFrame`, `errorCode`, `errorDescription` |

`hasUserGesture`, `pageTransition`, `requestMethod`, and `isRendererInitiated` are set in `willStartRequest` and retain their values in `willRedirectRequest` and later phases.

Each callback receives a [NavigationInfo](arkts-arkweb-webview-navigationinfo-i.md) and a [DeferThrottleCallback](arkts-arkweb-webview-deferthrottlecallback-i.md), and returns a [NavigationThrottleAction](arkts-arkweb-webview-navigationthrottleaction-e.md):  
- `PROCEED` allows navigation to continue as if no interceptor were registered.  
- `CANCEL` cancels navigation and keeps the current document.  
- `DEFER` pauses navigation. Use [DeferThrottleCallback](arkts-arkweb-webview-deferthrottlecallback-i.md) to resume or cancel it asynchronously.  
In `willFailRequest`, `DEFER` is treated as `PROCEED`.

> **NOTE:** 
> 
> - Each WebviewController can have only one active NavigationThrottle. Registering a new one replaces the previous one.
> - If a callback is not implemented or returns an invalid value such as `undefined`, the default action is `PROCEED`.
> - Callbacks run synchronously in the application process. Return promptly and use `DEFER` for time-consuming decisions.
> - Same-document navigations, such as hash changes, do not trigger these callbacks.

**Since:** 26.1.0

<!--Device-webview-interface NavigationThrottle--><!--Device-webview-interface NavigationThrottle-End-->

**System capability:** SystemCapability.Web.Webview.Core

## Modules to Import

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## willFailRequest

```TypeScript
willFailRequest(info: NavigationInfo, callback: DeferThrottleCallback): NavigationThrottleAction
```

Called when navigation fails.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationThrottle-willFailRequest(info: NavigationInfo, callback: DeferThrottleCallback): NavigationThrottleAction--><!--Device-NavigationThrottle-willFailRequest(info: NavigationInfo, callback: DeferThrottleCallback): NavigationThrottleAction-End-->

**System capability:** SystemCapability.Web.Webview.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| info | [NavigationInfo](arkts-arkweb-webview-navigationinfo-i.md) | Yes | Navigation information. `errorCode` and `errorDescription` are valid for this failure. |
| callback | [DeferThrottleCallback](arkts-arkweb-webview-deferthrottlecallback-i.md) | Yes | Asynchronous decision handle. Returning `DEFER` is treated as `PROCEED` because failed navigation cannot be deferred. The handle has no effect. |

**Return value:**

| Type | Description |
| --- | --- |
| [NavigationThrottleAction](arkts-arkweb-webview-navigationthrottleaction-e.md) | The action to take for this navigation. Return `CANCEL` to suppress the default error page. The application can display a custom error page. Return `PROCEED` to use the default failure behavior. |

## willProcessResponse

```TypeScript
willProcessResponse(info: NavigationInfo, callback: DeferThrottleCallback): NavigationThrottleAction
```

Called when the server response headers for the navigation are received.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationThrottle-willProcessResponse(info: NavigationInfo, callback: DeferThrottleCallback): NavigationThrottleAction--><!--Device-NavigationThrottle-willProcessResponse(info: NavigationInfo, callback: DeferThrottleCallback): NavigationThrottleAction-End-->

**System capability:** SystemCapability.Web.Webview.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| info | [NavigationInfo](arkts-arkweb-webview-navigationinfo-i.md) | Yes | Navigation information. `statusCode`, `mimeType`, and `contentDisposition` are valid for this response. |
| callback | [DeferThrottleCallback](arkts-arkweb-webview-deferthrottlecallback-i.md) | Yes | Asynchronous decision handle. Use it to resume or cancel navigation when the callback returns `DEFER`. |

**Return value:**

| Type | Description |
| --- | --- |
| [NavigationThrottleAction](arkts-arkweb-webview-navigationthrottleaction-e.md) | The action to take for this navigation. |

## willRedirectRequest

```TypeScript
willRedirectRequest(info: NavigationInfo, callback: DeferThrottleCallback): NavigationThrottleAction
```

Called when the server redirects the navigation.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationThrottle-willRedirectRequest(info: NavigationInfo, callback: DeferThrottleCallback): NavigationThrottleAction--><!--Device-NavigationThrottle-willRedirectRequest(info: NavigationInfo, callback: DeferThrottleCallback): NavigationThrottleAction-End-->

**System capability:** SystemCapability.Web.Webview.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| info | [NavigationInfo](arkts-arkweb-webview-navigationinfo-i.md) | Yes | Navigation information. `url` is the redirect target URL, `isRedirect` is `true`, and `statusCode` is a 3xx status code. |
| callback | [DeferThrottleCallback](arkts-arkweb-webview-deferthrottlecallback-i.md) | Yes | Asynchronous decision handle. Use it to resume or cancel navigation when the callback returns `DEFER`. |

**Return value:**

| Type | Description |
| --- | --- |
| [NavigationThrottleAction](arkts-arkweb-webview-navigationthrottleaction-e.md) | The action to take for this navigation. |

## willStartRequest

```TypeScript
willStartRequest(info: NavigationInfo, callback: DeferThrottleCallback): NavigationThrottleAction
```

Called when the navigation request is about to start.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationThrottle-willStartRequest(info: NavigationInfo, callback: DeferThrottleCallback): NavigationThrottleAction--><!--Device-NavigationThrottle-willStartRequest(info: NavigationInfo, callback: DeferThrottleCallback): NavigationThrottleAction-End-->

**System capability:** SystemCapability.Web.Webview.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| info | [NavigationInfo](arkts-arkweb-webview-navigationinfo-i.md) | Yes | Navigation information. |
| callback | [DeferThrottleCallback](arkts-arkweb-webview-deferthrottlecallback-i.md) | Yes | Asynchronous decision handle. Use it to resume or cancel navigation when the callback returns `DEFER`. |

**Return value:**

| Type | Description |
| --- | --- |
| [NavigationThrottleAction](arkts-arkweb-webview-navigationthrottleaction-e.md) | The action to take for this navigation. |
