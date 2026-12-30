# oh_cloud_disk_manager.h

## 概述

网盘管理模块的接口定义。

**库：** libohclouddiskmanager.so

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

**相关模块：** [CloudDisk](capi-core-file-kit-clouddisk.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_CloudDisk_OperationTypeArray](capi-clouddisk-oh-clouddisk-operationtypearray.md) | OH_CloudDisk_OperationTypeArray | 存放文件变更类型枚举的数组。 |
| [CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) | CloudDisk_PathInfo | 文件路径信息。 |
| [CloudDisk_FileSyncState](capi-clouddisk-clouddisk-filesyncstate.md) | CloudDisk_FileSyncState | 文件的同步状态。 |
| [CloudDisk_ChangeData](capi-clouddisk-clouddisk-changedata.md) | CloudDisk_ChangeData | 定义了同步根路径下单个文件变更事件的数据结构体。该结构体包含有关文件变更的详细信息，包括唯一ID、父目录的唯一ID、相对路径、变更类型、文件大小和时间戳。 |
| [CloudDisk_ChangesResult](capi-clouddisk-clouddisk-changesresult.md) | CloudDisk_ChangesResult | 查询同步根路径中文件变更的结果。该结构体包含同步根路径中文件的变更数据，包括下一个更新序列号、结尾标志以及变更数据项数组。 |
| [CloudDisk_FailedList](capi-clouddisk-clouddisk-failedlist.md) | CloudDisk_FailedList | 同步操作中失败的文件列表信息。该结构体包含文件路径信息以及失败的具体错误原因。 |
| [CloudDisk_ResultList](capi-clouddisk-clouddisk-resultlist.md) | CloudDisk_ResultList | 表示一个文件同步操作的结果。该结构体包含文件的绝对路径、同步结果，以及同步状态或失败原因。 |
| [CloudDisk_DisplayNameInfo](capi-clouddisk-clouddisk-displaynameinfo.md) | CloudDisk_DisplayNameInfo | 定义同步根路径的显示名称信息。 |
| [CloudDisk_SyncFolder](capi-clouddisk-clouddisk-syncfolder.md) | CloudDisk_SyncFolder | 同步根属性信息。 |
| [OH_CloudDisk_SyncFolderEx](capi-clouddisk-oh-clouddisk-syncfolderex.md) | OH_CloudDisk_SyncFolderEx | 定义带占位符支持的网盘同步根。 必须将版本字段设置为有效的版本宏(例如[OH_CLOUD_DISK_SYNC_FOLDER_EX_VERSION_1](capi-oh-cloud-disk-manager-h.md#宏定义))，然后才能传递结构体到任何API。 运行时使用版本来确定字段有效；当指定低版本时，在较高版本中引入的字段将被忽略。 |
| [OH_CloudDisk_PlaceholderInfo](capi-clouddisk-oh-clouddisk-placeholderinfo.md) | OH_CloudDisk_PlaceholderInfo | 占位符文件的元数据信息。 |
| [OH_CloudDisk_PlaceholderCustomInfo](capi-clouddisk-oh-clouddisk-placeholdercustominfo.md) | OH_CloudDisk_PlaceholderCustomInfo | 与占位符关联的不透明自定义信息。 |
| [OH_CloudDisk_DataBuf](capi-clouddisk-oh-clouddisk-databuf.md) | OH_CloudDisk_DataBuf | 网盘数据缓冲区信息。 |
| [OH_CloudDisk_CallbackReqHead](capi-clouddisk-oh-clouddisk-callbackreqhead.md) | OH_CloudDisk_CallbackReqHead | 网盘回调请求头信息。 |
| [OH_CloudDisk_DehydrateInfo](capi-clouddisk-oh-clouddisk-dehydrateinfo.md) | OH_CloudDisk_DehydrateInfo | 脱水授权信息。 |
| [OH_CloudDisk_FetchDataRequest](capi-clouddisk-oh-clouddisk-fetchdatarequest.md) | OH_CloudDisk_FetchDataRequest | 取数请求信息。 |
| [OH_CloudDisk_CallbackContext](capi-clouddisk-oh-clouddisk-callbackcontext.md) | OH_CloudDisk_CallbackContext | 回调请求上下文信息联合体。 |
| [OH_CloudDisk_FetchData](capi-clouddisk-oh-clouddisk-fetchdata.md) | OH_CloudDisk_FetchData | 云侧文件取数结果。 |
| [OH_CloudDisk_CallbackResponse](capi-clouddisk-oh-clouddisk-callbackresponse.md) | OH_CloudDisk_CallbackResponse | 回调响应信息联合体。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [CloudDisk_SyncState](#clouddisk_syncstate) | CloudDisk_SyncState | 文件同步状态的枚举值。 |
| [CloudDisk_OperationType](#clouddisk_operationtype) | CloudDisk_OperationType | 文件变更类型枚举值。 |
| [CloudDisk_ErrorReason](#clouddisk_errorreason) | CloudDisk_ErrorReason | 文件同步失败原因的枚举值。 |
| [CloudDisk_SyncFolderState](#clouddisk_syncfolderstate) | CloudDisk_SyncFolderState | 同步根路径状态的枚举值。 |
| [OH_CloudDisk_PlaceholderState](#oh_clouddisk_placeholderstate) | OH_CloudDisk_PlaceholderState | 占位符状态。 |
| [OH_CloudDisk_CallbackType](#oh_clouddisk_callbacktype) | OH_CloudDisk_CallbackType | 网盘回调类型枚举值。 |
| [OH_CloudDisk_HydratePriority](#oh_clouddisk_hydratepriority) | OH_CloudDisk_HydratePriority | 水合优先级枚举值。 |

### 宏定义

| 名称 | 描述 |
| -- | -- |
| OH_CLOUD_DISK_SYNC_FOLDER_EX_VERSION_1 1 | 表示OH_CloudDisk_SyncFolderEx的版本1。读取方应先校验version字段再访问对应字段，避免访问未定义内存。 当结构体被扩展时，将定义新的版本宏。 运行时使用版本字段确定哪些字段有效。<br>**起始版本：** 26.0.1 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, void (\*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))](#oh_clouddisk_registersyncfolderchanges) | 应用注册一个回调函数，用于获取同步根路径下文件的变更。 |
| [CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath)](#oh_clouddisk_unregistersyncfolderchanges) | 应用取消注册同步根路径下文件变更的回调。 |
| [CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, uint64_t startUsn, size_t count, CloudDisk_ChangesResult \*\*changesResult)](#oh_clouddisk_getsyncfolderchanges) | 获取同步根路径下的历史操作记录。 |
| [CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, const OH_CloudDisk_OperationTypeArray \*operationTypes, void (\*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))](#oh_clouddisk_registersyncfolderchangeswithevents) | 注册用于监听同步根变更的回调函数，并按指定的操作类型筛选事件。 |
| [CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, int64_t startUsn, int64_t count, const OH_CloudDisk_OperationTypeArray \*operationTypes, CloudDisk_ChangesResult \*\*changesResult)](#oh_clouddisk_getsyncfolderchangeswithevents) | 获取同步根路径下按操作类型筛选的变更数据。 |
| [CloudDisk_ErrorCode OH_CloudDisk_SetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_FileSyncState fileSyncStates[], size_t bufferLength, CloudDisk_FailedList \*\*failedLists, size_t \*failedCount)](#oh_clouddisk_setfilesyncstates) | 应用设置同步根路径下文件的同步状态。 |
| [CloudDisk_ErrorCode OH_CloudDisk_GetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo paths[], size_t bufferLength, CloudDisk_ResultList \*\*resultLists, size_t \*resultCount)](#oh_clouddisk_getfilesyncstates) | 应用查询同步根路径下文件同步状态。 |
| [CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolder(const CloudDisk_SyncFolder \*syncFolder)](#oh_clouddisk_registersyncfolder) | 应用注册同步根。入参syncFolder及其内部字符串由调用方构造与管理，本接口仅拷贝其内容，不接管其所有权。 |
| [CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)](#oh_clouddisk_unregistersyncfolder) | 应用取消注册同步根。取消注册时自动批量清理同步根下的占位符文件：未水合/部分水合的占位符被删除，完全水合的文件保留（移除占位符标记）。 若同步根路径来自OH_CloudDisk_GetSyncFolders()的输出，取消注册完成后仍需释放该查询结果。 |
| [CloudDisk_ErrorCode OH_CloudDisk_ActiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)](#oh_clouddisk_activesyncfolder) | 应用激活同步根。 |
| [CloudDisk_ErrorCode OH_CloudDisk_DeactiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)](#oh_clouddisk_deactivesyncfolder) | 应用取消激活同步根。 |
| [CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolders(CloudDisk_SyncFolder \*\*syncFolders, size_t \*count)](#oh_clouddisk_getsyncfolders) | 应用获取所有同步根。 |
| [CloudDisk_ErrorCode OH_CloudDisk_UpdateCustomAlias(const CloudDisk_SyncFolderPath syncFolderPath, const char \*customAlias, size_t customAliasLength)](#oh_clouddisk_updatecustomalias) | 应用更新同步根别名。 |
| [CloudDisk_ErrorCode OH_CloudDisk_CreatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo \*customInfo)](#oh_clouddisk_createplaceholder) | 在已注册的同步根路径下创建占位符文件。创建时系统将本地文件大小设置为placeholderInfo中 预设的logicalSize，系统不保障本地占位符文件与云侧文件大小的一致性，应用需通过 OH_CloudDisk_UpdatePlaceholder()接口保障本地占位符文件的元数据与云侧文件元数据的一致性。 |
| [CloudDisk_ErrorCode OH_CloudDisk_IsPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, bool \*isPlaceholder)](#oh_clouddisk_isplaceholderfile) | 检查同步根中的文件是否为占位符文件。 |
| [CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderState(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, OH_CloudDisk_PlaceholderState \*state)](#oh_clouddisk_getplaceholderstate) | 获取已注册同步根中文件的占位符状态。 |
| [CloudDisk_ErrorCode OH_CloudDisk_ConvertPlaceholderToFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)](#oh_clouddisk_convertplaceholdertofile) | 将占位符文件转换为0字节普通文件，转换后原占位符内容将被丢弃。若目标文件存在未上传的本地修改， 转换将导致修改丢失，调用前应确认本地修改已上传。 |
| [CloudDisk_ErrorCode OH_CloudDisk_MarkFileAsPlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)](#oh_clouddisk_markfileasplaceholder) | 将普通文件标记为完全水合的占位符文件，不改变其数据或元数据。 |
| [CloudDisk_ErrorCode OH_CloudDisk_UnmarkPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)](#oh_clouddisk_unmarkplaceholderfile) | 将完全水合的占位符文件转换为普通文件，不改变其数据或元数据。 |
| [CloudDisk_ErrorCode OH_CloudDisk_UpdatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo \*customInfo)](#oh_clouddisk_updateplaceholder) | 更新同步根路径下文件的元数据，仅支持占位符文件（不支持普通文件）。更新会清空本地已水合数据， 占位符回到未水合状态。若已水合数据中存在未上传的本地修改，清空将导致修改丢失，调用前应确认本地修改已上传。 |
| [CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderCustomInfo(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, uint8_t \*dataBuf, size_t \*inOutDataLength)](#oh_clouddisk_getplaceholdercustominfo) | 获取与占位符关联的不透明自定义信息。 |
| [CloudDisk_ErrorCode OH_CloudDisk_RegisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath, void (\*callback)(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext))](#oh_clouddisk_registercallbacktable) | 注册用于水合和脱水请求的回调表。不同回调类型的处理方式如下： - FETCH_DATA：异步通知，应用必须在回调返回前深拷贝请求，并在稍后调用OH_CloudDisk_Execute响应。 - CANCEL_FETCH_DATA：异步通知，应用可停止对应的取数任务，或调用OH_CloudDisk_Execute取消（无需携带响应数据）。 - DEHYDRATE：同步通知，在回调返回前完成处理。 回调请求中的所有指针均为借用指针，仅在回调返回前有效。 |
| [CloudDisk_ErrorCode OH_CloudDisk_UnregisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath)](#oh_clouddisk_unregistercallbacktable) | 取消注册用于水合和脱水请求的回调表。 |
| [CloudDisk_ErrorCode OH_CloudDisk_Execute(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext, OH_CloudDisk_CallbackResponse rsp)](#oh_clouddisk_execute) | 响应回调请求，将获取的数据块写入活跃的占位符水合任务。单个数据块不能超过128KiB。 函数在返回前会拷贝所有输入字段和数据。水合总量以首次回传的fetchData.totalSize为准， 后续回传需保持一致。取消取数回调类型调用本接口时无需在rsp中携带响应数据，本接口将直接取消对应的水合任务。 |
| [CloudDisk_ErrorCode OH_CloudDisk_HydratePlaceholder(const CloudDisk_SyncFolderPath \*syncFolderPath, const CloudDisk_PathInfo \*filePath, OH_CloudDisk_CallbackType type, OH_CloudDisk_HydratePriority priority)](#oh_clouddisk_hydrateplaceholder) | 主动水合占位符文件或取消水合。取消水合时，已收到的部分数据保留在文件中， 文件处于部分水合状态，后续可再次调用本接口重新发起水合。 该函数在任务提交后返回，不等待回调或文件水合完成。 |
| [CloudDisk_ErrorCode OH_CloudDisk_DehydrateFile(const CloudDisk_SyncFolderPath \*syncFolderPath, const CloudDisk_PathInfo \*filePath)](#oh_clouddisk_dehydratefile) | 在应用授权后对完全或部分水合的占位符文件执行脱水操作。对于部分水合的占位符，已水合的数据将被丢弃； 对未水合的占位符调用直接返回成功，无实际动作。目标不能处于水合进行中。 若目标文件存在未上传的本地修改，脱水将导致修改丢失，应用应在确认本地修改已上传后再允许脱水。 |
| [CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderEx(const OH_CloudDisk_SyncFolderEx \*syncFolder)](#oh_clouddisk_registersyncfolderex) | 使用占位符支持信息注册同步根。 |
| [CloudDisk_ErrorCode OH_CloudDisk_GetSyncFoldersEx(OH_CloudDisk_SyncFolderEx \*\*syncFolders, size_t \*count)](#oh_clouddisk_getsyncfoldersex) | 获取具有占位符支持信息的同步根。 |

### 变量

| 名称 | 描述 |
| -- | -- |
| CloudDisk_PathInfo CloudDisk_FileIdInfo | 定义的文件ID。<br>**起始版本：** 21<br>**系统能力：** SystemCapability.FileManagement.CloudDiskManager<br><!--Device-CloudDisk_PathInfo CloudDisk_FileIdInfo--><!--Device-CloudDisk_PathInfo CloudDisk_FileIdInfo-End--> |
| CloudDisk_PathInfo CloudDisk_SyncFolderPath | 定义的同步根路径。<br>**起始版本：** 21<br>**系统能力：** SystemCapability.FileManagement.CloudDiskManager<br><!--Device-CloudDisk_PathInfo CloudDisk_SyncFolderPath--><!--Device-CloudDisk_PathInfo CloudDisk_SyncFolderPath-End--> |

## 枚举类型说明

### CloudDisk_SyncState

```c
enum CloudDisk_SyncState
```

**描述：**

文件同步状态的枚举值。

<!--Device-enum CloudDisk_SyncState--><!--Device-enum CloudDisk_SyncState-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

| 枚举项 | 描述 |
| -- | -- |
| IDLE = 0 | 目前处于空闲状态，未执行任何同步操作。<br>**起始版本：** 21<br><!--Device-IDLE = 0--><!--Device-IDLE = 0-End--> |
| SYNCING = 1 | 文件正在同步。<br>**起始版本：** 21<br><!--Device-SYNCING = 1--><!--Device-SYNCING = 1-End--> |
| SYNC_SUCCEEDED = 2 | 文件同步成功。<br>**起始版本：** 21<br><!--Device-SYNC_SUCCEEDED = 2--><!--Device-SYNC_SUCCEEDED = 2-End--> |
| SYNC_FAILED = 3 | 文件同步失败。<br>**起始版本：** 21<br><!--Device-SYNC_FAILED = 3--><!--Device-SYNC_FAILED = 3-End--> |
| SYNC_CANCELED = 4 | 文件同步取消。<br>**起始版本：** 21<br><!--Device-SYNC_CANCELED = 4--><!--Device-SYNC_CANCELED = 4-End--> |
| SYNC_CONFLICTED = 5 | 文件同步冲突。<br>**起始版本：** 21<br><!--Device-SYNC_CONFLICTED = 5--><!--Device-SYNC_CONFLICTED = 5-End--> |

### CloudDisk_OperationType

```c
enum CloudDisk_OperationType
```

**描述：**

文件变更类型枚举值。

<!--Device-enum CloudDisk_OperationType--><!--Device-enum CloudDisk_OperationType-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

| 枚举项 | 描述 |
| -- | -- |
| CREATE = 0 | 创建文件或目录。<br>**起始版本：** 21<br><!--Device-CREATE = 0--><!--Device-CREATE = 0-End--> |
| DELETE = 1 | 删除文件或目录。<br>**起始版本：** 21<br><!--Device-DELETE = 1--><!--Device-DELETE = 1-End--> |
| MOVE_FROM = 2 | 移动此文件或目录。<br>**起始版本：** 21<br><!--Device-MOVE_FROM = 2--><!--Device-MOVE_FROM = 2-End--> |
| MOVE_TO = 3 | 移动到此文件或目录。<br>**起始版本：** 21<br><!--Device-MOVE_TO = 3--><!--Device-MOVE_TO = 3-End--> |
| CLOSE_WRITE = 4 | 在写入操作后关闭文件。<br>**起始版本：** 21<br><!--Device-CLOSE_WRITE = 4--><!--Device-CLOSE_WRITE = 4-End--> |
| SYNC_FOLDER_INVALID = 5 | 同步根路径无效。<br>**起始版本：** 21<br><!--Device-SYNC_FOLDER_INVALID = 5--><!--Device-SYNC_FOLDER_INVALID = 5-End--> |
| OH_CLOUD_DISK_CLOSE_MODIFY = 6 | 修改内容后关闭文件。<br>**起始版本：** 26.0.1<br><!--Device-OH_CLOUD_DISK_CLOSE_MODIFY = 6--><!--Device-OH_CLOUD_DISK_CLOSE_MODIFY = 6-End--> |
| OH_CLOUD_DISK_FILE_OPEN = 7 | 打开文件。<br>**起始版本：** 26.1.0<br><!--Device-OH_CLOUD_DISK_FILE_OPEN = 7--><!--Device-OH_CLOUD_DISK_FILE_OPEN = 7-End--> |

### CloudDisk_ErrorReason

```c
enum CloudDisk_ErrorReason
```

**描述：**

文件同步失败原因的枚举值。

<!--Device-enum CloudDisk_ErrorReason--><!--Device-enum CloudDisk_ErrorReason-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

| 枚举项 | 描述 |
| -- | -- |
| INVALID_ARGUMENT = 0 | 输入的参数无效。<br>**起始版本：** 21<br><!--Device-INVALID_ARGUMENT = 0--><!--Device-INVALID_ARGUMENT = 0-End--> |
| NO_SUCH_FILE = 1 | 操作的文件或目录不存在。<br>**起始版本：** 21<br><!--Device-NO_SUCH_FILE = 1--><!--Device-NO_SUCH_FILE = 1-End--> |
| NO_SPACE_LEFT = 2 | 设备上的剩余空间不足。<br>**起始版本：** 21<br><!--Device-NO_SPACE_LEFT = 2--><!--Device-NO_SPACE_LEFT = 2-End--> |
| OUT_OF_RANGE = 3 | 超出有效范围。<br>**起始版本：** 21<br><!--Device-OUT_OF_RANGE = 3--><!--Device-OUT_OF_RANGE = 3-End--> |
| NO_SYNC_STATE = 4 | 同步状态未设置。<br>**起始版本：** 21<br><!--Device-NO_SYNC_STATE = 4--><!--Device-NO_SYNC_STATE = 4-End--> |

### CloudDisk_SyncFolderState

```c
enum CloudDisk_SyncFolderState
```

**描述：**

同步根路径状态的枚举值。

<!--Device-enum CloudDisk_SyncFolderState--><!--Device-enum CloudDisk_SyncFolderState-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

| 枚举项 | 描述 |
| -- | -- |
| INACTIVE = 0 | 表示同步根路径的状态是未激活的。<br>**起始版本：** 21<br><!--Device-INACTIVE = 0--><!--Device-INACTIVE = 0-End--> |
| ACTIVE = 1 | 表示同步根路径的状态是激活的。<br>**起始版本：** 21<br><!--Device-ACTIVE = 1--><!--Device-ACTIVE = 1-End--> |

### OH_CloudDisk_PlaceholderState

```c
enum OH_CloudDisk_PlaceholderState
```

**描述：**

占位符状态。

<!--Device-enum OH_CloudDisk_PlaceholderState--><!--Device-enum OH_CloudDisk_PlaceholderState-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

| 枚举项 | 描述 |
| -- | -- |
| OH_CLOUD_DISK_PLACEHOLDER_STATE_NONE = 0 | 文件不是占位符。<br>**起始版本：** 26.0.1<br><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_NONE = 0--><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_NONE = 0-End--> |
| OH_CLOUD_DISK_PLACEHOLDER_STATE_UNHYDRATED = 1 | 占位符处于未水合状态，没有本地数据。<br>**起始版本：** 26.0.1<br><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_UNHYDRATED = 1--><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_UNHYDRATED = 1-End--> |
| OH_CLOUD_DISK_PLACEHOLDER_STATE_PARTIALLY_HYDRATED = 2 | 占位符处于部分水合状态，有部分本地数据。<br>**起始版本：** 26.0.1<br><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_PARTIALLY_HYDRATED = 2--><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_PARTIALLY_HYDRATED = 2-End--> |
| OH_CLOUD_DISK_PLACEHOLDER_STATE_FULLY_HYDRATED = 3 | 占位符处于完全水合状态，有完整的本地数据。<br>**起始版本：** 26.0.1<br><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_FULLY_HYDRATED = 3--><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_FULLY_HYDRATED = 3-End--> |

### OH_CloudDisk_CallbackType

```c
enum OH_CloudDisk_CallbackType
```

**描述：**

网盘回调类型枚举值。

<!--Device-enum OH_CloudDisk_CallbackType--><!--Device-enum OH_CloudDisk_CallbackType-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

| 枚举项 | 描述 |
| -- | -- |
| OH_CLOUD_DISK_CALLBACK_TYPE_FETCH_DATA = 0 | 从云侧取数，用于水合。<br>**起始版本：** 26.0.1<br><!--Device-OH_CLOUD_DISK_CALLBACK_TYPE_FETCH_DATA = 0--><!--Device-OH_CLOUD_DISK_CALLBACK_TYPE_FETCH_DATA = 0-End--> |
| OH_CLOUD_DISK_CALLBACK_TYPE_CANCEL_FETCH_DATA = 1 | 取消从云侧取数。<br>**起始版本：** 26.0.1<br><!--Device-OH_CLOUD_DISK_CALLBACK_TYPE_CANCEL_FETCH_DATA = 1--><!--Device-OH_CLOUD_DISK_CALLBACK_TYPE_CANCEL_FETCH_DATA = 1-End--> |
| OH_CLOUD_DISK_CALLBACK_TYPE_DEHYDRATE = 2 | 请求脱水授权。<br>**起始版本：** 26.0.1<br><!--Device-OH_CLOUD_DISK_CALLBACK_TYPE_DEHYDRATE = 2--><!--Device-OH_CLOUD_DISK_CALLBACK_TYPE_DEHYDRATE = 2-End--> |

### OH_CloudDisk_HydratePriority

```c
enum OH_CloudDisk_HydratePriority
```

**描述：**

水合优先级枚举值。

<!--Device-enum OH_CloudDisk_HydratePriority--><!--Device-enum OH_CloudDisk_HydratePriority-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

| 枚举项 | 描述 |
| -- | -- |
| OH_CLOUD_DISK_HYDRATE_PRIORITY_LOW = 0 | 低优先级。<br>**起始版本：** 26.0.1<br><!--Device-OH_CLOUD_DISK_HYDRATE_PRIORITY_LOW = 0--><!--Device-OH_CLOUD_DISK_HYDRATE_PRIORITY_LOW = 0-End--> |
| OH_CLOUD_DISK_HYDRATE_PRIORITY_NORMAL = 1 | 常规优先级。<br>**起始版本：** 26.0.1<br><!--Device-OH_CLOUD_DISK_HYDRATE_PRIORITY_NORMAL = 1--><!--Device-OH_CLOUD_DISK_HYDRATE_PRIORITY_NORMAL = 1-End--> |
| OH_CLOUD_DISK_HYDRATE_PRIORITY_HIGH = 2 | 高优先级。<br>**起始版本：** 26.0.1<br><!--Device-OH_CLOUD_DISK_HYDRATE_PRIORITY_HIGH = 2--><!--Device-OH_CLOUD_DISK_HYDRATE_PRIORITY_HIGH = 2-End--> |


## 函数说明

### OH_CloudDisk_RegisterSyncFolderChanges()

```c
CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, void (*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))
```

**描述：**

应用注册一个回调函数，用于获取同步根路径下文件的变更。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, void (*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, void (*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | 表示同步根路径，参考：[CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md)。 |
| void (\*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength) | 注册的回调函数。当同步根路径下文件发生变更时触发。回调数据（syncFolderPath.value、 <br> changeDatas数组及其内部字符串）由系统内部分配且回调返回后不再回收，需在回调函数内使用完毕后 <br> 自行释放（字符串与数组使用delete[]）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) syncFolderPath非法或callback为空。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册或调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[CLOUD_DISK_LISTENER_ALREADY_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 该同步根已注册变更监听。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_UnregisterSyncFolderChanges()

```c
CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath)
```

**描述：**

应用取消注册同步根路径下文件变更的回调。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | 表示同步根路径，参考：[CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) syncFolderPath非法。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册或调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[CLOUD_DISK_LISTENER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 该同步根未注册变更监听。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_GetSyncFolderChanges()

```c
CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, uint64_t startUsn, size_t count, CloudDisk_ChangesResult **changesResult)
```

**描述：**

获取同步根路径下的历史操作记录。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, uint64_t startUsn, size_t count, CloudDisk_ChangesResult **changesResult)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, uint64_t startUsn, size_t count, CloudDisk_ChangesResult **changesResult)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | 查询的同步根路径，参考：[CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md)。 |
| uint64_t startUsn | 查询起始的变更序列，范围：[0, 2^64 - 1]。 |
| size_t count | 查询文件变更的数量，范围：[1, 100]。 |
| [CloudDisk_ChangesResult](capi-clouddisk-clouddisk-changesresult.md) \*\*changesResult | 表示查询文件变更的结果。详情请参阅[CloudDisk_ChangesResult](capi-clouddisk-clouddisk-changesresult.md)。该结构体由系统内部分配， <br> 使用完毕后需自行释放：先逐条delete[]释放changeDatas[i]中的fileId.value、parentFileId.value、 <br> relativePathInfo.value，再free()释放changesResult本体。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 参数非法或count超过100。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册或调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[CLOUD_DISK_INVALID_CHANGE_SEQUENCE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) startUsn无效。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_RegisterSyncFolderChangesWithEvents()

```c
CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, const OH_CloudDisk_OperationTypeArray *operationTypes, void (*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))
```

**描述：**

注册用于监听同步根变更的回调函数，并按指定的操作类型筛选事件。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, const OH_CloudDisk_OperationTypeArray *operationTypes, void (*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, const OH_CloudDisk_OperationTypeArray *operationTypes, void (*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] 表示同步根路径，参考：[CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md)。 |
| [const OH_CloudDisk_OperationTypeArray](capi-clouddisk-oh-clouddisk-operationtypearray.md) \*operationTypes | [in] 表示用于筛选文件变更的数组，参考：[OH_CloudDisk_OperationTypeArray](capi-clouddisk-oh-clouddisk-operationtypearray.md)。 |
| void (\*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength) | [in] 注册的回调函数。回调数据（syncFolderPath.value、changeDatas数组及其内部字符串）由系统内部分配且回调返回后 <br> 不再回收，需在回调函数内使用完毕后自行释放（字符串与数组使用delete[]）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) syncFolderPath、operationTypes或callback等参数非法。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册或调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[CLOUD_DISK_LISTENER_ALREADY_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 该同步根已注册变更监听。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_GetSyncFolderChangesWithEvents()

```c
CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, int64_t startUsn, int64_t count, const OH_CloudDisk_OperationTypeArray *operationTypes, CloudDisk_ChangesResult **changesResult)
```

**描述：**

获取同步根路径下按操作类型筛选的变更数据。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, int64_t startUsn, int64_t count, const OH_CloudDisk_OperationTypeArray *operationTypes, CloudDisk_ChangesResult **changesResult)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, int64_t startUsn, int64_t count, const OH_CloudDisk_OperationTypeArray *operationTypes, CloudDisk_ChangesResult **changesResult)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] 表示同步根路径，参考：[CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md)。 |
| int64_t startUsn | [in] 表示起始更新序列号。 |
| int64_t count | [in] 表示文件数量，范围：[1, 100]。 |
| [const OH_CloudDisk_OperationTypeArray](capi-clouddisk-oh-clouddisk-operationtypearray.md) \*operationTypes | [in] 表示用于筛选文件变更的数组，参考：[OH_CloudDisk_OperationTypeArray](capi-clouddisk-oh-clouddisk-operationtypearray.md)。 |
| [CloudDisk_ChangesResult](capi-clouddisk-clouddisk-changesresult.md) \*\*changesResult | [in] 表示文件变更的查询结果，参考：[CloudDisk_ChangesResult](capi-clouddisk-clouddisk-changesresult.md)。该结构体由系统内部分配， <br> 使用完毕后需自行释放：先逐条delete[]释放changeDatas[i]中的fileId.value、parentFileId.value、 <br> relativePathInfo.value，再free()释放changesResult本体。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 参数非法或count超过100。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册或调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[CLOUD_DISK_INVALID_CHANGE_SEQUENCE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) startUsn无效。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_SetFileSyncStates()

```c
CloudDisk_ErrorCode OH_CloudDisk_SetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_FileSyncState fileSyncStates[], size_t bufferLength, CloudDisk_FailedList **failedLists, size_t *failedCount)
```

**描述：**

应用设置同步根路径下文件的同步状态。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_SetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_FileSyncState fileSyncStates[], size_t bufferLength, CloudDisk_FailedList **failedLists, size_t *failedCount)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_SetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_FileSyncState fileSyncStates[], size_t bufferLength, CloudDisk_FailedList **failedLists, size_t *failedCount)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | 待设置的同步根路径，参考：[CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md)。 |
| [const CloudDisk_FileSyncState](capi-clouddisk-clouddisk-filesyncstate.md) fileSyncStates[] | 指定文件路径及其目标同步状态的[CloudDisk_FileSyncState](capi-clouddisk-clouddisk-filesyncstate.md)数组。 |
| size_t bufferLength | 待设置同步状态数组的长度，范围：[1, 100]。 |
| [CloudDisk_FailedList](capi-clouddisk-clouddisk-failedlist.md) \*\*failedLists | 输出参数。返回一个指向[CloudDisk_FailedList](capi-clouddisk-clouddisk-failedlist.md)数组的指针，该数组包含设置失败的文件。 <br> 设置失败数量大于0时返回有效指针，由系统内部分配，使用完毕后需先逐元素delete[]释放pathInfo.value， <br> 再delete[]释放数组本身；失败数量为0时返回nullptr。 |
| size_t \*failedCount | 输出参数。设置同步状态失败的文件列表数组长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 参数非法、文件列表为空或长度超过100。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册或调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_GetFileSyncStates()

```c
CloudDisk_ErrorCode OH_CloudDisk_GetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo paths[], size_t bufferLength, CloudDisk_ResultList **resultLists, size_t *resultCount)
```

**描述：**

应用查询同步根路径下文件同步状态。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo paths[], size_t bufferLength, CloudDisk_ResultList **resultLists, size_t *resultCount)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo paths[], size_t bufferLength, CloudDisk_ResultList **resultLists, size_t *resultCount)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | 待查询的同步根路径，参考：[CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md)。 |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) paths[] | 待查询的文件路径数组。 |
| size_t bufferLength | 待查询的文件路径数组的长度，范围：[1, 100]。 |
| [CloudDisk_ResultList](capi-clouddisk-clouddisk-resultlist.md) \*\*resultLists | 输出参数。返回一个查询到的文件同步操作结果，详情可参考：[CloudDisk_ResultList](capi-clouddisk-clouddisk-resultlist.md)。 <br> 查询结果数量大于0时返回有效指针，由系统内部分配，使用完毕后需先逐元素delete[]释放pathInfo.value， <br> 再delete[]释放数组本身；结果数量为0时返回nullptr。 |
| size_t \*resultCount | 输出参数。返回查询结果的数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 参数非法、文件列表为空或长度超过100。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册或调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_RegisterSyncFolder()

```c
CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolder(const CloudDisk_SyncFolder *syncFolder)
```

**描述：**

应用注册同步根。入参syncFolder及其内部字符串由调用方构造与管理，本接口仅拷贝其内容，不接管其所有权。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolder(const CloudDisk_SyncFolder *syncFolder)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolder(const CloudDisk_SyncFolder *syncFolder)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const CloudDisk_SyncFolder](capi-clouddisk-clouddisk-syncfolder.md) \*syncFolder | 待注册的同步根路径，参考：[CloudDisk_SyncFolder](capi-clouddisk-clouddisk-syncfolder.md)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | 如果接口调用成功，返回[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)；否则返回网盘管理模块的错误码[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。 |

### OH_CloudDisk_UnregisterSyncFolder()

```c
CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)
```

**描述：**

应用取消注册同步根。取消注册时自动批量清理同步根下的占位符文件：未水合/部分水合的占位符被删除，完全水合的文件保留（移除占位符标记）。 若同步根路径来自OH_CloudDisk_GetSyncFolders()的输出，取消注册完成后仍需释放该查询结果。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | 需要取消注册的同步根路径，参考：[CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | 如果接口调用成功，返回[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)；否则返回网盘管理模块的错误码[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。 |

### OH_CloudDisk_ActiveSyncFolder()

```c
CloudDisk_ErrorCode OH_CloudDisk_ActiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)
```

**描述：**

应用激活同步根。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_ActiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_ActiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | 需要激活监听的同步根路径，参考：[CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | 如果接口调用成功，返回[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)；否则返回网盘管理模块的错误码[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。 |

### OH_CloudDisk_DeactiveSyncFolder()

```c
CloudDisk_ErrorCode OH_CloudDisk_DeactiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)
```

**描述：**

应用取消激活同步根。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_DeactiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_DeactiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | 取消激活监听的同步根路径，参考：[CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | 如果接口调用成功，返回[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)；否则返回网盘管理模块的错误码[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。 |

### OH_CloudDisk_GetSyncFolders()

```c
CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolders(CloudDisk_SyncFolder **syncFolders, size_t *count)
```

**描述：**

应用获取所有同步根。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolders(CloudDisk_SyncFolder **syncFolders, size_t *count)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolders(CloudDisk_SyncFolder **syncFolders, size_t *count)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [CloudDisk_SyncFolder](capi-clouddisk-clouddisk-syncfolder.md) \*\*syncFolders | 输出参数。返回同步根路径数组[CloudDisk_SyncFolder](capi-clouddisk-clouddisk-syncfolder.md)。该数组及其内部字符串由系统内部分配， <br> 使用完毕后需自行释放：先逐元素delete[]释放path.value与displayNameInfo.customAlias，再delete[]释放数组本身。 |
| size_t \*count | 输出参数。当前应用注册的所有同步根的数量。当没有同步根时为0，此时返回的数组指针仍需释放。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | 如果接口调用成功，返回[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)；否则返回网盘管理模块的错误码[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。 |

### OH_CloudDisk_UpdateCustomAlias()

```c
CloudDisk_ErrorCode OH_CloudDisk_UpdateCustomAlias(const CloudDisk_SyncFolderPath syncFolderPath, const char *customAlias, size_t customAliasLength)
```

**描述：**

应用更新同步根别名。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_UpdateCustomAlias(const CloudDisk_SyncFolderPath syncFolderPath, const char *customAlias, size_t customAliasLength)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_UpdateCustomAlias(const CloudDisk_SyncFolderPath syncFolderPath, const char *customAlias, size_t customAliasLength)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | 待更新别名的同步根路径，参考：[CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md)。 |
| const char \*customAlias | 用户定义的别名，不能包含字符：\\\/\*\?\<\>\|\:\"，以及不能以"."、".."和纯空格作为完整名称。 |
| size_t customAliasLength | 用户定义的别名长度，范围：[0, 255]。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | 如果接口调用成功，返回[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)；否则返回网盘管理模块的错误码[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。 |

### OH_CloudDisk_CreatePlaceholder()

```c
CloudDisk_ErrorCode OH_CloudDisk_CreatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo *customInfo)
```

**描述：**

在已注册的同步根路径下创建占位符文件。创建时系统将本地文件大小设置为placeholderInfo中 预设的logicalSize，系统不保障本地占位符文件与云侧文件大小的一致性，应用需通过 OH_CloudDisk_UpdatePlaceholder()接口保障本地占位符文件的元数据与云侧文件元数据的一致性。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_CreatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo *customInfo)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_CreatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo *customInfo)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | 已注册同步根路径。 |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | 同步根内相对路径。路径不能为空，不能以"/"开头或结尾，且不能包含"./"、"../"路径段。 |
| [const OH_CloudDisk_PlaceholderInfo](capi-clouddisk-oh-clouddisk-placeholderinfo.md) placeholderInfo | 占位符文件元数据信息。 |
| [const OH_CloudDisk_PlaceholderCustomInfo](capi-clouddisk-oh-clouddisk-placeholdercustominfo.md) \*customInfo | 可选的不透明自定义信息。传NULL表示不提供。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) syncFolderPath或relativePathInfo非法，或customInfo非法或自定义信息长度超过1024字节。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册或调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径或父目录不存在。</li> <li>[OH_CLOUD_DISK_FILE_ALREADY_EXISTS](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标文件已存在。</li> <li>[OH_CLOUD_DISK_NOT_A_DIRECTORY](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 父路径中存在非目录路径段。</li> <li>[OH_CLOUD_DISK_FILE_TOO_LARGE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) logicalSize超过支持的最大文件大小。</li> <li>[OH_CLOUD_DISK_NAME_TOO_LONG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 文件名或路径过长。</li> <li>[OH_CLOUD_DISK_NO_SPACE_LEFT](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 可用空间不足。</li> <li>[CLOUD_DISK_PERMISSION_DENIED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 因权限不足操作被拒绝。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_IsPlaceholderFile()

```c
CloudDisk_ErrorCode OH_CloudDisk_IsPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, bool *isPlaceholder)
```

**描述：**

检查同步根中的文件是否为占位符文件。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_IsPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, bool *isPlaceholder)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_IsPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, bool *isPlaceholder)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | 已注册同步根路径。 |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | 同步根内相对路径。 |
| bool \*isPlaceholder | 输出参数。仅当返回值为[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)时有效。 如果文件是占位符文件，则返回true；否则返回false；返回[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)时该值保持不变，返回其他错误码时置false。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 参数非法或目标是目录。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册或调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[OH_CLOUD_DISK_FILE_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标文件不存在。</li> <li>[OH_CLOUD_DISK_INVALID_PLACEHOLDER_STATE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 占位符状态无效。</li> <li>[OH_CLOUD_DISK_NOT_A_DIRECTORY](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 父路径中存在非目录路径段。</li> <li>[OH_CLOUD_DISK_NAME_TOO_LONG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 文件名或路径过长。</li> <li>[CLOUD_DISK_PERMISSION_DENIED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 因权限不足操作被拒绝。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_GetPlaceholderState()

```c
CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderState(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, OH_CloudDisk_PlaceholderState *state)
```

**描述：**

获取已注册同步根中文件的占位符状态。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderState(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, OH_CloudDisk_PlaceholderState *state)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderState(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, OH_CloudDisk_PlaceholderState *state)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] 已注册同步根路径。 |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | [in] 同步根内相对路径。 |
| [OH_CloudDisk_PlaceholderState](capi-oh-cloud-disk-manager-h.md#oh_clouddisk_placeholderstate) \*state | [out] 输出参数。占位符状态。错误时设置为[OH_CLOUD_DISK_PLACEHOLDER_STATE_NONE](capi-oh-cloud-disk-manager-h.md#oh_clouddisk_placeholderstate)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 参数非法或目标是目录。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册或调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[OH_CLOUD_DISK_FILE_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标文件不存在。</li> <li>[OH_CLOUD_DISK_INVALID_PLACEHOLDER_STATE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 占位符状态无效。</li> <li>[OH_CLOUD_DISK_NOT_A_DIRECTORY](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 父路径中存在非目录路径段。</li> <li>[OH_CLOUD_DISK_NAME_TOO_LONG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 文件名或路径过长。</li> <li>[CLOUD_DISK_PERMISSION_DENIED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 因权限不足操作被拒绝。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_ConvertPlaceholderToFile()

```c
CloudDisk_ErrorCode OH_CloudDisk_ConvertPlaceholderToFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)
```

**描述：**

将占位符文件转换为0字节普通文件，转换后原占位符内容将被丢弃。若目标文件存在未上传的本地修改， 转换将导致修改丢失，调用前应确认本地修改已上传。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_ConvertPlaceholderToFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_ConvertPlaceholderToFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | 已注册同步根路径。 |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | 同步根内相对路径。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 参数非法或目标是目录。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_UNAUTHORIZED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[OH_CLOUD_DISK_FILE_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标文件不存在。</li> <li>[OH_CLOUD_DISK_NOT_A_PLACEHOLDER](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标文件不是占位符。</li> <li>[OH_CLOUD_DISK_HYDRATE_IN_PROGRESS](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 存在进行中的水合任务。</li> <li>[OH_CLOUD_DISK_INVALID_PLACEHOLDER_STATE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 占位符状态无效。</li> <li>[OH_CLOUD_DISK_NOT_A_DIRECTORY](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 父路径中存在非目录路径段。</li> <li>[OH_CLOUD_DISK_NAME_TOO_LONG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 文件名或路径过长。</li> <li>[OH_CLOUD_DISK_NO_SPACE_LEFT](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 可用空间不足。</li> <li>[CLOUD_DISK_PERMISSION_DENIED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 因权限不足操作被拒绝。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_MarkFileAsPlaceholder()

```c
CloudDisk_ErrorCode OH_CloudDisk_MarkFileAsPlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)
```

**描述：**

将普通文件标记为完全水合的占位符文件，不改变其数据或元数据。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_MarkFileAsPlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_MarkFileAsPlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] 已注册同步根路径。 |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | [in] 同步根内相对路径。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 参数非法或目标是目录。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_UNAUTHORIZED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[OH_CLOUD_DISK_FILE_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标文件不存在。</li> <li>[OH_CLOUD_DISK_IS_A_PLACEHOLDER](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标文件已是占位符。</li> <li>[OH_CLOUD_DISK_HYDRATE_IN_PROGRESS](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 存在进行中的水合任务。</li> <li>[OH_CLOUD_DISK_INVALID_PLACEHOLDER_STATE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 占位符状态无效。</li> <li>[OH_CLOUD_DISK_NOT_A_DIRECTORY](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 父路径中存在非目录路径段。</li> <li>[OH_CLOUD_DISK_NAME_TOO_LONG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 文件名或路径过长。</li> <li>[OH_CLOUD_DISK_NO_SPACE_LEFT](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 可用空间不足。</li> <li>[CLOUD_DISK_PERMISSION_DENIED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 因权限不足操作被拒绝。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_UnmarkPlaceholderFile()

```c
CloudDisk_ErrorCode OH_CloudDisk_UnmarkPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)
```

**描述：**

将完全水合的占位符文件转换为普通文件，不改变其数据或元数据。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnmarkPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnmarkPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] 已注册同步根路径。 |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | [in] 同步根内相对路径。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 参数非法或目标是目录。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_UNAUTHORIZED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[OH_CLOUD_DISK_FILE_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标文件不存在。</li> <li>[OH_CLOUD_DISK_NOT_A_PLACEHOLDER](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标文件不是占位符。</li> <li>[OH_CLOUD_DISK_PLACEHOLDER_NOT_FULLY_HYDRATED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标文件未完全水合。</li> <li>[OH_CLOUD_DISK_HYDRATE_IN_PROGRESS](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 存在进行中的水合任务。</li> <li>[OH_CLOUD_DISK_INVALID_PLACEHOLDER_STATE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 占位符状态无效。</li> <li>[OH_CLOUD_DISK_NOT_A_DIRECTORY](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 父路径中存在非目录路径段。</li> <li>[OH_CLOUD_DISK_NAME_TOO_LONG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 文件名或路径过长。</li> <li>[OH_CLOUD_DISK_NO_SPACE_LEFT](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 可用空间不足。</li> <li>[CLOUD_DISK_PERMISSION_DENIED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 因权限不足操作被拒绝。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_UpdatePlaceholder()

```c
CloudDisk_ErrorCode OH_CloudDisk_UpdatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo *customInfo)
```

**描述：**

更新同步根路径下文件的元数据，仅支持占位符文件（不支持普通文件）。更新会清空本地已水合数据， 占位符回到未水合状态。若已水合数据中存在未上传的本地修改，清空将导致修改丢失，调用前应确认本地修改已上传。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_UpdatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo *customInfo)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_UpdatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo *customInfo)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] 已注册同步根路径。 |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | [in] 同步根内相对路径。 |
| [const OH_CloudDisk_PlaceholderInfo](capi-clouddisk-oh-clouddisk-placeholderinfo.md) placeholderInfo | [in] 待更新的占位符文件元数据信息。 |
| [const OH_CloudDisk_PlaceholderCustomInfo](capi-clouddisk-oh-clouddisk-placeholdercustominfo.md) \*customInfo | [in] 可选的不透明自定义信息。传NULL表示保留现有值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 参数非法或目标是目录。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_UNAUTHORIZED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[OH_CLOUD_DISK_FILE_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标文件不存在。</li> <li>[OH_CLOUD_DISK_NOT_A_PLACEHOLDER](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标不是占位符。</li> <li>[OH_CLOUD_DISK_HYDRATE_IN_PROGRESS](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 存在进行中的水合任务。</li> <li>[OH_CLOUD_DISK_INVALID_PLACEHOLDER_STATE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 占位符状态无效。</li> <li>[OH_CLOUD_DISK_FILE_TOO_LARGE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) logicalSize超过支持的最大文件大小。</li> <li>[OH_CLOUD_DISK_NOT_A_DIRECTORY](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 父路径中存在非目录路径段。</li> <li>[OH_CLOUD_DISK_NAME_TOO_LONG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 文件名或路径过长。</li> <li>[OH_CLOUD_DISK_NO_SPACE_LEFT](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 可用空间不足。</li> <li>[CLOUD_DISK_PERMISSION_DENIED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 因权限不足操作被拒绝。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_GetPlaceholderCustomInfo()

```c
CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderCustomInfo(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, uint8_t *dataBuf, size_t *inOutDataLength)
```

**描述：**

获取与占位符关联的不透明自定义信息。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderCustomInfo(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, uint8_t *dataBuf, size_t *inOutDataLength)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderCustomInfo(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, uint8_t *dataBuf, size_t *inOutDataLength)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] 已注册同步根路径。 |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | [in] 同步根内相对路径。 |
| uint8_t \*dataBuf | [out] 调用方分配的输出缓冲区。 |
| size_t \*inOutDataLength | [out] 输入为预分配的缓冲区容量，输出为实际数据长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 路径非法、输出参数非法或自定义信息缓冲区不足。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_UNAUTHORIZED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[OH_CLOUD_DISK_FILE_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标文件不存在。</li> <li>[OH_CLOUD_DISK_NOT_A_PLACEHOLDER](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标不是占位符。</li> <li>[OH_CLOUD_DISK_INVALID_PLACEHOLDER_STATE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 占位符状态无效。</li> <li>[OH_CLOUD_DISK_PLACEHOLDER_CUSTOM_INFO_NOT_FOUND](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 占位符不存在自定义信息。</li> <li>[OH_CLOUD_DISK_NOT_A_DIRECTORY](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 父路径中存在非目录路径段。</li> <li>[OH_CLOUD_DISK_NAME_TOO_LONG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 文件名或路径过长。</li> <li>[CLOUD_DISK_PERMISSION_DENIED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 因权限不足操作被拒绝。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 自定义信息超长、读取期间长度变化或发生其他可重试情况，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_RegisterCallbackTable()

```c
CloudDisk_ErrorCode OH_CloudDisk_RegisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath, void (*callback)(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext))
```

**描述：**

注册用于水合和脱水请求的回调表。不同回调类型的处理方式如下：

- FETCH_DATA：异步通知，应用必须在回调返回前深拷贝请求，并在稍后调用OH_CloudDisk_Execute响应。
- CANCEL_FETCH_DATA：异步通知，应用可停止对应的取数任务，或调用OH_CloudDisk_Execute取消（无需携带响应数据）。
- DEHYDRATE：同步通知，在回调返回前完成处理。 回调请求中的所有指针均为借用指针，仅在回调返回前有效。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath, void (*callback)(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext))--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath, void (*callback)(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext))-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] 已注册同步根路径。 |
| void (\*callback)(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext) | [in] 注册的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) syncFolderPath非法或callback为空。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_UNAUTHORIZED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[OH_CLOUD_DISK_CALLBACK_ALREADY_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 该同步根已注册回调表。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

**参考：**

[OH_CloudDisk_UnregisterCallbackTable()](capi-oh-cloud-disk-manager-h.md#oh_clouddisk_unregistercallbacktable)


### OH_CloudDisk_UnregisterCallbackTable()

```c
CloudDisk_ErrorCode OH_CloudDisk_UnregisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath)
```

**描述：**

取消注册用于水合和脱水请求的回调表。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnregisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnregisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] 已注册同步根路径。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) syncFolderPath非法。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_UNAUTHORIZED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[OH_CLOUD_DISK_CALLBACK_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 该同步根未注册回调表。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_Execute()

```c
CloudDisk_ErrorCode OH_CloudDisk_Execute(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext, OH_CloudDisk_CallbackResponse rsp)
```

**描述：**

响应回调请求，将获取的数据块写入活跃的占位符水合任务。单个数据块不能超过128KiB。 函数在返回前会拷贝所有输入字段和数据。水合总量以首次回传的fetchData.totalSize为准， 后续回传需保持一致。取消取数回调类型调用本接口时无需在rsp中携带响应数据，本接口将直接取消对应的水合任务。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_Execute(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext, OH_CloudDisk_CallbackResponse rsp)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_Execute(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext, OH_CloudDisk_CallbackResponse rsp)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_CloudDisk_CallbackReqHead](capi-clouddisk-oh-clouddisk-callbackreqhead.md) reqHead | [in] 回调请求头。 |
| [OH_CloudDisk_CallbackContext](capi-clouddisk-oh-clouddisk-callbackcontext.md) reqContext | [in] 回调请求上下文。 |
| [OH_CloudDisk_CallbackResponse](capi-clouddisk-oh-clouddisk-callbackresponse.md) rsp | [in] 应用回传的数据块（取数响应）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 参数、分片边界、totalSize或请求路径与任务不匹配。</li> <li>[OH_CLOUD_DISK_CALLBACK_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根解析失败、回调表未注册或回调提供方与任务不匹配。</li> <li>[OH_CLOUD_DISK_NO_HYDRATION_IN_PROGRESS](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) reqKey对应的水合任务不存在或已完成。</li> <li>[OH_CLOUD_DISK_CANCELLED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 任务已取消或取消后仍回传数据。</li> <li>[OH_CLOUD_DISK_FILE_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 完成任务时目标文件不存在。</li> <li>[OH_CLOUD_DISK_INVALID_PLACEHOLDER_STATE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 完成任务时占位符状态无效。</li> <li>[OH_CLOUD_DISK_NO_SPACE_LEFT](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 写入或回拷数据时空间不足。</li> <li>[OH_CLOUD_DISK_FILE_TOO_LARGE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 写入或回拷数据时文件过大。</li> <li>[CLOUD_DISK_PERMISSION_DENIED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 写入或回拷数据时权限不足。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 任务仍在排队、写入无进展、传输中目标被删除或发生其他可重试情况，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_HydratePlaceholder()

```c
CloudDisk_ErrorCode OH_CloudDisk_HydratePlaceholder(const CloudDisk_SyncFolderPath *syncFolderPath, const CloudDisk_PathInfo *filePath, OH_CloudDisk_CallbackType type, OH_CloudDisk_HydratePriority priority)
```

**描述：**

主动水合占位符文件或取消水合。取消水合时，已收到的部分数据保留在文件中， 文件处于部分水合状态，后续可再次调用本接口重新发起水合。 该函数在任务提交后返回，不等待回调或文件水合完成。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_HydratePlaceholder(const CloudDisk_SyncFolderPath *syncFolderPath, const CloudDisk_PathInfo *filePath, OH_CloudDisk_CallbackType type, OH_CloudDisk_HydratePriority priority)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_HydratePlaceholder(const CloudDisk_SyncFolderPath *syncFolderPath, const CloudDisk_PathInfo *filePath, OH_CloudDisk_CallbackType type, OH_CloudDisk_HydratePriority priority)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath \*syncFolderPath | [in] 已注册同步根路径。 |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) \*filePath | [in] 同步根内相对路径。 |
| [OH_CloudDisk_CallbackType](capi-oh-cloud-disk-manager-h.md#oh_clouddisk_callbacktype) type | [in] 水合或取消水合的回调类型。 |
| [OH_CloudDisk_HydratePriority](capi-oh-cloud-disk-manager-h.md#oh_clouddisk_hydratepriority) priority | [in] 水合优先级。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 任务已排队或取消。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 路径非法、type不是FETCH_DATA或CANCEL_FETCH_DATA、priority不在[0, 2]，或FETCH_DATA时目标为目录。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_UNAUTHORIZED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[OH_CLOUD_DISK_FILE_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) FETCH_DATA时目标文件不存在。</li> <li>[OH_CLOUD_DISK_NOT_A_PLACEHOLDER](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) FETCH_DATA时目标不是占位符。</li> <li>[OH_CLOUD_DISK_ALREADY_HYDRATED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) FETCH_DATA时目标已完全水合。</li> <li>[OH_CLOUD_DISK_HYDRATE_IN_PROGRESS](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) FETCH_DATA时存在进行中的水合任务。</li> <li>[OH_CLOUD_DISK_INVALID_PLACEHOLDER_STATE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) FETCH_DATA时占位符状态无效。</li> <li>[OH_CLOUD_DISK_CALLBACK_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) FETCH_DATA时该同步根未注册回调表。</li> <li>[OH_CLOUD_DISK_NO_HYDRATION_IN_PROGRESS](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) CANCEL_FETCH_DATA时不存在进行中的水合任务。</li> <li>[OH_CLOUD_DISK_NOT_A_DIRECTORY](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 父路径中存在非目录路径段。</li> <li>[OH_CLOUD_DISK_NAME_TOO_LONG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 文件名或路径过长。</li> <li>[CLOUD_DISK_PERMISSION_DENIED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 因权限不足操作被拒绝。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_DehydrateFile()

```c
CloudDisk_ErrorCode OH_CloudDisk_DehydrateFile(const CloudDisk_SyncFolderPath *syncFolderPath, const CloudDisk_PathInfo *filePath)
```

**描述：**

在应用授权后对完全或部分水合的占位符文件执行脱水操作。对于部分水合的占位符，已水合的数据将被丢弃； 对未水合的占位符调用直接返回成功，无实际动作。目标不能处于水合进行中。 若目标文件存在未上传的本地修改，脱水将导致修改丢失，应用应在确认本地修改已上传后再允许脱水。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_DehydrateFile(const CloudDisk_SyncFolderPath *syncFolderPath, const CloudDisk_PathInfo *filePath)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_DehydrateFile(const CloudDisk_SyncFolderPath *syncFolderPath, const CloudDisk_PathInfo *filePath)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const CloudDisk_SyncFolderPath \*syncFolderPath | [in] 已注册同步根路径。 |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) \*filePath | [in] 同步根内相对路径。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | <ul> <li>[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 接口调用成功。</li> <li>[CLOUD_DISK_INVALID_ARG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 参数非法或目标是目录。</li> <li>[CLOUD_DISK_SYNC_FOLDER_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根未注册。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_UNAUTHORIZED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 调用方不是同步根属主。</li> <li>[CLOUD_DISK_SYNC_FOLDER_PATH_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 同步根路径不存在。</li> <li>[OH_CLOUD_DISK_FILE_NOT_EXIST](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标文件不存在。</li> <li>[OH_CLOUD_DISK_NOT_A_PLACEHOLDER](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 目标不是占位符。</li> <li>[OH_CLOUD_DISK_HYDRATE_IN_PROGRESS](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 存在进行中的水合任务。</li> <li>[OH_CLOUD_DISK_INVALID_PLACEHOLDER_STATE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 占位符状态无效。</li> <li>[OH_CLOUD_DISK_CALLBACK_NOT_REGISTERED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 状态为2或3且该同步根未注册回调表。</li> <li>[OH_CLOUD_DISK_DEHYDRATE_DENIED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 应用在DEHYDRATE回调中拒绝脱水。</li> <li>[OH_CLOUD_DISK_NOT_A_DIRECTORY](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 父路径中存在非目录路径段。</li> <li>[OH_CLOUD_DISK_NAME_TOO_LONG](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 文件名或路径过长。</li> <li>[OH_CLOUD_DISK_NO_SPACE_LEFT](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 可用空间不足。</li> <li>[CLOUD_DISK_PERMISSION_DENIED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 因权限不足操作被拒绝。</li> <li>[CLOUD_DISK_NOT_SUPPORTED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 当前设备不支持此功能。</li> <li>[CLOUD_DISK_IPC_FAILED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 云盘服务不可用或IPC通信失败。</li> <li>[CLOUD_DISK_TRY_AGAIN](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) 操作临时失败，可稍后重试。</li> <li>其他错误码见[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)。</li> </ul> |

### OH_CloudDisk_RegisterSyncFolderEx()

```c
CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderEx(const OH_CloudDisk_SyncFolderEx *syncFolder)
```

**描述：**

使用占位符支持信息注册同步根。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderEx(const OH_CloudDisk_SyncFolderEx *syncFolder)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderEx(const OH_CloudDisk_SyncFolderEx *syncFolder)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_CloudDisk_SyncFolderEx](capi-clouddisk-oh-clouddisk-syncfolderex.md) \*syncFolder | 指示具有占位符支持的同步根。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | 如果操作成功，则返回[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)；<br> 否则返回[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)中定义的错误代码。 |

### OH_CloudDisk_GetSyncFoldersEx()

```c
CloudDisk_ErrorCode OH_CloudDisk_GetSyncFoldersEx(OH_CloudDisk_SyncFolderEx **syncFolders, size_t *count)
```

**描述：**

获取具有占位符支持信息的同步根。

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFoldersEx(OH_CloudDisk_SyncFolderEx **syncFolders, size_t *count)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFoldersEx(OH_CloudDisk_SyncFolderEx **syncFolders, size_t *count)-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CloudDisk_SyncFolderEx](capi-clouddisk-oh-clouddisk-syncfolderex.md) \*\*syncFolders | 输出参数。 <br> 返回[OH_CloudDisk_SyncFolderEx](capi-clouddisk-oh-clouddisk-syncfolderex.md)的数组，用于存储同步根。该数组及其内部字符串由系统内部分配， <br> 使用完毕后需自行释放：先逐元素delete[]释放path.value与displayNameInfo.customAlias，再delete[]释放数组本身。 |
| size_t \*count | 输出参数。返回同步根的数量。当没有同步根时为0，此时返回的数组指针仍需释放。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | 如果操作成功，则返回[CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)；<br> 否则返回[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode)中定义的错误代码。 |


