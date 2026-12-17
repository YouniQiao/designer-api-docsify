# cleanBundleCacheFilesAndGetSize (System API)

## Modules to Import

```TypeScript
import { bundleManager } from '@kit.AbilityKit';
```

## cleanBundleCacheFilesAndGetSize

```TypeScript
function cleanBundleCacheFilesAndGetSize(bundleName: string, appIndex: number): Promise<number>
```

Clears the bundle cache based on the given bundle name and application index. This API uses a promise to return the result.

No permission is required when the caller clears its own cache.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.REMOVE_CACHE_FILES](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionremove_cache_files)

**Model restriction:** This API can be used only in the stage model.

<!--Device-bundleManager-function cleanBundleCacheFilesAndGetSize(bundleName: string, appIndex: int): Promise<long>--><!--Device-bundleManager-function cleanBundleCacheFilesAndGetSize(bundleName: string, appIndex: int): Promise<long>-End-->

**System capability:** SystemCapability.BundleManager.BundleFramework.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| bundleName | string | Yes | Bundle name. |
| appIndex | number | Yes | Index of the application clone. <br>The value **0** means to clear the cache of the main application. A value greater than 0 means to clear the cache data of the application clone. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;number&gt; | Promise that returns the size of the cleared cache, in bytes. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [17700001](../errorcode-bundle.md#17700001-bundle-name-does-not-exist) | The specified bundleName is not found. |
| [17700030](../errorcode-bundle.md#17700030-failure-in-clearing-cache-files) | The specified bundle does not support clearing of cache files. |
| [17700061](../errorcode-bundle.md#17700061-appindex-for-a-clone-is-invalid) | AppIndex not in valid range. |
| [17700101](../errorcode-bundle.md#17700101-bundle-manager-service-abnormal) | Bundle manager service exception. |
| 17700102 | The cache cleaning task is in progress. Please try again later. |
