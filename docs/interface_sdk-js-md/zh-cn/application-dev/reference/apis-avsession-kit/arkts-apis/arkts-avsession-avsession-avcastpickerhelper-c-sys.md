# AVCastPickerHelper（系统接口）

```TypeScript
class AVCastPickerHelper
```

投播半模态对象，可拉起半模态窗口，选择投播设备。在使用前，需要创建AVCastPickerHelper实例。

> **说明：** 
> 
> - 本Class首批接口从API version 14开始支持。
> 
> - AVCastPickerHelper样式显示为半模态，实际会绑定[全模态页面（bindContentCover）](../../apis-arkui/arkts-components/arkts-arkui-common-comp-commonmethod-c.md#bindcontentcover-1)。

**起始版本：** 14

<!--Device-avSession-class AVCastPickerHelper--><!--Device-avSession-class AVCastPickerHelper-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.AVCast

## 导入模块

```TypeScript
import { avSession } from '@kit.AVSessionKit';
```

## closeAll

```TypeScript
static closeAll() : Promise<void>
```

关闭本进程下所有由PickerHelper创建的AVCastPicker。如果需要再次显示AVCastPicker，调用select接口再次拉起即可。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AVCastPickerHelper-static closeAll() : Promise<void>--><!--Device-AVCastPickerHelper-static closeAll() : Promise<void>-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.AVCast

**系统接口：** 此接口为系统接口。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
