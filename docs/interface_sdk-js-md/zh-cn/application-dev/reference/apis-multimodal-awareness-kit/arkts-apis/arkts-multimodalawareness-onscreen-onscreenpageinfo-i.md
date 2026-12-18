# OnscreenPageInfo

```TypeScript
export interface OnscreenPageInfo
```

屏幕页面信息。

**起始版本：** 26.1.0

<!--Device-onScreen-export interface OnscreenPageInfo--><!--Device-onScreen-export interface OnscreenPageInfo-End-->

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

## 导入模块

```TypeScript
import { onScreen } from '@kit.MultimodalAwarenessKit';
```

## appName

```TypeScript
appName: string
```

应用名称。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-OnscreenPageInfo-appName: string--><!--Device-OnscreenPageInfo-appName: string-End-->

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

## bundleName

```TypeScript
bundleName: string
```

应用Bundle名称。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-OnscreenPageInfo-bundleName: string--><!--Device-OnscreenPageInfo-bundleName: string-End-->

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

## items

```TypeScript
items: OnscreenPageItem[]
```

数据项信息，至少包含1个数据捐赠数据项，上限50个。

**类型：** [OnscreenPageItem](arkts-multimodalawareness-onscreen-onscreenpageitem-i.md)[]

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-OnscreenPageInfo-items: OnscreenPageItem[]--><!--Device-OnscreenPageInfo-items: OnscreenPageItem[]-End-->

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

## miniProgramId

```TypeScript
miniProgramId?: string
```

小程序ID，例如微信或支付宝的ID。未设置表示非小程序页面。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-OnscreenPageInfo-miniProgramId?: string--><!--Device-OnscreenPageInfo-miniProgramId?: string-End-->

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

## miniProgramName

```TypeScript
miniProgramName?: string
```

第三方小程序名称。未设置表示非小程序页面。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-OnscreenPageInfo-miniProgramName?: string--><!--Device-OnscreenPageInfo-miniProgramName?: string-End-->

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

## sessionId

```TypeScript
sessionId: number
```

应用会话ID。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-OnscreenPageInfo-sessionId: long--><!--Device-OnscreenPageInfo-sessionId: long-End-->

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness
