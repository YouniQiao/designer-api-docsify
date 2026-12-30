# TabContent属性/事件

```TypeScript
declare class TabContentAttribute extends CommonMethod<TabContentAttribute>
```

除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性：

除支持[通用事件](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下事件：

**继承/实现关系：** TabContentAttribute extends CommonMethod&lt;TabContentAttribute&gt;

**起始版本：** 7

<!--Device-unnamed-declare class TabContentAttribute extends CommonMethod<TabContentAttribute>--><!--Device-unnamed-declare class TabContentAttribute extends CommonMethod<TabContentAttribute>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## keepAlive

```TypeScript
keepAlive(keepAlive: Optional<boolean>)
```

标记该TabContent为不可回收状态。当配置了cachedMaxCount时，若该TabContent的keepAlive设置为true，即使其超出缓存范围，也不会被缓存机制销毁。未通过该接口设置时，标记该TabContent为可回收状态。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabContentAttribute-keepAlive(keepAlive: Optional<boolean>): TabContentAttribute--><!--Device-TabContentAttribute-keepAlive(keepAlive: Optional<boolean>): TabContentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keepAlive | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;boolean&gt; | 是 | 是否将该TabContent保持为常驻不可回收状态。设置为true时该TabContent不会被缓存机制销毁，设置为false时会被缓存机制销毁。设置undefined时恢复默认值false。 |

## onWillHide

```TypeScript
onWillHide(event: VoidCallback)
```

逻辑回调，TabContent将要隐藏的时候触发该回调。场景包括TabContent切换，页面切换，窗口前后台切换。

> **说明：** 

> 从API version 20开始，该接口支持在[attributeModifier](arkts-arkui-common-comp-commonmethod-c.md#attributemodifier)中调用。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-TabContentAttribute-onWillHide(event: VoidCallback): TabContentAttribute--><!--Device-TabContentAttribute-onWillHide(event: VoidCallback): TabContentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [VoidCallback](../arkts-apis/arkts-arkui-voidcallback-t.md) | 是 | TabContent将要隐藏的回调函数。 |

## onWillShow

```TypeScript
onWillShow(event: VoidCallback)
```

逻辑回调，TabContent将要显示的时候触发该回调。场景包括TabContent首次显示，TabContent切换，页面切换，窗口前后台切换。

> **说明：** 

> 从API version 20开始，该接口支持在[attributeModifier](arkts-arkui-common-comp-commonmethod-c.md#attributemodifier)中调用。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-TabContentAttribute-onWillShow(event: VoidCallback): TabContentAttribute--><!--Device-TabContentAttribute-onWillShow(event: VoidCallback): TabContentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [VoidCallback](../arkts-apis/arkts-arkui-voidcallback-t.md) | 是 | TabContent将要显示的回调函数。 |

## sidebarSection

```TypeScript
sidebarSection(value: Optional<SidebarSection>)
```

设置该TabContent所属的侧边页签栏分组，用于将页签按标题归类的形式展示。未通过该接口设置时，该页签不属于任何分组。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabContentAttribute-sidebarSection(value: Optional<SidebarSection>): TabContentAttribute--><!--Device-TabContentAttribute-sidebarSection(value: Optional<SidebarSection>): TabContentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[SidebarSection](arkts-arkui-tabcontent-comp-sidebarsection-i.md)&gt; | 是 | 侧边页签栏分组信息。设置undefined时，该页签不属于任何分组。 |

## tabBar

```TypeScript
tabBar(options: string | Resource | CustomBuilder | TabBarOptions)
```

设置TabBar上显示内容。

设置的内容超出tabBar页签时进行裁切。

> **说明：** 
> 
> - TabContent组件不支持设置通用宽度属性，其宽度默认为Tabs父组件的宽度。
> 
> - TabContent组件不支持设置通用高度属性，其高度由Tabs父组件高度与TabBar组件高度决定。
> 
> - vertical属性为false时，上述2个限制交换。
> 
> - TabContent组件不支持内容过长时页面的滑动，如需页面滑动，可嵌套List使用。
> 
> - 建议对Tabs组件的所有TabContent子组件的tabBar属性，采用统一的参数类型。
> 
> - 若TabContent内部有可获焦组件，Tabs组件内TabContent组件和TabBar组件之间的走焦，仅支持通过键盘的方向键控制。
> 
> - TabBar的属性动态修改后，会重新进行渲染，更新相关属性并重置所有页签位置。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabContentAttribute-tabBar(options: string | Resource | CustomBuilder | TabBarOptions): TabContentAttribute--><!--Device-TabContentAttribute-tabBar(options: string | Resource | CustomBuilder | TabBarOptions): TabContentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | string &#124; [Resource](../arkts-apis/arkts-arkui-resource-t.md) &#124; [CustomBuilder](arkts-arkui-common-comp-custombuilder-t.md) &#124; [TabBarOptions](arkts-arkui-tabcontent-comp-tabbaroptions-i.md) | 是 | TabBar上显示内容。<br>CustomBuilder：?构造器，内部可以传入组件（API version 8版本以上适用）。<br>**适用版本：** 18 |

## tabBar

```TypeScript
tabBar(value: SubTabBarStyle | BottomTabBarStyle)
```

设置TabBar上显示内容。底部样式没有下划线效果。当图标资源加载失败或不存在时，显示灰色图块。

如果icon采用svg格式图源，需删除其内置的宽高属性。否则，icon大小将使用svg图源内置的宽高属性值。

设置的内容超出TabBar页签时进行裁切。

> **说明：** 

> - 子页签（[SubTabBarStyle](arkts-arkui-tabcontent-comp-subtabbarstyle-c.md)）样式：通常为文字+下划线或文字+背板的页签风格，允许设置文本样式，建议放置在顶部或者底部使用。切换页签时默认支持动画跳转效果。适用于资讯类应用的顶部分类（如"关注、视频、数码"）、功能模块的二级导航场景。
> 
> - 底部页签/侧边页签（[BottomTabBarStyle](arkts-arkui-tabcontent-comp-bottomtabbarstyle-c.md)）样式：无下划线和背板效果，页签样式通常为图标+文字的组合方式。切换页签时默认无动画跳转效果。底部页签通常用于应用主导航（如首页、发现、推荐）。侧边页签适用于宽屏场景，可设置vertical(true)启用纵向布局，让页签在侧边显示，默认左侧显示。

**起始版本：** 9

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabContentAttribute-tabBar(value: SubTabBarStyle | BottomTabBarStyle): TabContentAttribute--><!--Device-TabContentAttribute-tabBar(value: SubTabBarStyle | BottomTabBarStyle): TabContentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [SubTabBarStyle](arkts-arkui-tabcontent-comp-subtabbarstyle-c.md) &#124; [BottomTabBarStyle](arkts-arkui-tabcontent-comp-bottomtabbarstyle-c.md) | 是 | TabBar上显示的内容，支持子页签样式或底部页签样式。<br>SubTabBarStyle：?子页签样式。<br> BottomTabBarStyle：?底部页签和侧边页签样式，底部样式没有下划线效果。 |

## tabBar

```TypeScript
tabBar(content: ComponentContent | SubTabBarStyle | BottomTabBarStyle | string | Resource | CustomBuilder | TabBarOptions)
```

设置TabBar上显示内容。

使用BottomTabBarStyle或TabBarOptions类型作为入参并设置icon，当图标资源加载失败或不存在时，显示灰色图块。如果icon采用svg格式图源，需删除其内置的宽高属性。否则，icon大小将使用svg图源内置的宽高属性值。

设置的内容超出TabBar页签时进行裁切。

**起始版本：** 18

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

<!--Device-TabContentAttribute-tabBar(content: ComponentContent | SubTabBarStyle | BottomTabBarStyle | string | Resource | CustomBuilder |     TabBarOptions): TabContentAttribute--><!--Device-TabContentAttribute-tabBar(content: ComponentContent | SubTabBarStyle | BottomTabBarStyle | string | Resource | CustomBuilder |     TabBarOptions): TabContentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| content | [ComponentContent](../arkts-apis/arkts-arkui-componentcontent-c.md) &#124; [SubTabBarStyle](arkts-arkui-tabcontent-comp-subtabbarstyle-c.md) &#124; [BottomTabBarStyle](arkts-arkui-tabcontent-comp-bottomtabbarstyle-c.md) &#124; string &#124; [Resource](../arkts-apis/arkts-arkui-resource-t.md) &#124; [CustomBuilder](arkts-arkui-common-comp-custombuilder-t.md) &#124; [TabBarOptions](arkts-arkui-tabcontent-comp-tabbaroptions-i.md) | 是 | TabBar上显示内容。<br>ComponentContent： 组件内容的实体封装，可以设置自定义内容。<br>**说明：** <br>1.自定义内容不支持labelStyle属性。<br>2.自定义内容超出页签范围，则不显示超出部分。<br>3.自定义内容小于页签范围，则会居中对齐。<br>4.自定义内容异常或无可用显示组件，则显示空白。<br>SubTabBarStyle： 子页签样式。<br>BottomTabBarStyle： 底部页签和侧边页签样式，底部样式没有下划线效果。<br>string： 字符串类型。<br>Resource： 资源引用类型，引入系统资源或者应用资源中的字符串。<br>CustomBuilder： 构造器，内部可以传入组件。<br>TabBarOptions： 设置页签内的图片和文字内容。 |

## tabBarVisibility

```TypeScript
tabBarVisibility(visibility: TabVisibility, displayMode?: TabBarDisplayMode)
```

设置选项卡的可见性。未通过该接口设置时，选项卡可见性默认为TabVisibility.VISIBLE。

> **说明：** 
> 
> -当**可见性**为**TabVisibility.HIDDEN**且**displayMode***为*TabBarDisplayMode.sideBAR*时，选项卡
> 不会显示在侧边栏中，但在底部选项卡栏中仍然可见。
> -当**visibility**为**TabVisibility.HIDDEN**且**displayMode***为*TabBarDisplayMode.BOTTOM_TABBAR**时，
> tab不显示在底部选项卡栏中，但在侧边栏中保持可见。
> -当**visibility**为**TabVisibility.HIDDEN**且**displayMode***未设置时，选项卡不显示在
> 两种显示模式。
> -隐藏的选项卡内容仍然可以使用**TabsController.changeIndex()**或通过修改
> **索引**状态变量。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabContentAttribute-tabBarVisibility(visibility: TabVisibility, displayMode?: TabBarDisplayMode): TabContentAttribute--><!--Device-TabContentAttribute-tabBarVisibility(visibility: TabVisibility, displayMode?: TabBarDisplayMode): TabContentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| visibility | [TabVisibility](arkts-arkui-tabcontent-comp-tabvisibility-e.md) | 是 | 选项卡的可见性。<br>默认值：**TabVisibility.VISIBLE**。 |
| displayMode | [TabBarDisplayMode](arkts-arkui-tabs-comp-tabbardisplaymode-e.md) | 否 | 可见性对应的显示模式.<br>不设置时，**可见性**适用于侧边栏和底部选项卡栏。<br>当设置为**TabBarDisplayMode.sideBAR**时，**可见性**仅适用于侧边栏。<br>设置为**TabBarDisplayMode.BOTTOM_TABBAR**时，**可见性**仅适用于底部选项卡栏。 |
