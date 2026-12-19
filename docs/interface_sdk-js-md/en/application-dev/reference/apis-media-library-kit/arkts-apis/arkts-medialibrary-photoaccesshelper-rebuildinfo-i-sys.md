# RebuildInfo (System API)

```TypeScript
interface RebuildInfo
```

Recovery statistics reported when a media database rebuild completes successfully.

**Since:** 26.1.0

<!--Device-photoAccessHelper-interface RebuildInfo--><!--Device-photoAccessHelper-interface RebuildInfo-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## consistentCount

```TypeScript
consistentCount: number
```

Number of records verified as consistent during recovery.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RebuildInfo-consistentCount: int--><!--Device-RebuildInfo-consistentCount: int-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## fieldMismatchCount

```TypeScript
fieldMismatchCount: number
```

Number of recovered records whose fields required calibration.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RebuildInfo-fieldMismatchCount: int--><!--Device-RebuildInfo-fieldMismatchCount: int-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## metaSkippedCount

```TypeScript
metaSkippedCount: number
```

Number of metadata records skipped during recovery.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RebuildInfo-metaSkippedCount: int--><!--Device-RebuildInfo-metaSkippedCount: int-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## recoveredFromScanCount

```TypeScript
recoveredFromScanCount: number
```

Number of assets recovered by scanning original media files.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RebuildInfo-recoveredFromScanCount: int--><!--Device-RebuildInfo-recoveredFromScanCount: int-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.
