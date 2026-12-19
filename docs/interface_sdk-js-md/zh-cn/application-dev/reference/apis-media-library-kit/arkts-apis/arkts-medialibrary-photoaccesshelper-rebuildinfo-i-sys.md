# RebuildInfo（系统接口）

```TypeScript
interface RebuildInfo
```

媒体库数据库重建成功完成时上报的恢复统计。

**起始版本：** 26.1.0

<!--Device-photoAccessHelper-interface RebuildInfo--><!--Device-photoAccessHelper-interface RebuildInfo-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## consistentCount

```TypeScript
consistentCount: number
```

恢复过程中核验一致的记录数。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RebuildInfo-consistentCount: int--><!--Device-RebuildInfo-consistentCount: int-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## fieldMismatchCount

```TypeScript
fieldMismatchCount: number
```

恢复时需要校准字段的记录数。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RebuildInfo-fieldMismatchCount: int--><!--Device-RebuildInfo-fieldMismatchCount: int-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## metaSkippedCount

```TypeScript
metaSkippedCount: number
```

恢复过程中跳过的元数据记录数。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RebuildInfo-metaSkippedCount: int--><!--Device-RebuildInfo-metaSkippedCount: int-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## recoveredFromScanCount

```TypeScript
recoveredFromScanCount: number
```

通过扫描媒体原件恢复的资产数。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RebuildInfo-recoveredFromScanCount: int--><!--Device-RebuildInfo-recoveredFromScanCount: int-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。
