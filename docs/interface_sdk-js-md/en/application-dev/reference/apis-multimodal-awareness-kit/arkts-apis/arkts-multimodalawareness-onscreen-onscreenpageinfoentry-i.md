# OnscreenPageInfoEntry

```TypeScript
export interface OnscreenPageInfoEntry
```

Provides the page information entry to update, which consists of the unique key of the page information returned by declarePageInfo and the new page information.

**Since:** 26.1.0

<!--Device-onScreen-export interface OnscreenPageInfoEntry--><!--Device-onScreen-export interface OnscreenPageInfoEntry-End-->

**System capability:** SystemCapability.MultimodalAwareness.OnScreenAwareness

## Modules to Import

```TypeScript
import { onScreen } from '@kit.MultimodalAwarenessKit';
```

## info

```TypeScript
info: OnscreenPageInfo
```

Page information.

**Type:** [OnscreenPageInfo](arkts-multimodalawareness-onscreen-onscreenpageinfo-i.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-OnscreenPageInfoEntry-info: OnscreenPageInfo--><!--Device-OnscreenPageInfoEntry-info: OnscreenPageInfo-End-->

**System capability:** SystemCapability.MultimodalAwareness.OnScreenAwareness

## key

```TypeScript
key: string
```

Unique key of the page information returned by declarePageInfo.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-OnscreenPageInfoEntry-key: string--><!--Device-OnscreenPageInfoEntry-key: string-End-->

**System capability:** SystemCapability.MultimodalAwareness.OnScreenAwareness
