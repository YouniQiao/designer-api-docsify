# declarePageInfo

## 导入模块

```TypeScript
import { onScreen } from '@kit.MultimodalAwarenessKit';
```

## declarePageInfo

```TypeScript
function declarePageInfo(info: OnscreenPageInfo): Promise<string>
```

声明当前直播页面状态。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-onScreen-function declarePageInfo(info: OnscreenPageInfo): Promise<string>--><!--Device-onScreen-function declarePageInfo(info: OnscreenPageInfo): Promise<string>-End-->

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| info | [OnscreenPageInfo](arkts-multimodalawareness-onscreen-onscreenpageinfo-i.md) | 是 | 页面信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;string&gt; | Promise对象，返回系统生成的页面信息唯一标识key。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [34000001](../errorcode-carAwareness.md#34000001-服务异常) | Service exception. |
