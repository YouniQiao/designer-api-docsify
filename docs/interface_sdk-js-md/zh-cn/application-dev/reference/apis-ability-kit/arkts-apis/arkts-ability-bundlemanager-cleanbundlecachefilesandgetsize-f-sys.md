# cleanBundleCacheFilesAndGetSize（系统接口）

## 导入模块

```TypeScript
import { bundleManager } from '@kit.AbilityKit';
```

## cleanBundleCacheFilesAndGetSize

```TypeScript
function cleanBundleCacheFilesAndGetSize(bundleName: string, appIndex: number): Promise<number>
```

根据给定的bundleName和appIndex清理BundleCache。使用Promise异步回调。

调用方清理自身缓存数据时不需要权限。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.REMOVE_CACHE_FILES](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionremove_cache_files)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-bundleManager-function cleanBundleCacheFilesAndGetSize(bundleName: string, appIndex: int): Promise<long>--><!--Device-bundleManager-function cleanBundleCacheFilesAndGetSize(bundleName: string, appIndex: int): Promise<long>-End-->

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| bundleName | string | 是 | 表示要清理其缓存数据的应用程序的bundleName。 |
| appIndex | number | 是 | 表示要清理其缓存数据的应用程序的分身应用索引。<br>appIndex为0时，表示清理主应用缓存数据。appIndex大于0时，表示清理指定分身应用缓存数据。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;number&gt; | Promise对象，返回清理的大小。单位：byte。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [17700001](../errorcode-bundle.md#17700001-指定的bundlename不存在) | The specified bundleName is not found. |
| [17700030](../errorcode-bundle.md#17700030-指定的应用不支持清除缓存文件) | The specified bundle does not support clearing of cache files. |
| [17700061](../errorcode-bundle.md#17700061-指定的应用分身索引无效) | AppIndex not in valid range. |
| [17700101](../errorcode-bundle.md#17700101-包管理服务异常) | Bundle manager service exception. |
| [17700102](../errorcode-bundle.md#17700102-缓存清理任务冲突) | The cache cleaning task is in progress. Please try again later. |
