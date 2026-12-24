# DynamicLayout属性/事件

```TypeScript
export declare class DynamicLayoutAttribute extends CommonMethod<DynamicLayoutAttribute>
```

支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)。

> **说明：** 
> 
> - 当布局算法为[RowLayoutAlgorithm](../arkts-apis/arkts-arkui-layoutalgorithm-rowlayoutalgorithm-c.md)或[ColumnLayoutAlgorithm](../arkts-apis/arkts-arkui-layoutalgorithm-columnlayoutalgorithm-c.md)时，子组件设置Flex布局属性生效，设置[layoutGravity](arkts-arkui-common-comp-commonmethod-c.md#layoutgravity)()属性不生效。
> 
> - 当布局算法为[StackLayoutAlgorithm](../arkts-apis/arkts-arkui-layoutalgorithm-stacklayoutalgorithm-c.md)时，子组件设置[layoutGravity](arkts-arkui-common-comp-commonmethod-c.md#layoutgravity)()属性生效，设置Flex布局属性不生效。
> 
> - 当布局算法为[CustomLayoutAlgorithm](../arkts-apis/arkts-arkui-layoutalgorithm-customlayoutalgorithm-c.md)时，DynamicLayout组件FrameNode的setMeasuredSize()方法优先级高于尺寸设置和边框属性，子组件FrameNode的measure()和layout()方法优先级高于[ignoreLayoutSafeArea](arkts-arkui-common-comp-commonmethod-c.md#ignorelayoutsafearea)()属性。
> 
> - 当布局算法为[GridLayoutAlgorithm](../arkts-apis/arkts-arkui-layoutalgorithm-gridlayoutalgorithm-c.md)时，子组件设置Flex布局属性不生效，设置[layoutGravity](arkts-arkui-common-comp-commonmethod-c.md#layoutgravity)()属性不生效，子组件通过[GridLayoutAlgorithm](../arkts-apis/arkts-arkui-layoutalgorithm-gridlayoutalgorithm-c.md)参数控制位置。

支持[通用事件](arkts-arkui-common-comp-commonmethod-c.md)。

**继承/实现关系：** DynamicLayoutAttribute extends CommonMethod&lt;DynamicLayoutAttribute&gt;

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本24开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本24开始，该接口支持在ArkTS卡片中使用。

<!--Device-unnamed-export declare class DynamicLayoutAttribute extends CommonMethod<DynamicLayoutAttribute>--><!--Device-unnamed-export declare class DynamicLayoutAttribute extends CommonMethod<DynamicLayoutAttribute>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { DynamicLayout, DynamicLayoutAttribute } from '@kit.ArkUI';
```
