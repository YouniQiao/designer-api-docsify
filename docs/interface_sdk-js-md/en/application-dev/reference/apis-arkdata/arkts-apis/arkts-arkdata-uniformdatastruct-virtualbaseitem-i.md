# VirtualBaseItem

```TypeScript
interface VirtualBaseItem
```

Represents the common metadata of a virtual file or directory.

**Since:** 26.1.0

<!--Device-uniformDataStruct-interface VirtualBaseItem--><!--Device-uniformDataStruct-interface VirtualBaseItem-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core

## Modules to Import

```TypeScript
import { uniformDataStruct } from '@kit.ArkData';
```

## modifyTime

```TypeScript
modifyTime: number
```

Latest modification time, expressed in Unix timestamp, in ms.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-VirtualBaseItem-modifyTime: long--><!--Device-VirtualBaseItem-modifyTime: long-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core

## name

```TypeScript
name: string
```

Node name, which contains a maximum of 255 bytes. It cannot be empty, `. `, `.. `, or contain slashes, backslashes, or null characters. The names of subnodes in the same directory must be unique.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-VirtualBaseItem-name: string--><!--Device-VirtualBaseItem-name: string-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core

## type

```TypeScript
readonly type: 'file' | 'dir'
```

Node type. file indicates the file type, and dir indicates the directory type.

**Type:** 'file' &#124; 'dir'

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-VirtualBaseItem-readonly type: 'file' | 'dir'--><!--Device-VirtualBaseItem-readonly type: 'file' | 'dir'-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core
