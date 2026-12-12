# OnscreenPageInfo

```TypeScript
export interface OnscreenPageInfo
```

Provides live streaming page information.

**Since:** 26.1.0

<!--Device-onScreen-export interface OnscreenPageInfo--><!--Device-onScreen-export interface OnscreenPageInfo-End-->

**System capability:** SystemCapability.MultimodalAwareness.OnScreenAwareness

## Modules to Import

```TypeScript
import { onScreen } from '@kit.MultimodalAwarenessKit';
```

## appName

```TypeScript
appName: string
```

Application name.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-OnscreenPageInfo-appName: string--><!--Device-OnscreenPageInfo-appName: string-End-->

**System capability:** SystemCapability.MultimodalAwareness.OnScreenAwareness

## bundleName

```TypeScript
bundleName: string
```

Application bundle name.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-OnscreenPageInfo-bundleName: string--><!--Device-OnscreenPageInfo-bundleName: string-End-->

**System capability:** SystemCapability.MultimodalAwareness.OnScreenAwareness

## items

```TypeScript
items: OnscreenPageItem[]
```

Data item information, which contains at least 1 and at most 50 live streaming data items.

**Type:** [OnscreenPageItem](arkts-multimodalawareness-onscreen-onscreenpageitem-i.md)[]

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-OnscreenPageInfo-items: OnscreenPageItem[]--><!--Device-OnscreenPageInfo-items: OnscreenPageItem[]-End-->

**System capability:** SystemCapability.MultimodalAwareness.OnScreenAwareness

## miniProgramId

```TypeScript
miniProgramId?: string
```

Applet ID, for example, the ID of a WeChat or Alipay mini program. If this parameter is not set, the page is not a mini-program page.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-OnscreenPageInfo-miniProgramId?: string--><!--Device-OnscreenPageInfo-miniProgramId?: string-End-->

**System capability:** SystemCapability.MultimodalAwareness.OnScreenAwareness

## miniProgramName

```TypeScript
miniProgramName?: string
```

Name of a third-party mini program. If this parameter is not set, the page is not a mini-program page.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-OnscreenPageInfo-miniProgramName?: string--><!--Device-OnscreenPageInfo-miniProgramName?: string-End-->

**System capability:** SystemCapability.MultimodalAwareness.OnScreenAwareness

## sessionId

```TypeScript
sessionId: number
```

Application session ID.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-OnscreenPageInfo-sessionId: long--><!--Device-OnscreenPageInfo-sessionId: long-End-->

**System capability:** SystemCapability.MultimodalAwareness.OnScreenAwareness
