# NavigationRequestInformation

## url

```TypeScript
url: string
```

URL of the navigation request. In `willRedirectRequest`, it is the redirect target URL. In `willFailRequest`, it is the URL of the failed navigation.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-url: string--><!--Device-NavigationInfo-url: string-End-->

**System capability:** SystemCapability.Web.Webview.Core

## pageTransition

```TypeScript
pageTransition: number
```

Page transition value obtained by bitwise ORing the core type and modifier flags defined in [PageTransition](arkts-arkweb-webview-pagetransition-e.md). Use `CORE_MASK` and `QUALIFIER_MASK` to extract the core type and modifier flags. The value first becomes valid in `willStartRequest` and carries forward to later phases.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-pageTransition: number--><!--Device-NavigationInfo-pageTransition: number-End-->

**System capability:** SystemCapability.Web.Webview.Core

## isMainFrame

```TypeScript
isMainFrame: boolean
```

Whether navigation occurs in the main frame. If `false`, navigation occurs in a subframe (iframe), and the main frame document remains unchanged.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-isMainFrame: boolean--><!--Device-NavigationInfo-isMainFrame: boolean-End-->

**System capability:** SystemCapability.Web.Webview.Core

## hasUserGesture

```TypeScript
hasUserGesture: boolean
```

Whether navigation is triggered by a user gesture, such as a touch or click. It is `false` for programmatic navigation, such as changing `location.href` in JavaScript. The value first becomes valid in `willStartRequest` and carries forward to later phases.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-hasUserGesture: boolean--><!--Device-NavigationInfo-hasUserGesture: boolean-End-->

**System capability:** SystemCapability.Web.Webview.Core

## isRedirect

```TypeScript
isRedirect: boolean
```

Whether navigation is in a server redirect chain. The value first becomes valid in `willRedirectRequest` and carries forward to later phases.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-isRedirect: boolean--><!--Device-NavigationInfo-isRedirect: boolean-End-->

**System capability:** SystemCapability.Web.Webview.Core

## requestMethod

```TypeScript
requestMethod: string
```

HTTP method of the navigation request, such as `GET` and `POST`. The value first becomes valid in `willStartRequest` and carries forward to later phases.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-requestMethod: string--><!--Device-NavigationInfo-requestMethod: string-End-->

**System capability:** SystemCapability.Web.Webview.Core

## isRendererInitiated

```TypeScript
isRendererInitiated: boolean
```

Whether navigation is initiated by the rendering process. `true` indicates the renderer process, for example after a link click or script redirect. `false` indicates the browser process, for example when the application calls a navigation API. The value first becomes valid in `willStartRequest` and carries forward to later phases.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-isRendererInitiated: boolean--><!--Device-NavigationInfo-isRendererInitiated: boolean-End-->

**System capability:** SystemCapability.Web.Webview.Core
