# NavigationFailureInformation

## errorCode

```TypeScript
errorCode: WebNetErrorList
```

Network error code. Valid only in `willFailRequest`. In all other phases it is `NET_OK`. For details, see [WebNetErrorList](arkts-arkweb-web-neterrorlist-webneterrorlist-e.md).

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-errorCode: WebNetErrorList--><!--Device-NavigationInfo-errorCode: WebNetErrorList-End-->

**System capability:** SystemCapability.Web.Webview.Core

## errorDescription

```TypeScript
errorDescription: string
```

Error description. It is valid and non-empty only in `willFailRequest`, for example `net::ERR_INTERNET_DISCONNECTED`. It is an empty string in all other phases.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-errorDescription: string--><!--Device-NavigationInfo-errorDescription: string-End-->

**System capability:** SystemCapability.Web.Webview.Core
