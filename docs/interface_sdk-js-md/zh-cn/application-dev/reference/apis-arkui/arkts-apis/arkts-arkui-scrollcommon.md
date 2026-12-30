# scroll_common

## 汇总

### 接口

| 名称 | 说明 |
| --- | --- |
| [ScrollSnapOffsetProvider](arkts-arkui-scrollsnapoffsetprovider-i.md) | 用于自定义限位滚动的距离和吸附位置。此接口适用于Grid、WaterFlow和List组件的scrollSnapStrategy属性，开发者实现接口后，将对象传入scrollSnapStrategy即可使用。完整示例参考[示例24（自定义滚动吸附位置）](../../../reference/apis-arkui/arkui-ts/ts-container-grid.md#示例24自定义滚动吸附位置)。 |

<!--Del-->
### 接口（系统接口）

| 名称 | 说明 |
| --- | --- |
| [FocusScrollOptions](arkts-arkui-focusscrolloptions-i-sys.md) | [focusScrollAlign](../arkts-components/arkts-arkui-common-comp-scrollablecommonmethod-c-sys.md#focusscrollalign)属性的参数对象，用于设置走焦滚动模式。 |
<!--DelEnd-->

<!--Del-->
### 枚举（系统接口）

| 名称 | 说明 |
| --- | --- |
| [FocusScrollMode](arkts-arkui-focusscrollmode-e-sys.md) | 定义走焦时是否按指定位置对齐。按需模式时，滚动组件会判断走焦露出对象是否位于有效可见区域内。例如，按钮紧贴列表边缘时，按钮本身虽然能完整显示，但焦点框可能显示不全。为此，滚动组件按以下方式确定有效可见区域。在内容区的起始端和末端分别预留5vp，用于完整显示焦点框。如果设置了contentStartOffset或contentEndOffset，每一端取该端生效的偏移量和5vp中的较大值，两者不叠加。对于ListItemGroup内的列表项，还需排除当前被吸顶header或吸底footer遮挡的区域。 |
<!--DelEnd-->
