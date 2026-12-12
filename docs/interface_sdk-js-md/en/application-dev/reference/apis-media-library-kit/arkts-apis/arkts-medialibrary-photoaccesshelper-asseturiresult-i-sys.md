# AssetUriResult (System API)

```TypeScript
interface AssetUriResult
```

Asset URI operation result information.

**Since:** 26.1.0

<!--Device-photoAccessHelper-interface AssetUriResult--><!--Device-photoAccessHelper-interface AssetUriResult-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## isSuccess

```TypeScript
readonly isSuccess: boolean
```

Indicates whether the operation is successful. The value true indicates success, and the value false indicates failure. In the case of failure, resultUri is an empty string.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AssetUriResult-readonly isSuccess: boolean--><!--Device-AssetUriResult-readonly isSuccess: boolean-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## originalUri

```TypeScript
readonly originalUri: string
```

URI of the original asset corresponding to the operation.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AssetUriResult-readonly originalUri: string--><!--Device-AssetUriResult-readonly originalUri: string-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## resultUri

```TypeScript
readonly resultUri: string
```

Asset URI corresponding to the operation result. If the operation fails, the value is an empty string.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AssetUriResult-readonly resultUri: string--><!--Device-AssetUriResult-readonly resultUri: string-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.
