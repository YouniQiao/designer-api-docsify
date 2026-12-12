# updatePageInfo

## 导入模块

```TypeScript
import { onScreen } from '@kit.MultimodalAwarenessKit';
```

## updatePageInfo

```TypeScript
function updatePageInfo(infoList: OnscreenPageInfoEntry[]): Promise<void>
```

更新当前直播页面状态。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-onScreen-function updatePageInfo(infoList: OnscreenPageInfoEntry[]): Promise<void>--><!--Device-onScreen-function updatePageInfo(infoList: OnscreenPageInfoEntry[]): Promise<void>-End-->

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| infoList | [OnscreenPageInfoEntry](arkts-multimodalawareness-onscreen-onscreenpageinfoentry-i.md)[] | 是 | 页面信息条目列表，每个条目由declarePageInfo返回的<br>页面信息唯一标识key和新的页面信息组成，条目数量为1到50个。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [34000001](../errorcode-carAwareness.md#34000001-服务异常) | Service exception. |
