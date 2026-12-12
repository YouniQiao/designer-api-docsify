# AssetAttribute (System API)

```TypeScript
enum AssetAttribute
```

Represents an enumeration of asset attributes.

**Since:** 26.1.0

<!--Device-photoAccessHelper-enum AssetAttribute--><!--Device-photoAccessHelper-enum AssetAttribute-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.

## SOURCE_APP_NAME_ATTR

```TypeScript
SOURCE_APP_NAME_ATTR = 'source_app_info'
```

Asset source application information. The UPDATE operation of AssetOperationType is supported. In this case, the value of AssetOperation can be a string of two characters. The first character string is the package name of the application, and the second character string is the name of the application. The length of each character string cannot exceed 500 bytes(calculated based on the number of UTF-8 bytes).

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AssetAttribute-SOURCE_APP_NAME_ATTR = 'source_app_info'--><!--Device-AssetAttribute-SOURCE_APP_NAME_ATTR = 'source_app_info'-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**System API:** This is a system API.
