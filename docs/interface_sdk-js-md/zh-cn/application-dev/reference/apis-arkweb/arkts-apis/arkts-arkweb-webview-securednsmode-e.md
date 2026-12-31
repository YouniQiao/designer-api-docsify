# SecureDnsMode

```TypeScript
enum SecureDnsMode
```

Web组件使用HTTPDNS的模式。

**起始版本：** 10

<!--Device-webview-enum SecureDnsMode--><!--Device-webview-enum SecureDnsMode-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## AUTO

```TypeScript
AUTO = 1
```

优先使用指定的HTTPDNS服务器解析域名。该服务器不可用时，自动回退到系统DNS。

**起始版本：** 10

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-SecureDnsMode-AUTO = 1--><!--Device-SecureDnsMode-AUTO = 1-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## OFF

```TypeScript
OFF = 0
```

不使用HTTPDNS，可以用于撤销之前使用的HTTPDNS配置。

**起始版本：** 10

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-SecureDnsMode-OFF = 0--><!--Device-SecureDnsMode-OFF = 0-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## SECURE_ONLY

```TypeScript
SECURE_ONLY = 2
```

仅使用指定的HTTPDNS服务器解析域名。该服务器不可用时，域名解析失败，不会回退到系统DNS。

**起始版本：** 10

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-SecureDnsMode-SECURE_ONLY = 2--><!--Device-SecureDnsMode-SECURE_ONLY = 2-End-->

**系统能力：** SystemCapability.Web.Webview.Core
