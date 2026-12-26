# ChainStyle

```TypeScript
declare enum ChainStyle
```

定义链的风格，支持[attributeModifier](arkts-arkui-common-comp-commonmethod-c.md#attributemodifier)()动态设置属性方法。

> **说明：** 
> 
> 使用链时，RelativeContainer会为链中的相互依赖的组件定义一个大小计算顺序，大小计算完成后再确定使用ChainStyle的位置。因此使用SPREAD或PACKED风格时，只以链头组件为锚点进行布局的非链组件A和链中其他节点有相同布局优先级，当组件A的id的字典排序靠前时，此时组件A的alignRules先于链的ChainStyle生效。

**起始版本：** 12

<!--Device-unnamed-declare enum ChainStyle--><!--Device-unnamed-declare enum ChainStyle-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## PACKED

```TypeScript
PACKED
```

链内子组件无间隙。详细用法请参考RelativeContainer示例7（设置链）。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-ChainStyle-PACKED--><!--Device-ChainStyle-PACKED-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## SPREAD

```TypeScript
SPREAD
```

组件在约束锚点间均匀分布。详细用法请参考RelativeContainer示例7（设置链）。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-ChainStyle-SPREAD--><!--Device-ChainStyle-SPREAD-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## SPREAD_INSIDE

```TypeScript
SPREAD_INSIDE
```

除首尾2个子组件的其他组件在约束锚点间均匀分布。详细用法请参考RelativeContainer示例7（设置链）。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-ChainStyle-SPREAD_INSIDE--><!--Device-ChainStyle-SPREAD_INSIDE-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
