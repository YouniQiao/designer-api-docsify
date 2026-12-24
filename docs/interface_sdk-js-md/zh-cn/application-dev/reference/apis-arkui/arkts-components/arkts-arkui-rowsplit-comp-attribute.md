# RowSplit属性/事件

```TypeScript
declare class RowSplitAttribute extends CommonMethod<RowSplitAttribute>
```

支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)。

支持[通用事件](arkts-arkui-common-comp-commonmethod-c.md)。

> **说明：** 
> 
> RowSplit组件形状裁剪的默认值为true。

**继承/实现关系：** RowSplitAttribute extends CommonMethod&lt;RowSplitAttribute&gt;

**起始版本：** 7

<!--Device-unnamed-declare class RowSplitAttribute extends CommonMethod<RowSplitAttribute>--><!--Device-unnamed-declare class RowSplitAttribute extends CommonMethod<RowSplitAttribute>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## resizeable

```TypeScript
resizeable(value: boolean)
```

设置分割线是否可拖拽。设置为true时，用户可以拖拽分割线改变子组件宽度；设置为false时，分割线位置固定。

> **说明：** 
> 
> 初始化后，动态修改margin、border、padding通用属性导致子组件宽度大于相邻分割线间距的异常情况下，不支持拖动分割线改变子组件的宽度。

> **说明：** 
> 
> RowSplit的分割线可以改变左右两边子组件的宽度，子组件可改变宽度的范围取决于子组件的最大最小宽度。分割线拖动时，会实时计算子组件的宽度，当达到子组件设置的最小宽度或最大宽度限制时，分割线将停止移动。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-RowSplitAttribute-resizeable(value: boolean): RowSplitAttribute--><!--Device-RowSplitAttribute-resizeable(value: boolean): RowSplitAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 分割线是否可拖拽。设置为true时表示分割线可拖拽，设置为false时表示分割线不可拖拽。<br>默认值：false <br>非法值：按默认值处理。 |
