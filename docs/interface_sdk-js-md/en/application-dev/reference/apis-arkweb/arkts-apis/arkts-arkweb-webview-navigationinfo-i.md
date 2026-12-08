# NavigationInfo

```TypeScript
interface NavigationInfo
```

Navigation information passed to the [NavigationThrottle](arkts-arkweb-webview-navigationthrottle-i.md) callbacks. It contains only navigation metadata (URL, page transition, frame information, redirect state, request method, HTTP headers, and error information). Each phase sets or updates specific fields. Other fields retain their previous values or use the defaults below if they have yet to be set.

| Callback phase | Fields set or updated | Defaults for other fields when unset |  
| --- | --- | --- |  
| `willStartRequest` | `url`, `isMainFrame`, `hasUserGesture`, `pageTransition`, `requestMethod`, `isRendererInitiated` | `isRedirect` is `false`. `statusCode` is `0`. `errorCode` is `NET_OK`. `mimeType`, `contentDisposition`, and `errorDescription` are empty strings. |  
| `willRedirectRequest` | `url` (redirect target), `isMainFrame`, `hasUserGesture`, `isRedirect` (`true`), `pageTransition`, `requestMethod`, `isRendererInitiated`, `statusCode` (3xx) | `errorCode` is `NET_OK`. `mimeType`, `contentDisposition`, and `errorDescription` are empty strings. |  
| `willProcessResponse` | `url`, `isMainFrame`, `statusCode`, `mimeType`, `contentDisposition` | `hasUserGesture`, `isRedirect`, and `isRendererInitiated` are `false`. `pageTransition` is `0`. `errorCode` is `NET_OK`. `requestMethod` and `errorDescription` are empty strings. |  
| `willFailRequest` | `url`, `isMainFrame`, `errorCode`, `errorDescription` | `hasUserGesture`, `isRedirect`, and `isRendererInitiated` are `false`. `pageTransition` and `statusCode` are `0`. `requestMethod`, `mimeType`, and `contentDisposition` are empty strings. |

**Since:** 26.1.0

<!--Device-webview-interface NavigationInfo--><!--Device-webview-interface NavigationInfo-End-->

**System capability:** SystemCapability.Web.Webview.Core

## Modules to Import

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## contentDisposition

```TypeScript
contentDisposition: string
```

Content-Disposition header of the response, such as `attachment`. Valid only in `willProcessResponse`. It can help identify download responses.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-contentDisposition: string--><!--Device-NavigationInfo-contentDisposition: string-End-->

**System capability:** SystemCapability.Web.Webview.Core

## errorCode

```TypeScript
errorCode: WebNetErrorList
```

Network error code. Valid only in `willFailRequest`. In all other phases it is `NET_OK`. For details, see [WebNetErrorList](arkts-arkweb-web-neterrorlist-webneterrorlist-e.md).

**Type:** [WebNetErrorList](arkts-arkweb-web-neterrorlist-webneterrorlist-e.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-errorCode: WebNetErrorList--><!--Device-NavigationInfo-errorCode: WebNetErrorList-End-->

**System capability:** SystemCapability.Web.Webview.Core

## errorDescription

```TypeScript
errorDescription: string
```

Error description. It is valid and non-empty only in `willFailRequest`, for example `net::ERR_INTERNET_DISCONNECTED`. It is an empty string in all other phases.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-errorDescription: string--><!--Device-NavigationInfo-errorDescription: string-End-->

**System capability:** SystemCapability.Web.Webview.Core

## hasUserGesture

```TypeScript
hasUserGesture: boolean
```

Whether navigation is triggered by a user gesture, such as a touch or click. It is `false` for programmatic navigation, such as changing `location.href` in JavaScript. The value first becomes valid in `willStartRequest` and carries forward to later phases.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-hasUserGesture: boolean--><!--Device-NavigationInfo-hasUserGesture: boolean-End-->

**System capability:** SystemCapability.Web.Webview.Core

## isMainFrame

```TypeScript
isMainFrame: boolean
```

Whether navigation occurs in the main frame. If `false`, navigation occurs in a subframe (iframe), and the main frame document remains unchanged.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-isMainFrame: boolean--><!--Device-NavigationInfo-isMainFrame: boolean-End-->

**System capability:** SystemCapability.Web.Webview.Core

## isRedirect

```TypeScript
isRedirect: boolean
```

Whether navigation is in a server redirect chain. The value first becomes valid in `willRedirectRequest` and carries forward to later phases.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-isRedirect: boolean--><!--Device-NavigationInfo-isRedirect: boolean-End-->

**System capability:** SystemCapability.Web.Webview.Core

## isRendererInitiated

```TypeScript
isRendererInitiated: boolean
```

Whether navigation is initiated by the rendering process. `true` indicates the renderer process, for example after a link click or script redirect. `false` indicates the browser process, for example when the application calls a navigation API. The value first becomes valid in `willStartRequest` and carries forward to later phases.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-isRendererInitiated: boolean--><!--Device-NavigationInfo-isRendererInitiated: boolean-End-->

**System capability:** SystemCapability.Web.Webview.Core

## mimeType

```TypeScript
mimeType: string
```

MIME (Multipurpose Internet Mail Extensions) type of the response, such as `text/html` or `application/json`. Valid only in `willProcessResponse`. It can help identify download responses.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-mimeType: string--><!--Device-NavigationInfo-mimeType: string-End-->

**System capability:** SystemCapability.Web.Webview.Core

## pageTransition

```TypeScript
pageTransition: number
```

Page transition value obtained by bitwise ORing the core type and modifier flags defined in [PageTransition](arkts-arkweb-webview-pagetransition-e.md). Use `CORE_MASK` and `QUALIFIER_MASK` to extract the core type and modifier flags. The value first becomes valid in `willStartRequest` and carries forward to later phases.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-pageTransition: number--><!--Device-NavigationInfo-pageTransition: number-End-->

**System capability:** SystemCapability.Web.Webview.Core

## requestMethod

```TypeScript
requestMethod: string
```

HTTP method of the navigation request, such as `GET` and `POST`. The value first becomes valid in `willStartRequest` and carries forward to later phases.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-requestMethod: string--><!--Device-NavigationInfo-requestMethod: string-End-->

**System capability:** SystemCapability.Web.Webview.Core

## statusCode

```TypeScript
statusCode: number
```

HTTP response status code, in the range [100, 599]. In `willRedirectRequest`, it is a 3xx redirect status code (301, 302, 307, or 308). In `willProcessResponse`, it is the final response status code. In other phases, it retains its previous value and defaults to `0` if it has yet to be set.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-statusCode: number--><!--Device-NavigationInfo-statusCode: number-End-->

**System capability:** SystemCapability.Web.Webview.Core

## url

```TypeScript
url: string
```

URL of the navigation request. In `willRedirectRequest`, it is the redirect target URL. In `willFailRequest`, it is the URL of the failed navigation.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-url: string--><!--Device-NavigationInfo-url: string-End-->

**System capability:** SystemCapability.Web.Webview.Core
