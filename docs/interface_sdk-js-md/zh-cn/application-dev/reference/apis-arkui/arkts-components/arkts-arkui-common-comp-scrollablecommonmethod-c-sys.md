# ScrollableCommonMethod（系统接口）

```TypeScript
declare class ScrollableCommonMethod<T> extends CommonMethod<T>
```

CommonScrollableMethod

**继承/实现关系：** ScrollableCommonMethod extends CommonMethod&lt;T&gt;

**起始版本：** 11

<!--Device-unnamed-declare class ScrollableCommonMethod<T> extends CommonMethod<T>--><!--Device-unnamed-declare class ScrollableCommonMethod<T> extends CommonMethod<T>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## focusScrollAlign

```TypeScript
focusScrollAlign(align: ScrollAlign | undefined, options?: FocusScrollOptions): T
```

设置走焦对齐方式和走焦滚动模式。仅支持List和沿横向或纵向滚动的Scroll。Grid、WaterFlow，以及自由方向滚动的Scroll，不支持该属性。设置或重置该属性时，不会请求焦点，也不会立即滚动。下一次走焦时，按当前配置处理。未设置该属性时，沿用组件原有的走焦露出规则。走焦滚动模式决定何时按指定位置对齐，走焦对齐方式决定对齐后走焦露出对象显示在什么位置。该属性不改变走焦顺序。走焦触发滚动时，需要通过滚动显示的组件称为走焦露出对象。默认情况下，走焦露出对象是获焦组件。如果焦点框由获焦组件的祖先组件绘制，则以该祖先组件为走焦露出对象。ScrollAlign.START：起始端对齐。走焦露出对象与有效可见区域的起始端对齐。有效可见区域的起始端位置，取焦点框预留间距5vp与contentStartOffset中的较大值，两者不叠加。如果所在的ListItemGroup启用了吸顶header，则避让header，将走焦露出对象的起始端与header的末端对齐。ScrollAlign.END：末端对齐。走焦露出对象与有效可见区域的末端对齐。有效可见区域的末端位置，取焦点框预留间距5vp与contentEndOffset中的较大值，两者不叠加。如果所在的ListItemGroup启用了吸底footer，则避让footer，将走焦露出对象的末端与footer的起始端对齐。ScrollAlign.CENTER：居中对齐。走焦露出对象的中心与整个内容区的中心对齐。ScrollAlign.AUTO：自动对齐。在可滚动范围内尽量完整地显示走焦露出对象。可见范围相同时，优先选择滚动距离较短的方式。对于ListItemGroup内的列表项，还需避让吸顶header和吸底footer。按需模式和始终模式的效果相同。对齐位置受可滚动范围限制。例如，List已滚动到起始位置时，如果首个列表项仍无法居中，List不会为了让它居中而在列表开头增加空白。当List启用sticky时，ListItemGroup的header和footer占用的区域按整行计算。走焦露出对象为ListItemGroup本身、header、footer或这两个区域内的组件时，无需避让该ListItemGroup的header或footer。选择居中对齐和按需模式时，如果走焦露出对象未完全位于有效可见区域内，例如部分被吸顶header或吸底footer遮挡，或未完整落入两端预留后的区域，则需要滚动。需要滚动时，将走焦露出对象的中心与整个内容区的中心对齐，计算中心时不扣除header和footer占用的空间。如果走焦露出对象完全位于有效可见区域内，则保持原位。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ScrollableCommonMethod-focusScrollAlign(align: ScrollAlign | undefined, options?: FocusScrollOptions): T--><!--Device-ScrollableCommonMethod-focusScrollAlign(align: ScrollAlign | undefined, options?: FocusScrollOptions): T-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| align | [ScrollAlign](arkts-arkui-scroll-comp-scrollalign-e.md) &#124; undefined | 是 | 走焦对齐方式，指定滚动后走焦露出对象在内容区中的位置。传入undefined或无效值时，重置该属性，效果与未设置该属性相同。 |
| options | [FocusScrollOptions](../arkts-apis/arkts-arkui-focusscrolloptions-i-sys.md) | 否 | 走焦滚动选项。通过FocusScrollOptions的mode参数设置走焦滚动模式，决定何时按指定位置对齐。未设置时，采用按需模式。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前滚动组件。 |
