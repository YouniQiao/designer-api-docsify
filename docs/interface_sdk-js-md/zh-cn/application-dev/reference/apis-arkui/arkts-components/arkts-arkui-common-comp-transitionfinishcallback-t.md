# TransitionFinishCallback

```TypeScript
declare type TransitionFinishCallback = (transitionIn: boolean) => void
```

定义组件转场动画结束回调的类型。

> **说明：** 

> 1. 当通过触发一棵子树的上下树，进而递归地触发出现消失转场时，只能保证根组件的消失动画结束回调能被调用。如果子组件的消失动画结束回调时间晚于根组件的消失动画结束回调，由于整棵子树已被销毁，子组件的结束回调不会被调用。
> 2. 当同一组件的最后一个同类型（即出现或者消失）的动画结束后，才会调用结束回调。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本12开始，该接口支持在ArkTS卡片中使用。

<!--Device-unnamed-declare type TransitionFinishCallback = (transitionIn: boolean) => void--><!--Device-unnamed-declare type TransitionFinishCallback = (transitionIn: boolean) => void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| transitionIn | boolean | 是 | 转场动画的结束回调类型。<br>true表示出现动画结束回调，false表示消失动画结束回调。 |
