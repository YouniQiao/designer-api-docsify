# OnscreenPageInfoEntry

```TypeScript
export interface OnscreenPageInfoEntry
```

待更新的页面信息条目，由declarePageInfo返回的页面信息唯一标识key和新的页面信息组成。

**起始版本：** 26.1.0

<!--Device-onScreen-export interface OnscreenPageInfoEntry--><!--Device-onScreen-export interface OnscreenPageInfoEntry-End-->

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

## 导入模块

```TypeScript
import { onScreen } from '@kit.MultimodalAwarenessKit';
```

## info

```TypeScript
info: OnscreenPageInfo
```

页面信息。

**类型：** [OnscreenPageInfo](arkts-multimodalawareness-onscreen-onscreenpageinfo-i.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-OnscreenPageInfoEntry-info: OnscreenPageInfo--><!--Device-OnscreenPageInfoEntry-info: OnscreenPageInfo-End-->

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

## key

```TypeScript
key: string
```

declarePageInfo返回的页面信息唯一标识key。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-OnscreenPageInfoEntry-key: string--><!--Device-OnscreenPageInfoEntry-key: string-End-->

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness
