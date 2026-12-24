# getBundleNameByUidSync

## Modules to Import

```TypeScript
import { bundleManager } from '@kit.AbilityKit';
```

## getBundleNameByUidSync

```TypeScript
function getBundleNameByUidSync(uid: number): string
```

Obtains the bundle name based on the given UID. This API returns the result synchronously.

**Since:** 14

**Required permissions:** [ohos.permission.GET_BUNDLE_INFO_PRIVILEGED](../../../security/AccessToken/permissions-for-enterprise-apps.md#ohospermissionget_bundle_info_privileged) or [ohos.permission.GET_BUNDLE_INFO](../../../security/AccessToken/permissions-for-all.md#ohospermissionget_bundle_info)

<!--Device-bundleManager-function getBundleNameByUidSync(uid: int): string--><!--Device-bundleManager-function getBundleNameByUidSync(uid: int): string-End-->

**System capability:** SystemCapability.BundleManager.BundleFramework.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| uid | number | Yes | UID of the application. |

**Return value:**

| Type | Description |
| --- | --- |
| string | Bundle name obtained. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | [Sync] Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| [17700021](../errorcode-bundle.md#17700021-invalid-uid) | The uid is not found. |

**Examples**

```TypeScript
import { bundleManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

let uid = 20010005;
try {
  let data = bundleManager.getBundleNameByUidSync(uid);
  hilog.info(0x0000, 'testTag', 'getBundleNameByUidSync successfully. Data: %{public}s', JSON.stringify(data));
} catch (err) {
  let message = (err as BusinessError).message;
  hilog.error(0x0000, 'testTag', 'getBundleNameByUidSync failed. Cause: %{public}s', message);
}
```
