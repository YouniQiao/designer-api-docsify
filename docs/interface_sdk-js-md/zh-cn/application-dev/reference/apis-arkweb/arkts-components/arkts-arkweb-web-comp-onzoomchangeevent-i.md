# OnZoomChangeEvent

```TypeScript
declare interface OnZoomChangeEvent
```

页面缩放倍率变化的详细信息。回调参数由浏览器提供，无需开发者自行构造；修改回调参数中的字段不会改变页面实际生效的缩放倍率。可通过WebviewController.getZoomFactor获取当前页面缩放倍率。该事件不会返回负值、NaN或Infinity。

**起始版本：** 26.1.0

<!--Device-unnamed-declare interface OnZoomChangeEvent--><!--Device-unnamed-declare interface OnZoomChangeEvent-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## newZoomFactor

```TypeScript
newZoomFactor: number
```

变化后的页面缩放倍率。无单位浮点数，取值范围 [0.25, 5]，1 表示不缩放。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-OnZoomChangeEvent-newZoomFactor: number--><!--Device-OnZoomChangeEvent-newZoomFactor: number-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## oldZoomFactor

```TypeScript
oldZoomFactor: number
```

变化前的页面缩放倍率。无单位浮点数，取值范围 [0.25, 5]，1 表示不缩放。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-OnZoomChangeEvent-oldZoomFactor: number--><!--Device-OnZoomChangeEvent-oldZoomFactor: number-End-->

**系统能力：** SystemCapability.Web.Webview.Core
