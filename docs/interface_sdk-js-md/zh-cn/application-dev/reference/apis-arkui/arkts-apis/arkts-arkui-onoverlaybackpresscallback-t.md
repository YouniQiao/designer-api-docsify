# OnOverlayBackPressCallback

```TypeScript
export declare type OnOverlayBackPressCallback = () => boolean
```

定义拦截Overlay侧滑返回事件的回调类型。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-export declare type OnOverlayBackPressCallback = () => boolean--><!--Device-unnamed-export declare type OnOverlayBackPressCallback = () => boolean-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否拦截返回事件。<br>返回true表示拦截返回事件，事件不会向下层组件传递；返回false表示不拦截，事件将向下层组件透传。 |
