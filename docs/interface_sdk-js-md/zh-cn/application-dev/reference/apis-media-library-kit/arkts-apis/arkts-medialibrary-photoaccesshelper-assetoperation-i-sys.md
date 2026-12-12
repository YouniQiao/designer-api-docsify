# AssetOperation（系统接口）

```TypeScript
interface AssetOperation
```

资产操作信息。

**起始版本：** 26.1.0

<!--Device-photoAccessHelper-interface AssetOperation--><!--Device-photoAccessHelper-interface AssetOperation-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## attr

```TypeScript
attr: AssetAttribute
```

设置资产的属性类型。

**类型：** [AssetAttribute](arkts-medialibrary-photoaccesshelper-assetattribute-e-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AssetOperation-attr: AssetAttribute--><!--Device-AssetOperation-attr: AssetAttribute-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## type

```TypeScript
type: AssetOperationType
```

设置资产属性的操作类型。

**类型：** [AssetOperationType](arkts-medialibrary-photoaccesshelper-assetoperationtype-e-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AssetOperation-type: AssetOperationType--><!--Device-AssetOperation-type: AssetOperationType-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## values

```TypeScript
values: string[]
```

设置资产属性的字符串参数。values的使用和含义由AssetAttribute决定。

**类型：** string[]

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AssetOperation-values: string[]--><!--Device-AssetOperation-values: string[]-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。
