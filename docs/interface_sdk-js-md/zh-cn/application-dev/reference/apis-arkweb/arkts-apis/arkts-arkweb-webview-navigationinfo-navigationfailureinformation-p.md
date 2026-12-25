# 导航失败信息

## errorCode

```TypeScript
errorCode: WebNetErrorList
```

网络错误码。仅在willFailRequest阶段有效，其余阶段为NET_OK。详情参见[WebNetErrorList](arkts-arkweb-web-neterrorlist-webneterrorlist-e.md)。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-errorCode: WebNetErrorList--><!--Device-NavigationInfo-errorCode: WebNetErrorList-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## errorDescription

```TypeScript
errorDescription: string
```

错误描述。仅在willFailRequest阶段有效且非空，如net::ERR_INTERNET_DISCONNECTED，其余阶段为''。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-NavigationInfo-errorDescription: string--><!--Device-NavigationInfo-errorDescription: string-End-->

**系统能力：** SystemCapability.Web.Webview.Core
