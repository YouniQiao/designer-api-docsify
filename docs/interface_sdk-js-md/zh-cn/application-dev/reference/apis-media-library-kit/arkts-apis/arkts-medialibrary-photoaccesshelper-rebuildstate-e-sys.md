# RebuildState（系统接口）

```TypeScript
enum RebuildState
```

媒体库数据库重建状态枚举。

**起始版本：** 26.1.0

<!--Device-photoAccessHelper-enum RebuildState--><!--Device-photoAccessHelper-enum RebuildState-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## CHECKING

```TypeScript
CHECKING = 2
```

服务正在扫描媒体原件并校验临时数据库。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RebuildState-CHECKING = 2--><!--Device-RebuildState-CHECKING = 2-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## COMPLETED

```TypeScript
COMPLETED = 4
```

重建已完成。系统保留此状态，直到应用确认。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RebuildState-COMPLETED = 4--><!--Device-RebuildState-COMPLETED = 4-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## FAILED

```TypeScript
FAILED = 5
```

重建失败。该终态仅通过重建进度事件上报。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RebuildState-FAILED = 5--><!--Device-RebuildState-FAILED = 5-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## IDLE

```TypeScript
IDLE = 0
```

当前无活动重建任务。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RebuildState-IDLE = 0--><!--Device-RebuildState-IDLE = 0-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## IMPORTING

```TypeScript
IMPORTING = 3
```

服务正在将临时数据库导入主库并执行收尾。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RebuildState-IMPORTING = 3--><!--Device-RebuildState-IMPORTING = 3-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## REBUILDING

```TypeScript
REBUILDING = 1
```

服务正在将元数据记录恢复到临时数据库。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RebuildState-REBUILDING = 1--><!--Device-RebuildState-REBUILDING = 1-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。
