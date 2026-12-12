# declarePageInfo

## Modules to Import

```TypeScript
import { onScreen } from '@kit.MultimodalAwarenessKit';
```

## declarePageInfo

```TypeScript
function declarePageInfo(info: OnscreenPageInfo): Promise<string>
```

Declares the current live streaming page status.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-onScreen-function declarePageInfo(info: OnscreenPageInfo): Promise<string>--><!--Device-onScreen-function declarePageInfo(info: OnscreenPageInfo): Promise<string>-End-->

**System capability:** SystemCapability.MultimodalAwareness.OnScreenAwareness

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| info | [OnscreenPageInfo](arkts-multimodalawareness-onscreen-onscreenpageinfo-i.md) | Yes | Page information. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;string&gt; | Promise used to return the system-generated unique key of the page information. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [34000001](../errorcode-carAwareness.md#34000001-service-exception) | Service exception. |
