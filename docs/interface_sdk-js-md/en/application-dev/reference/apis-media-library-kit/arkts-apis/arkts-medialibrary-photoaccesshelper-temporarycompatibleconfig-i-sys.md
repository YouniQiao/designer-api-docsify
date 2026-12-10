# TemporaryCompatibleConfig (System API)

```TypeScript
interface TemporaryCompatibleConfig
```

Configuration for generating a compatible transcoding file.

**Since:** 26.1.0

<!--Device-photoAccessHelper-interface TemporaryCompatibleConfig--><!--Device-photoAccessHelper-interface TemporaryCompatibleConfig-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## assetCompatible

```TypeScript
assetCompatible: boolean
```

Indicates whether the HEIF needs to transcode when a transcoding compatible file is generated. The value true indicates that transcoding is required. The value false indicates that transcoding is not required.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-TemporaryCompatibleConfig-assetCompatible: boolean--><!--Device-TemporaryCompatibleConfig-assetCompatible: boolean-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## supportedLivePhoto4d

```TypeScript
supportedLivePhoto4d: boolean
```

Transcoding configuration of dynamic photos whose video length exceeds 4s when a transcoding compatible file is generated. The value true indicates that transcoding is required. The value false indicates that transcoding is not required.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-TemporaryCompatibleConfig-supportedLivePhoto4d: boolean--><!--Device-TemporaryCompatibleConfig-supportedLivePhoto4d: boolean-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.
