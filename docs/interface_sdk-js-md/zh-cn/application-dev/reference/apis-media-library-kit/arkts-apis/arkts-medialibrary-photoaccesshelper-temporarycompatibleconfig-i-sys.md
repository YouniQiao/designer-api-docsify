# TemporaryCompatibleConfig（系统接口）

```TypeScript
interface TemporaryCompatibleConfig
```

生成转码兼容文件时的配置。

**起始版本：** 26.1.0

<!--Device-photoAccessHelper-interface TemporaryCompatibleConfig--><!--Device-photoAccessHelper-interface TemporaryCompatibleConfig-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## assetCompatible

```TypeScript
assetCompatible: boolean
```

生成转码兼容文件时HEIF是否需要转码的配置。true表示需要转码，false表示无需转码。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-TemporaryCompatibleConfig-assetCompatible: boolean--><!--Device-TemporaryCompatibleConfig-assetCompatible: boolean-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## supportedLivePhoto4d

```TypeScript
supportedLivePhoto4d: boolean
```

生成转码兼容文件时视频部分超过4s的动态照片的转码配置。true表示需要转码，false表示无需转码。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-TemporaryCompatibleConfig-supportedLivePhoto4d: boolean--><!--Device-TemporaryCompatibleConfig-supportedLivePhoto4d: boolean-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。
