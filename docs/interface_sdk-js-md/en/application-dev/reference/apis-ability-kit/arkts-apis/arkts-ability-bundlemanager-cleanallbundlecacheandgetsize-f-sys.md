# cleanAllBundleCacheAndGetSize (System API)

## Modules to Import

```TypeScript
import { bundleManager } from '@kit.AbilityKit';
```

## cleanAllBundleCacheAndGetSize

```TypeScript
function cleanAllBundleCacheAndGetSize(): Promise<number>
```

Clears the global cache. This API uses a promise to return the result.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.REMOVE_CACHE_FILES](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionremove_cache_files)

**Model restriction:** This API can be used only in the stage model.

<!--Device-bundleManager-function cleanAllBundleCacheAndGetSize(): Promise<long>--><!--Device-bundleManager-function cleanAllBundleCacheAndGetSize(): Promise<long>-End-->

**System capability:** SystemCapability.BundleManager.BundleFramework.Core

**System API:** This is a system API.

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;number&gt; | Promise that returns the size of the cleared cache, in bytes. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [17700101](../errorcode-bundle.md#17700101-bundle-manager-service-abnormal) | Bundle manager service exception. |
| 17700102 | The cache cleaning task is in progress. Please try again later. |
