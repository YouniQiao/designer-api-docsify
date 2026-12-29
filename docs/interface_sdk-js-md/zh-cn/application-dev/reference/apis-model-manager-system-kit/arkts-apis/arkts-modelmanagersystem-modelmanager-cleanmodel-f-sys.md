# cleanModel（系统接口）

## 导入模块

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## cleanModel

```TypeScript
export function cleanModel(modelInfo: ModelInfo): Promise<void>
```

清理指定模型。使用Promise异步回调。

> **说明：** 
> 
> - 删除指定模型文件，同时会更新模型的状态信息。
> 
> - 模型正在被使用时，调用该接口将返回错误码37003007。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.DELETE_MODEL_FILE](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissiondelete_model_file)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-modelManager-export function cleanModel(modelInfo: ModelInfo): Promise<void>--><!--Device-modelManager-export function cleanModel(modelInfo: ModelInfo): Promise<void>-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| modelInfo | [ModelInfo](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md) | 是 | 表示模型信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [37001001](../errorcode-modelManager.md#37001001-内部服务错误) | Internal service error. |
| [37002001](../errorcode-modelManager.md#37002001-模型不存在) | Model not found. |
| [37003001](../errorcode-modelManager.md#37003001-当前模型状态不允许操作) | Operation not allowed in current state. |
| [37003007](../errorcode-modelManager.md#37003007-模型正在使用中) | The model is in use. |
