# cleanAllBundleCacheAndGetSize（系统接口）

## 导入模块

```TypeScript
import { bundleManager } from '@kit.AbilityKit';
```

## cleanAllBundleCacheAndGetSize

```TypeScript
function cleanAllBundleCacheAndGetSize(): Promise<number>
```

清理全局缓存。使用Promise异步回调。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.REMOVE_CACHE_FILES](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionremove_cache_files)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-bundleManager-function cleanAllBundleCacheAndGetSize(): Promise<long>--><!--Device-bundleManager-function cleanAllBundleCacheAndGetSize(): Promise<long>-End-->

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**系统接口：** 此接口为系统接口。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;number&gt; | Promise对象，返回清理的大小。单位：byte。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [17700101](../errorcode-bundle.md#17700101-包管理服务异常) | Bundle manager service exception. |
| [17700102](../errorcode-bundle.md#17700102-缓存清理任务冲突) | The cache cleaning task is in progress. Please try again later. |
