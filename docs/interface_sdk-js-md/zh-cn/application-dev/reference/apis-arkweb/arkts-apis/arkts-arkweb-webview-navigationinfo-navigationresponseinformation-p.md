# 导航响应信息

## statusCode

```TypeScript
statusCode: number
```

响应的HTTP状态码，取值范围[100, 599]。在`willRedirectRequest`阶段为3xx重定向状态码（301/302/307/308），在`willProcessResponse`阶段为最终响应状态码。其余阶段保持之前阶段的取值，此前未赋值时为`0`。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-statusCode: number--><!--Device-NavigationInfo-statusCode: number-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## mimeType

```TypeScript
mimeType: string
```

响应的MIME类型（多用途互联网邮件扩展类型），如`text/html`、`application/json`。仅在`willProcessResponse`阶段有效，可用于下载类响应的判断。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-mimeType: string--><!--Device-NavigationInfo-mimeType: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## contentDisposition

```TypeScript
contentDisposition: string
```

响应的Content-Disposition头，如attachment。仅在willProcessResponse阶段有效，可用于下载类响应的判断。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-contentDisposition: string--><!--Device-NavigationInfo-contentDisposition: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core
