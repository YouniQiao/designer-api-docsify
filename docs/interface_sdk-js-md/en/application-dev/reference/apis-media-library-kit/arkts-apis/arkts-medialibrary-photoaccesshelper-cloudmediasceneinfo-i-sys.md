# CloudMediaSceneInfo (System API)

```TypeScript
interface CloudMediaSceneInfo
```

Cloud media asset scenario information.

**Since:** 26.1.0

<!--Device-photoAccessHelper-interface CloudMediaSceneInfo--><!--Device-photoAccessHelper-interface CloudMediaSceneInfo-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## owner

```TypeScript
owner: string
```

Account ID of the owner of the shared album. This parameter is valid only when sceneType is set to Shared.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-CloudMediaSceneInfo-owner: string--><!--Device-CloudMediaSceneInfo-owner: string-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## sceneType

```TypeScript
sceneType: CloudMediaScene
```

Scenario type of cloud media assets.

**Type:** [CloudMediaScene](arkts-medialibrary-photoaccesshelper-cloudmediascene-e-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-CloudMediaSceneInfo-sceneType: CloudMediaScene--><!--Device-CloudMediaSceneInfo-sceneType: CloudMediaScene-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.
