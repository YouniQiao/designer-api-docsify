# RebuildProgressInfo (System API)

```TypeScript
interface RebuildProgressInfo
```

Progress information for a media database rebuild.

**Since:** 26.1.0

<!--Device-photoAccessHelper-interface RebuildProgressInfo--><!--Device-photoAccessHelper-interface RebuildProgressInfo-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## errorCode

```TypeScript
errorCode: number
```

Rebuild error code. This value is nonzero only when a progress callback reports the FAILED state.

- 0 indicates no error. The state is IDLE, REBUILDING, CHECKING, IMPORTING, or COMPLETED. 
- 23800305 indicates a rebuild failure, for example, insufficient storage space or a failed database import. 
- 23800307 indicates that local recovery sources remain unavailable after retries. For example, the service 
cannot access the metadata backup directory or the directory containing the original media files.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RebuildProgressInfo-errorCode: int--><!--Device-RebuildProgressInfo-errorCode: int-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## processedCount

```TypeScript
processedCount: number
```

Number of items processed in the reported stage. This value is an item count, not a percentage.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RebuildProgressInfo-processedCount: int--><!--Device-RebuildProgressInfo-processedCount: int-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## rebuildInfo

```TypeScript
rebuildInfo?: RebuildInfo
```

Final recovery statistics, available in the COMPLETED state.

**Type:** [RebuildInfo](arkts-medialibrary-photoaccesshelper-rebuildinfo-i-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RebuildProgressInfo-rebuildInfo?: RebuildInfo--><!--Device-RebuildProgressInfo-rebuildInfo?: RebuildInfo-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## state

```TypeScript
state: RebuildState
```

Current rebuild stage or terminal event state.

**Type:** [RebuildState](arkts-medialibrary-photoaccesshelper-rebuildstate-e-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RebuildProgressInfo-state: RebuildState--><!--Device-RebuildProgressInfo-state: RebuildState-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.
