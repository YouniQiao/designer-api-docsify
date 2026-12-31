# WebHttpCookieSameSitePolicy

```TypeScript
enum WebHttpCookieSameSitePolicy
```

控制cookie在跨站请求中的发送行为。

**起始版本：** 23

<!--Device-webview-enum WebHttpCookieSameSitePolicy--><!--Device-webview-enum WebHttpCookieSameSitePolicy-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## LAX

```TypeScript
LAX = 1
```

允许在安全请求方法（如GET）的顶级导航跨站请求中携带cookie。

**起始版本：** 23

<!--Device-WebHttpCookieSameSitePolicy-LAX = 1--><!--Device-WebHttpCookieSameSitePolicy-LAX = 1-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## NONE

```TypeScript
NONE = 0
```

允许在跨站请求中携带cookie，但必须同时设置secure属性；否则该cookie会被拒绝设置，且不会在请求中携带。

**起始版本：** 23

<!--Device-WebHttpCookieSameSitePolicy-NONE = 0--><!--Device-WebHttpCookieSameSitePolicy-NONE = 0-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## STRICT

```TypeScript
STRICT = 2
```

禁止在跨站请求中携带cookie。

**起始版本：** 23

<!--Device-WebHttpCookieSameSitePolicy-STRICT = 2--><!--Device-WebHttpCookieSameSitePolicy-STRICT = 2-End-->

**系统能力：** SystemCapability.Web.Webview.Core
