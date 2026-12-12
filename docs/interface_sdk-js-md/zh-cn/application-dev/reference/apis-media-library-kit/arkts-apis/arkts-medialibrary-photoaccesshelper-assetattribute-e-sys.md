# AssetAttribute（系统接口）

```TypeScript
enum AssetAttribute
```

表示资产属性的枚举。

**起始版本：** 26.1.0

<!--Device-photoAccessHelper-enum AssetAttribute--><!--Device-photoAccessHelper-enum AssetAttribute-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## SOURCE_APP_NAME_ATTR

```TypeScript
SOURCE_APP_NAME_ATTR = 'source_app_info'
```

资产来源应用信息。支持AssetOperationType的UPDATE操作。此时AssetOperation的values允许传入的数组长度为2：第一个字符串为应用的包名，第二个字符串为应用的名称，每个字符串的长度不超过500字节（按UTF-8编码字节数计算）。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AssetAttribute-SOURCE_APP_NAME_ATTR = 'source_app_info'--><!--Device-AssetAttribute-SOURCE_APP_NAME_ATTR = 'source_app_info'-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。
