# NavigationInfo

```TypeScript
interface NavigationInfo
```

NavigationInfo定义[NavigationThrottle](arkts-arkweb-webview-navigationthrottle-i.md)回调收到的导航信息，仅包含导航元数据（URL、页面跳转值、帧信息、重定向状态、请求方法、HTTP头、错误信息）。各阶段赋值或更新部分字段，其余字段沿用之前阶段的取值，此前未赋值时取表中的默认值。

| 回调阶段 | 本阶段赋值或更新的字段 | 其余字段尚未赋值时的默认值 |  
| --- | --- | --- |  
| `willStartRequest` | `url`、`isMainFrame`、`hasUserGesture`、`pageTransition`、`requestMethod`、`isRendererInitiated` | `isRedirect`为`false`，`statusCode`为`0`，`errorCode`为`NET_OK`，`mimeType`、`contentDisposition`和`errorDescription`为空字符串。 |  
| `willRedirectRequest` | `url`（重定向目标）、`isMainFrame`、`hasUserGesture`、`isRedirect`（`true`）、`pageTransition`、`requestMethod`、`isRendererInitiated`、`statusCode`（3xx值） | `errorCode`为`NET_OK`，`mimeType`、`contentDisposition`和`errorDescription`为空字符串。 |  
| `willProcessResponse` | `url`、`isMainFrame`、`statusCode`、`mimeType`、`contentDisposition` | `hasUserGesture`、`isRedirect`和`isRendererInitiated`为`false`，`pageTransition`为`0`，`errorCode`为`NET_OK`，`requestMethod`和`errorDescription`为空字符串。 |  
| `willFailRequest` | `url`、`isMainFrame`、`errorCode`、`errorDescription` | `hasUserGesture`、`isRedirect`和`isRendererInitiated`为`false`，`pageTransition`和`statusCode`为`0`，`requestMethod`、`mimeType`和`contentDisposition`为空字符串。 |

**起始版本：** 26.1.0

<!--Device-webview-interface NavigationInfo--><!--Device-webview-interface NavigationInfo-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## 导入模块

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## contentDisposition

```TypeScript
contentDisposition: string
```

响应的Content-Disposition头，如attachment。仅在willProcessResponse阶段有效，可用于下载类响应的判断。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-contentDisposition: string--><!--Device-NavigationInfo-contentDisposition: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## errorCode

```TypeScript
errorCode: WebNetErrorList
```

网络错误码。仅在willFailRequest阶段有效，其余阶段为NET_OK。详情参见[WebNetErrorList](arkts-arkweb-web-neterrorlist-webneterrorlist-e.md)。

**类型：** [WebNetErrorList](arkts-arkweb-web-neterrorlist-webneterrorlist-e.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-errorCode: WebNetErrorList--><!--Device-NavigationInfo-errorCode: WebNetErrorList-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## errorDescription

```TypeScript
errorDescription: string
```

错误描述。仅在willFailRequest阶段有效且非空，如net::ERR_INTERNET_DISCONNECTED，其余阶段为''。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-errorDescription: string--><!--Device-NavigationInfo-errorDescription: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## hasUserGesture

```TypeScript
hasUserGesture: boolean
```

导航是否由用户手势（触摸、点击等真实手势）触发。通过JavaScript修改`location.href`等程序化跳转时为`false`。在`willStartRequest`阶段首次有效，后续阶段保持不变。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-hasUserGesture: boolean--><!--Device-NavigationInfo-hasUserGesture: boolean-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## isMainFrame

```TypeScript
isMainFrame: boolean
```

导航是否发生在主框架。为false时表示子框架（iframe）导航，主框架文档不变。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-isMainFrame: boolean--><!--Device-NavigationInfo-isMainFrame: boolean-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## isRedirect

```TypeScript
isRedirect: boolean
```

导航是否处于服务端重定向链中。在`willRedirectRequest`阶段首次有效，后续阶段保持不变。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-isRedirect: boolean--><!--Device-NavigationInfo-isRedirect: boolean-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## isRendererInitiated

```TypeScript
isRendererInitiated: boolean
```

导航是否由渲染进程发起。`true`表示由渲染进程发起（如点击链接或脚本重定向），`false`表示由浏览器进程发起（如通过 API 调用）。在 willStartRequest 阶段首次有效；后续阶段保持不变。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-isRendererInitiated: boolean--><!--Device-NavigationInfo-isRendererInitiated: boolean-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## mimeType

```TypeScript
mimeType: string
```

响应的MIME类型（多用途互联网邮件扩展类型），如`text/html`、`application/json`。仅在`willProcessResponse`阶段有效，可用于下载类响应的判断。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-mimeType: string--><!--Device-NavigationInfo-mimeType: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## pageTransition

```TypeScript
pageTransition: number
```

页面跳转值，由[PageTransition](arkts-arkweb-webview-pagetransition-e.md)中定义的核心类型与修饰标志按位或得到。可使用掩码常量（`CORE_MASK`、`QUALIFIER_MASK`）进行拆解。在`willStartRequest`阶段首次有效，后续阶段保持不变。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-pageTransition: number--><!--Device-NavigationInfo-pageTransition: number-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## requestMethod

```TypeScript
requestMethod: string
```

导航请求的HTTP方法，如`GET`、`POST`。在`willStartRequest`阶段首次有效，后续阶段保持不变。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-requestMethod: string--><!--Device-NavigationInfo-requestMethod: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## statusCode

```TypeScript
statusCode: number
```

响应的HTTP状态码，取值范围[100, 599]。在`willRedirectRequest`阶段为3xx重定向状态码（301/302/307/308），在`willProcessResponse`阶段为最终响应状态码。其余阶段保持之前阶段的取值，此前未赋值时为`0`。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-statusCode: number--><!--Device-NavigationInfo-statusCode: number-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## url

```TypeScript
url: string
```

导航请求的URL。在willRedirectRequest阶段为重定向目标URL；在willFailRequest阶段为失败导航的URL。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-url: string--><!--Device-NavigationInfo-url: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core
