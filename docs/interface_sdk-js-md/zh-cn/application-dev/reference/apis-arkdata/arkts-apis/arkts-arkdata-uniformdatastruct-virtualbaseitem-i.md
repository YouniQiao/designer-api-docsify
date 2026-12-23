# VirtualBaseItem

```TypeScript
interface VirtualBaseItem
```

表示虚拟文件或目录的公共元数据。

**起始版本：** 26.1.0

<!--Device-uniformDataStruct-interface VirtualBaseItem--><!--Device-uniformDataStruct-interface VirtualBaseItem-End-->

**系统能力：** SystemCapability.DistributedDataManager.UDMF.Core

## 导入模块

```TypeScript
import { uniformDataStruct } from '@kit.ArkData';
```

## modifyTime

```TypeScript
modifyTime: number
```

最近的修改时间，以Unix时间戳表示，单位为ms。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-VirtualBaseItem-modifyTime: long--><!--Device-VirtualBaseItem-modifyTime: long-End-->

**系统能力：** SystemCapability.DistributedDataManager.UDMF.Core

## name

```TypeScript
name: string
```

节点名称，最多255字节，不能为空、`.`、`..`，也不能包含斜杠、反斜杠或空字符。同一目录下子节点名称不得重复。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-VirtualBaseItem-name: string--><!--Device-VirtualBaseItem-name: string-End-->

**系统能力：** SystemCapability.DistributedDataManager.UDMF.Core

## type

```TypeScript
readonly type: 'file' | 'dir'
```

节点类型，file为文件类型，dir为目录类型。

**类型：** 'file' &#124; 'dir'

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-VirtualBaseItem-readonly type: 'file' | 'dir'--><!--Device-VirtualBaseItem-readonly type: 'file' | 'dir'-End-->

**系统能力：** SystemCapability.DistributedDataManager.UDMF.Core
