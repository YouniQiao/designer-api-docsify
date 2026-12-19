# RebuildProgressInfo（系统接口）

```TypeScript
interface RebuildProgressInfo
```

媒体库数据库重建进度信息。

**起始版本：** 26.1.0

<!--Device-photoAccessHelper-interface RebuildProgressInfo--><!--Device-photoAccessHelper-interface RebuildProgressInfo-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## errorCode

```TypeScript
errorCode: number
```

重建错误码。仅当进度回调上报FAILED状态时，该字段为非零值。

- 0 表示无错误，对应IDLE、REBUILDING、CHECKING、IMPORTING或COMPLETED状态。 
- 23800305 表示重建失败，例如存储空间不足或将重建数据导入主数据库失败。 
- 23800307 表示重试后本地恢复源仍不可用，例如无法访问元数据备份目录或原件目录。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RebuildProgressInfo-errorCode: int--><!--Device-RebuildProgressInfo-errorCode: int-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## processedCount

```TypeScript
processedCount: number
```

上报阶段已处理的条目计数（非百分比）。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RebuildProgressInfo-processedCount: int--><!--Device-RebuildProgressInfo-processedCount: int-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## rebuildInfo

```TypeScript
rebuildInfo?: RebuildInfo
```

最终恢复统计，在COMPLETED状态下返回。

**类型：** [RebuildInfo](arkts-medialibrary-photoaccesshelper-rebuildinfo-i-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RebuildProgressInfo-rebuildInfo?: RebuildInfo--><!--Device-RebuildProgressInfo-rebuildInfo?: RebuildInfo-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## state

```TypeScript
state: RebuildState
```

当前重建阶段或事件上报的终态。

**类型：** [RebuildState](arkts-medialibrary-photoaccesshelper-rebuildstate-e-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RebuildProgressInfo-state: RebuildState--><!--Device-RebuildProgressInfo-state: RebuildState-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。
