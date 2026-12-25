# 导航请求信息

## url

```TypeScript
url: string
```

导航请求的URL。在willRedirectRequest阶段为重定向目标URL；在willFailRequest阶段为失败导航的URL。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-url: string--><!--Device-NavigationInfo-url: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## isMainFrame

```TypeScript
isMainFrame: boolean
```

导航是否发生在主框架。为false时表示子框架（iframe）导航，主框架文档不变。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-isMainFrame: boolean--><!--Device-NavigationInfo-isMainFrame: boolean-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## hasUserGesture

```TypeScript
hasUserGesture: boolean
```

导航是否由用户手势（触摸、点击等真实手势）触发。通过JavaScript修改`location.href`等程序化跳转时为`false`。在`willStartRequest`阶段首次有效，后续阶段保持不变。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-hasUserGesture: boolean--><!--Device-NavigationInfo-hasUserGesture: boolean-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## isRedirect

```TypeScript
isRedirect: boolean
```

导航是否处于服务端重定向链中。在`willRedirectRequest`阶段首次有效，后续阶段保持不变。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-isRedirect: boolean--><!--Device-NavigationInfo-isRedirect: boolean-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## pageTransition

```TypeScript
pageTransition: number
```

页面跳转值，由[PageTransition](arkts-arkweb-webview-pagetransition-e.md)中定义的核心类型与修饰标志按位或得到。可使用掩码常量（`CORE_MASK`、`QUALIFIER_MASK`）进行拆解。在`willStartRequest`阶段首次有效，后续阶段保持不变。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-pageTransition: number--><!--Device-NavigationInfo-pageTransition: number-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## requestMethod

```TypeScript
requestMethod: string
```

导航请求的HTTP方法，如`GET`、`POST`。在`willStartRequest`阶段首次有效，后续阶段保持不变。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-requestMethod: string--><!--Device-NavigationInfo-requestMethod: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## isRendererInitiated

```TypeScript
isRendererInitiated: boolean
```

导航是否由渲染进程发起。`true`表示由渲染进程发起（如点击链接或脚本重定向），`false`表示由浏览器进程发起（如通过 API 调用）。在 willStartRequest 阶段首次有效；后续阶段保持不变。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-isRendererInitiated: boolean--><!--Device-NavigationInfo-isRendererInitiated: boolean-End-->

**系统能力：** SystemCapability.Web.Webview.Core
