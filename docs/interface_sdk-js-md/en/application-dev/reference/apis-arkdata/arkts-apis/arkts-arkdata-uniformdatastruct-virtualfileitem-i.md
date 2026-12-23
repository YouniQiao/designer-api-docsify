# VirtualFileItem

```TypeScript
interface VirtualFileItem extends VirtualBaseItem
```

Basic information about a virtual file. Inherited from VirtualBaseItem.

**Inheritance/Implementation:** VirtualFileItem extends [VirtualBaseItem](arkts-arkdata-uniformdatastruct-virtualbaseitem-i.md)

**Since:** 26.1.0

<!--Device-uniformDataStruct-interface VirtualFileItem extends VirtualBaseItem--><!--Device-uniformDataStruct-interface VirtualFileItem extends VirtualBaseItem-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core

## Modules to Import

```TypeScript
import { uniformDataStruct } from '@kit.ArkData';
```

## id

```TypeScript
id: string
```

ID of the file transferred to the virtual file for callback. The maximum length is 1024 bytes. Different files must use different IDs.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-VirtualFileItem-id: string--><!--Device-VirtualFileItem-id: string-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core

## size

```TypeScript
size: number
```

File size, in bytes. The value must be a non-negative integer. The value 0 indicates that the file is empty.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-VirtualFileItem-size: long--><!--Device-VirtualFileItem-size: long-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core

## type

```TypeScript
readonly type: 'file'
```

File item discriminator.

**Type:** 'file'

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-VirtualFileItem-readonly type: 'file'--><!--Device-VirtualFileItem-readonly type: 'file'-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core
