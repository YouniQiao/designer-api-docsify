# cleanModel (System API)

## Modules to Import

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## cleanModel

```TypeScript
export function cleanModel(modelInfo: ModelInfo): Promise<void>
```

Clear a specified model. Use Promise asynchronous callbacks.

> **Note:** 
> 
> - Deletes a specified model file and updates the model status.
> 
> - When the model is being used, the error code 37003007 is returned when this interface is invoked.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.DELETE_MODEL_FILE](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissiondelete_model_file)

**Model restriction:** This API can be used only in the stage model.

<!--Device-modelManager-export function cleanModel(modelInfo: ModelInfo): Promise<void>--><!--Device-modelManager-export function cleanModel(modelInfo: ModelInfo): Promise<void>-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| modelInfo | [ModelInfo](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md) | Yes | Indicates model information. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise object. No result is returned. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [37001001](../errorcode-modelManager.md#37001001-internal-service-error) | Internal service error. |
| [37002001](../errorcode-modelManager.md#37002001-model-does-not-exist) | Model not found. |
| [37003001](../errorcode-modelManager.md#37003001-operation-not-allowed-in-current-model-state) | Operation not allowed in current state. |
| 37003007 | The model is in use. |
