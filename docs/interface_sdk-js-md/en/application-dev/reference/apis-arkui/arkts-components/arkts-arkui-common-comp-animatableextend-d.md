# @AnimatableExtend

```TypeScript
declare const AnimatableExtend: MethodDecorator & ((value: Object) => MethodDecorator)
```

The @AnimatableExtend decorator is used to customize animatable property methods. Functions defined within this decorator are called on a frame-by-frame basis during the animation process until the animation ends.

Call the decorated method before **animation** on the same component. This lets the animation interpolate changes to the property. You can define how to interpolate values that do not normally animate, such as the points of a **Polyline**, or update the layout on each frame.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-unnamed-declare const AnimatableExtend: MethodDecorator & ((value: Object) => MethodDecorator)--><!--Device-unnamed-declare const AnimatableExtend: MethodDecorator & ((value: Object) => MethodDecorator)-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
