# getModelList (System API)

## Modules to Import

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## getModelList

```TypeScript
export function getModelList(): Promise<ModelStatusInfo[]>
```

This API is used to query the status of a full model. Use Promise asynchronous callbacks.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.AUTH_MODEL_DOWNLOAD](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionauth_model_download)

**Model restriction:** This API can be used only in the stage model.

<!--Device-modelManager-export function getModelList(): Promise<ModelStatusInfo[]>--><!--Device-modelManager-export function getModelList(): Promise<ModelStatusInfo[]>-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[ModelStatusInfo](arkts-modelmanagersystem-modelmanager-modelstatusinfo-i-sys.md)[]&gt; | Promise object, which returns the model status information array. An empty array is returned when no model meets the conditions. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [37001001](../errorcode-modelManager.md#37001001-internal-service-error) | Internal service error. |
