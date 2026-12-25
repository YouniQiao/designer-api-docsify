# NavigationResponseInformation

## statusCode

```TypeScript
statusCode: number
```

HTTP response status code, in the range [100, 599]. In `willRedirectRequest`, it is a 3xx redirect status code (301, 302, 307, or 308). In `willProcessResponse`, it is the final response status code. In other phases, it retains its previous value and defaults to `0` if it has yet to be set.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-statusCode: number--><!--Device-NavigationInfo-statusCode: number-End-->

**System capability:** SystemCapability.Web.Webview.Core

## mimeType

```TypeScript
mimeType: string
```

MIME (Multipurpose Internet Mail Extensions) type of the response, such as `text/html` or `application/json`. Valid only in `willProcessResponse`. It can help identify download responses.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-mimeType: string--><!--Device-NavigationInfo-mimeType: string-End-->

**System capability:** SystemCapability.Web.Webview.Core

## contentDisposition

```TypeScript
contentDisposition: string
```

Content-Disposition header of the response, such as `attachment`. Valid only in `willProcessResponse`. It can help identify download responses.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationInfo-contentDisposition: string--><!--Device-NavigationInfo-contentDisposition: string-End-->

**System capability:** SystemCapability.Web.Webview.Core
