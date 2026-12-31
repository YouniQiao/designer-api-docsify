# WebHttpCookieSameSitePolicy

```TypeScript
enum WebHttpCookieSameSitePolicy
```

Enumerates the policies for sending cookies in cross-site requests.

**Since:** 23

<!--Device-webview-enum WebHttpCookieSameSitePolicy--><!--Device-webview-enum WebHttpCookieSameSitePolicy-End-->

**System capability:** SystemCapability.Web.Webview.Core

## LAX

```TypeScript
LAX = 1
```

Cookies can be carried in top-level navigation cross-site requests that use safe HTTP methods (such as GET).

**Since:** 23

<!--Device-WebHttpCookieSameSitePolicy-LAX = 1--><!--Device-WebHttpCookieSameSitePolicy-LAX = 1-End-->

**System capability:** SystemCapability.Web.Webview.Core

## NONE

```TypeScript
NONE = 0
```

Cookies can be carried in cross-site requests, but the **secure** attribute must be set; otherwise, the cookie is rejected when set and is not sent in requests.

**Since:** 23

<!--Device-WebHttpCookieSameSitePolicy-NONE = 0--><!--Device-WebHttpCookieSameSitePolicy-NONE = 0-End-->

**System capability:** SystemCapability.Web.Webview.Core

## STRICT

```TypeScript
STRICT = 2
```

Cookies cannot be carried in cross-site requests.

**Since:** 23

<!--Device-WebHttpCookieSameSitePolicy-STRICT = 2--><!--Device-WebHttpCookieSameSitePolicy-STRICT = 2-End-->

**System capability:** SystemCapability.Web.Webview.Core
