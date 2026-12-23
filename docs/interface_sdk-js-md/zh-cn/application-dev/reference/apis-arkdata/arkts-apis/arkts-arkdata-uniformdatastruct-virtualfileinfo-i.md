# VirtualFileInfo

```TypeScript
interface VirtualFileInfo
```

用于配置虚拟文件或目录的根节点信息，以及获取文件元数据、读取文件内容和取消待处理任务的回调。

**起始版本：** 26.1.0

<!--Device-uniformDataStruct-interface VirtualFileInfo--><!--Device-uniformDataStruct-interface VirtualFileInfo-End-->

**系统能力：** SystemCapability.DistributedDataManager.UDMF.Core

## 导入模块

```TypeScript
import { uniformDataStruct } from '@kit.ArkData';
```

## itemInfo

```TypeScript
itemInfo: VirtualItemType
```

作为根节点的虚拟文件或目录。

**类型：** [VirtualItemType](arkts-arkdata-uniformdatastruct-virtualitemtype-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-VirtualFileInfo-itemInfo: VirtualItemType--><!--Device-VirtualFileInfo-itemInfo: VirtualItemType-End-->

**系统能力：** SystemCapability.DistributedDataManager.UDMF.Core

## onCancel

```TypeScript
onCancel?: VirtualFileOnCancel
```

取消回调。默认值为空，为空时，取消操作成功，不向提供方发送回调通知。

**类型：** [VirtualFileOnCancel](arkts-arkdata-uniformdatastruct-virtualfileoncancel-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-VirtualFileInfo-onCancel?: VirtualFileOnCancel--><!--Device-VirtualFileInfo-onCancel?: VirtualFileOnCancel-End-->

**系统能力：** SystemCapability.DistributedDataManager.UDMF.Core

## onRead

```TypeScript
onRead: VirtualFileOnRead
```

读取文件内容的回调。

**类型：** [VirtualFileOnRead](arkts-arkdata-uniformdatastruct-virtualfileonread-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-VirtualFileInfo-onRead: VirtualFileOnRead--><!--Device-VirtualFileInfo-onRead: VirtualFileOnRead-End-->

**系统能力：** SystemCapability.DistributedDataManager.UDMF.Core

## onStat

```TypeScript
onStat?: VirtualFileOnStat
```

文件元数据回调，不能替代必填的文件大小，默认值为空。

**类型：** [VirtualFileOnStat](arkts-arkdata-uniformdatastruct-virtualfileonstat-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-VirtualFileInfo-onStat?: VirtualFileOnStat--><!--Device-VirtualFileInfo-onStat?: VirtualFileOnStat-End-->

**系统能力：** SystemCapability.DistributedDataManager.UDMF.Core
