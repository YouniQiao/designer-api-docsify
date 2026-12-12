# CloudMediaSceneInfo（系统接口）

```TypeScript
interface CloudMediaSceneInfo
```

云端媒体资产场景信息。

**起始版本：** 26.1.0

<!--Device-photoAccessHelper-interface CloudMediaSceneInfo--><!--Device-photoAccessHelper-interface CloudMediaSceneInfo-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## owner

```TypeScript
owner: string
```

共享相册所有者的账号ID。仅在sceneType为SHARED时生效。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-CloudMediaSceneInfo-owner: string--><!--Device-CloudMediaSceneInfo-owner: string-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## sceneType

```TypeScript
sceneType: CloudMediaScene
```

云端媒体资产的场景类型。

**类型：** [CloudMediaScene](arkts-medialibrary-photoaccesshelper-cloudmediascene-e-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-CloudMediaSceneInfo-sceneType: CloudMediaScene--><!--Device-CloudMediaSceneInfo-sceneType: CloudMediaScene-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。
