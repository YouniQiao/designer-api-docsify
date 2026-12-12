# updatePageInfo

## Modules to Import

```TypeScript
import { onScreen } from '@kit.MultimodalAwarenessKit';
```

## updatePageInfo

```TypeScript
function updatePageInfo(infoList: OnscreenPageInfoEntry[]): Promise<void>
```

Updates the current live streaming page status.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-onScreen-function updatePageInfo(infoList: OnscreenPageInfoEntry[]): Promise<void>--><!--Device-onScreen-function updatePageInfo(infoList: OnscreenPageInfoEntry[]): Promise<void>-End-->

**System capability:** SystemCapability.MultimodalAwareness.OnScreenAwareness

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| infoList | [OnscreenPageInfoEntry](arkts-multimodalawareness-onscreen-onscreenpageinfoentry-i.md)[] | Yes | Page information entry list. Each entry consists of the unique key <br> of the page information returned by declarePageInfo and the new page information. The list contains <br> 1 to 50 entries. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [34000001](../errorcode-carAwareness.md#34000001-service-exception) | Service exception. |
