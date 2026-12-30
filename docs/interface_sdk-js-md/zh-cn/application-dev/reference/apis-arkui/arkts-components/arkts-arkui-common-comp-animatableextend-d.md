# @AnimatableExtend

```TypeScript
declare const AnimatableExtend: MethodDecorator & ((value: Object) => MethodDecorator)
```

@AnimatableExtend装饰器用于自定义可动画的属性方法，该装饰器内定义的函数需要配合animation属性使用，且必须在animation属性前调用，改变该属性值时才能使animation属性的动画效果生效。在动画过程中该函数会被逐帧调用，直到动画结束。该装饰器的常见用途有： 1. 使不可动画属性变为可动画属性，自定义数据运算规则使得属性能进行插值运算（即在动画起始值与终止值之间，按一定规则计算每一帧的中间值），再由动画驱动属性从起点值逐渐过渡到终点值。 2. 使属性逐帧变化，实现逐帧布局的效果。 - 可动画属性：属性方法在animation属性前调用时，改变该属性的值可使animation属性的动画效果生效，产生动画过渡效果。例如height、width、backgroundColor、translate属性，以及Text组件的fontSize属性等。 - 不可动画属性：属性方法在animation属性前调用时，改变该属性的值不能使animation属性的动画效果生效，属性突变无动画过渡效果。例如Polyline组件的points属性等。

> **说明：** 
> 
> - 使用@AnimatableExtend装饰的属性方法时，该方法需在同一组件的animation属性之前调用，动画过渡效果才能生效。

**起始版本：** 10

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-declare const AnimatableExtend: MethodDecorator & ((value: Object) => MethodDecorator)--><!--Device-unnamed-declare const AnimatableExtend: MethodDecorator & ((value: Object) => MethodDecorator)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
