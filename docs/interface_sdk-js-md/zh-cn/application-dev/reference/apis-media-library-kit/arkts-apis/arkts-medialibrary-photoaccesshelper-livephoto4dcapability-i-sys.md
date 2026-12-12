# LivePhoto4dCapability（系统接口）

```TypeScript
interface LivePhoto4dCapability
```

应用对视频部分超过4s的动态照片的适配情况。

**起始版本：** 26.1.0

<!--Device-photoAccessHelper-interface LivePhoto4dCapability--><!--Device-photoAccessHelper-interface LivePhoto4dCapability-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## isGlobalActive

```TypeScript
isGlobalActive: boolean
```

视频部分超过4s的动态照片转码配置。false：同一个应用不同场景需要不同的转码兼容副本，以场景为维度进行兼容副本生成。具体表述为：当某个场景触发转码时，判断存在的兼容副本是否完全匹配该场景，是完全匹配则直接使用，不完全匹配则重新生成。true：同一个应用不同场景需要不同相同的转码兼容副本，以场景应用为维度进行兼容副本生成。具体表述为：当某个场景触发转码时，只要存在该应用生成的兼容副本，直接使用不再继续重新生成。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-LivePhoto4dCapability-isGlobalActive: boolean--><!--Device-LivePhoto4dCapability-isGlobalActive: boolean-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## supportedLivePhoto4d

```TypeScript
supportedLivePhoto4d: boolean
```

标记应用是否支持视频部分超过4s的动态照片。true表示支持，不需要截断；false表示不支持，需要转码截断。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-LivePhoto4dCapability-supportedLivePhoto4d: boolean--><!--Device-LivePhoto4dCapability-supportedLivePhoto4d: boolean-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。
