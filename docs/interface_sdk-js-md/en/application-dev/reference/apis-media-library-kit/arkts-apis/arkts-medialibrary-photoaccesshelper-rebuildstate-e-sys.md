# RebuildState (System API)

```TypeScript
enum RebuildState
```

Enumerates the states of a media database rebuild.

**Since:** 26.1.0

<!--Device-photoAccessHelper-enum RebuildState--><!--Device-photoAccessHelper-enum RebuildState-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## CHECKING

```TypeScript
CHECKING = 2
```

The service is scanning media files and checking the staging database.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RebuildState-CHECKING = 2--><!--Device-RebuildState-CHECKING = 2-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## COMPLETED

```TypeScript
COMPLETED = 4
```

The rebuild completed. This state is persisted until the application acknowledges it.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RebuildState-COMPLETED = 4--><!--Device-RebuildState-COMPLETED = 4-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## FAILED

```TypeScript
FAILED = 5
```

The rebuild failed. This terminal state is delivered only through rebuild progress events.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RebuildState-FAILED = 5--><!--Device-RebuildState-FAILED = 5-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## IDLE

```TypeScript
IDLE = 0
```

No rebuild task is active.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RebuildState-IDLE = 0--><!--Device-RebuildState-IDLE = 0-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## IMPORTING

```TypeScript
IMPORTING = 3
```

The service is importing and finalizing the rebuilt database.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RebuildState-IMPORTING = 3--><!--Device-RebuildState-IMPORTING = 3-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## REBUILDING

```TypeScript
REBUILDING = 1
```

The service is restoring metadata records into the staging database.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RebuildState-REBUILDING = 1--><!--Device-RebuildState-REBUILDING = 1-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.
