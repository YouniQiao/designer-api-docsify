# VirtualDirItem

```TypeScript
interface VirtualDirItem extends VirtualBaseItem
```

Represents a virtual directory and its optional children. The directory does not require a file size. Inherited from VirtualBaseItem. A single virtual file tree can contain a maximum of 4096 nodes, including the root node, all directories, and file nodes. The depth of the root node is 0, and the depth of subnodes is increased by 1 layer by layer. The maximum depth is 64.

**Inheritance/Implementation:** VirtualDirItem extends [VirtualBaseItem](arkts-arkdata-uniformdatastruct-virtualbaseitem-i.md)

**Since:** 26.1.0

<!--Device-uniformDataStruct-interface VirtualDirItem extends VirtualBaseItem--><!--Device-uniformDataStruct-interface VirtualDirItem extends VirtualBaseItem-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core

## Modules to Import

```TypeScript
import { uniformDataStruct } from '@kit.ArkData';
```

## subItems

```TypeScript
subItems?: Array<VirtualItemType>
```

List of subfiles and subdirectories in the current directory. If this parameter is not set or is an empty array, the directory is empty.

**Type:** Array&lt;[VirtualItemType](arkts-arkdata-uniformdatastruct-virtualitemtype-t.md)&gt;

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-VirtualDirItem-subItems?: Array<VirtualItemType>--><!--Device-VirtualDirItem-subItems?: Array<VirtualItemType>-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core

## type

```TypeScript
readonly type: 'dir'
```

Node type of a directory.

**Type:** 'dir'

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-VirtualDirItem-readonly type: 'dir'--><!--Device-VirtualDirItem-readonly type: 'dir'-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core
