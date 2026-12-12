# AssetOperation (System API)

```TypeScript
interface AssetOperation
```

Asset operation information.

**Since:** 26.1.0

<!--Device-photoAccessHelper-interface AssetOperation--><!--Device-photoAccessHelper-interface AssetOperation-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## attr

```TypeScript
attr: AssetAttribute
```

Set the attribute type of the asset.

**Type:** [AssetAttribute](arkts-medialibrary-photoaccesshelper-assetattribute-e-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AssetOperation-attr: AssetAttribute--><!--Device-AssetOperation-attr: AssetAttribute-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## type

```TypeScript
type: AssetOperationType
```

Operation type for setting asset attributes.

**Type:** [AssetOperationType](arkts-medialibrary-photoaccesshelper-assetoperationtype-e-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AssetOperation-type: AssetOperationType--><!--Device-AssetOperation-type: AssetOperationType-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## values

```TypeScript
values: string[]
```

Sets the string parameter of the asset property. The usage and meaning of values are determined by AssetAttribute.

**Type:** string[]

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AssetOperation-values: string[]--><!--Device-AssetOperation-values: string[]-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.
