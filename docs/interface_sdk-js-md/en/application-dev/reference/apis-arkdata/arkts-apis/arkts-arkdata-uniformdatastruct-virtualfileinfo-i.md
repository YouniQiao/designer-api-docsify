# VirtualFileInfo

```TypeScript
interface VirtualFileInfo
```

This interface is used to configure the root node information of a virtual file or directory, and callbacks for obtaining file metadata, reading file content, and canceling pending tasks.

**Since:** 26.1.0

<!--Device-uniformDataStruct-interface VirtualFileInfo--><!--Device-uniformDataStruct-interface VirtualFileInfo-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core

## Modules to Import

```TypeScript
import { uniformDataStruct } from '@kit.ArkData';
```

## itemInfo

```TypeScript
itemInfo: VirtualItemType
```

Virtual file or directory used as the root item.

**Type:** [VirtualItemType](arkts-arkdata-uniformdatastruct-virtualitemtype-t.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-VirtualFileInfo-itemInfo: VirtualItemType--><!--Device-VirtualFileInfo-itemInfo: VirtualItemType-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core

## onCancel

```TypeScript
onCancel?: VirtualFileOnCancel
```

Cancel the callback. This parameter is left blank by default. If this parameter is left blank, the cancellation is successful and no callback notification is sent to the provider.

**Type:** [VirtualFileOnCancel](arkts-arkdata-uniformdatastruct-virtualfileoncancel-t.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-VirtualFileInfo-onCancel?: VirtualFileOnCancel--><!--Device-VirtualFileInfo-onCancel?: VirtualFileOnCancel-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core

## onRead

```TypeScript
onRead: VirtualFileOnRead
```

Callback for reading file content.

**Type:** [VirtualFileOnRead](arkts-arkdata-uniformdatastruct-virtualfileonread-t.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-VirtualFileInfo-onRead: VirtualFileOnRead--><!--Device-VirtualFileInfo-onRead: VirtualFileOnRead-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core

## onStat

```TypeScript
onStat?: VirtualFileOnStat
```

File metadata callback. The mandatory file size cannot be replaced. The default value is empty.

**Type:** [VirtualFileOnStat](arkts-arkdata-uniformdatastruct-virtualfileonstat-t.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-VirtualFileInfo-onStat?: VirtualFileOnStat--><!--Device-VirtualFileInfo-onStat?: VirtualFileOnStat-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core
