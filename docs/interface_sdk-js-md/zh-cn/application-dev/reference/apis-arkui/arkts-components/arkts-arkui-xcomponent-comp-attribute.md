# XComponent属性/事件

```TypeScript
declare class XComponentAttribute extends CommonMethod<XComponentAttribute>
```

定义XComponentAttribute。

除通用属性外，还支持以下属性。

从API版本12开始，当type设置为**SURFACE**或**TEXTURE**时，支持[通用事件](arkts-arkui-common-comp-commonmethod-c.md)。

**继承/实现关系：** XComponentAttribute extends CommonMethod&lt;XComponentAttribute&gt;

**起始版本：** 8

<!--Device-unnamed-declare class XComponentAttribute extends CommonMethod<XComponentAttribute>--><!--Device-unnamed-declare class XComponentAttribute extends CommonMethod<XComponentAttribute>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## bufferQueueCount

```TypeScript
bufferQueueCount(count: number)
```

设置XComponent的buffer队列大小。未通过该接口设置时，默认大小为5。

XComponent持有的Surface通过buffer队列进行渲染上屏：生产侧（应用、相机、播放器等）将渲染内容提交到buffer队列，系统渲染侧从队列中获取buffer并显示到屏幕。buffer队列大小决定了渲染链路中可同时流转的buffer数量：

- 队列越小，画面从生产到上屏的时延越低，占用的内存越少，适用于相机预览、投屏等对显示时延敏感的场景； 
- 队列越大，渲染缓冲越充裕，可更好地吸收生产侧的帧率波动，适用于视频播放等对流畅性要求较高、对时延不敏感的场景。

该属性支持运行时动态修改：组件创建后，可根据使用场景动态切换buffer队列大小。例如，从视频播放切换到相机预览时，可将队列调小以降低显示时延；从相机预览切换到视频播放时，可将队列调大以获得更充裕的渲染缓冲。

> **说明：** 
> 
> 在buffer轮转过程中修改buffer队列大小，可能引起丢帧。建议在切换前后短暂停止生产侧的渲染提交，以减少丢帧。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-XComponentAttribute-bufferQueueCount(count: number): XComponentAttribute--><!--Device-XComponentAttribute-bufferQueueCount(count: number): XComponentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| count | number | 是 | buffer队列大小。<br>取值范围：[2, 5]。大于5的值按5处理，小于2的值按2处理，传入非整数值时按默认值5处理。 |

## enableAnalyzer

```TypeScript
enableAnalyzer(enable: boolean)
```

设置组件支持AI分析，当前支持主体识别、文字识别和对象查找等功能。本功能需要搭配XComponentController的startImageAnalyzer和stopImageAnalyzer一起使用。不能和overlay属性同时使用，两者同时设置时overlay中CustomBuilder属性将失效。AI分析功能依赖设备能力。 
> **说明：** 
> 
> 仅type为SURFACE或TEXTURE时该功能有效。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-XComponentAttribute-enableAnalyzer(enable: boolean): XComponentAttribute--><!--Device-XComponentAttribute-enableAnalyzer(enable: boolean): XComponentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | boolean | 是 | 是否启用AI分析功能。<br>true：开启AI分析；false：关闭AI分析。<br>默认值：false |

## enableSecure

```TypeScript
enableSecure(isSecure: boolean)
```

防止组件内自绘制内容被截屏、录屏。 
> **说明：** 
> 
> 仅type为SURFACE时有效。
> 
> 不支持ArkUI NDK接口创建的XComponent组件。

**起始版本：** 13

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本13开始，该接口支持在原子化服务中使用。

<!--Device-XComponentAttribute-enableSecure(isSecure: boolean): XComponentAttribute--><!--Device-XComponentAttribute-enableSecure(isSecure: boolean): XComponentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isSecure | boolean | 是 | 是否开启隐私图层模式。<br>true：开启隐私图层模式；false：关闭隐私图层模式。<br>默认值：false |

## enableSurfaceVisibilityLifecycle

```TypeScript
enableSurfaceVisibilityLifecycle(isVisibilityLifecycle: Optional<boolean>)
```

为XComponent启用Surface可见性生命周期。未通过该接口设置时，默认禁用Surface可见性生命周期。

默认情况下，XComponent持有的Surface生命周期回调跟随组件的挂载与卸载触发。启用后，Surface生命周期回调跟随组件的可见性变化触发：组件不可见时触发[onSurfaceDestroyed](arkts-arkui-xcomponent-comp-xcomponentcontroller-c.md#onsurfacedestroyed)回调，组件重新可见时触发[onSurfaceCreated](arkts-arkui-xcomponent-comp-xcomponentcontroller-c.md#onsurfacecreated)回调。开发者可在组件不显示时释放Surface资源，降低内存占用。

> **说明：** 
> 
> 可见性变化涵盖visibility属性修改、组件上下树、组件移出/进入屏幕可视区域、应用窗口前后台切换，以及PC应用窗口被完全不透明上层窗口完全遮挡的场景。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-XComponentAttribute-enableSurfaceVisibilityLifecycle(isVisibilityLifecycle: Optional<boolean>): XComponentAttribute--><!--Device-XComponentAttribute-enableSurfaceVisibilityLifecycle(isVisibilityLifecycle: Optional<boolean>): XComponentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isVisibilityLifecycle | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;boolean&gt; | 是 | 是否启用Surface可见性生命周期。<br>true：启用，Surface生命周期回调跟随组件可见性变化；false：关闭，Surface生命周期回调跟随组件挂载与卸载。传入undefined时按false处理。 |

## hdrBrightness

```TypeScript
hdrBrightness(brightness: number)
```

用于调整组件播放HDR视频的亮度。

**起始版本：** 20

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本20开始，该接口支持在原子化服务中使用。

<!--Device-XComponentAttribute-hdrBrightness(brightness: number): XComponentAttribute--><!--Device-XComponentAttribute-hdrBrightness(brightness: number): XComponentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| brightness | number | 是 | HDR视频的亮度。<br>默认值：1.0<br>取值范围：[0.0, 1.0]。小于0.0的值按0.0处理，大于1.0的值按1.0处理，其他异常值按1.0处理。<br>0.0表示视频按照SDR亮度显示，1.0表示视频按照当前允许的最高HDR亮度显示。 |

## hdrBrightness

```TypeScript
hdrBrightness(brightness: number, type?: HdrType)
```

用于调整组件播放HDR视频的亮度。

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本24开始，该接口支持在原子化服务中使用。

<!--Device-XComponentAttribute-hdrBrightness(brightness: number, type?: HdrType): XComponentAttribute--><!--Device-XComponentAttribute-hdrBrightness(brightness: number, type?: HdrType): XComponentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| brightness | number | 是 | HDR视频的亮度。<br>默认值：1.0<br>取值范围：[0.0, 1.0]。小于0.0的值按0.0处理，大于1.0的值按1.0处理，其他异常值按1.0处理。<br>0.0表示视频按照SDR亮度显示，1.0表示视频按照当前允许的最高HDR亮度显示。 |
| type | [HdrType](arkts-arkui-xcomponent-comp-hdrtype-e.md) | 否 | 显示HDR内容时的HDR类型。<br>默认值：**HdrType.DEFAULT** |

## onDestroy

```TypeScript
onDestroy(event: VoidCallback)
```

Native卸载完成时回调事件。与onSurfaceDestroyed的区别：onDestroy适用于设置libraryname参数的场景，回调无参数；onSurfaceDestroyed适用于未设置libraryname参数的场景，回调参数为surfaceId。

**起始版本：** 8

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-XComponentAttribute-onDestroy(event: VoidCallback): XComponentAttribute--><!--Device-XComponentAttribute-onDestroy(event: VoidCallback): XComponentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [function](../../apis-arkts/arkts-apis/arkts-arkts-taskpool-task-c.md) | 是 | Native卸载完成时回调事件。<br>**适用版本：** 8 - 17 |
| event | [VoidCallback](../arkts-apis/arkts-arkui-voidcallback-t.md) | 是 | Native卸载完成时回调事件。<br>**适用版本：** 18 |

## onLoad

```TypeScript
onLoad(callback: OnNativeLoadCallback)
```

Native加载完成时回调事件。

**起始版本：** 8

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-XComponentAttribute-onLoad(callback: OnNativeLoadCallback): XComponentAttribute--><!--Device-XComponentAttribute-onLoad(callback: OnNativeLoadCallback): XComponentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [function](../../apis-arkts/arkts-apis/arkts-arkts-taskpool-task-c.md) | 是 | 插件加载完成时回调事件，用于获取XComponent实例对象的context。<br>**适用版本：** 8 - 17 |
| callback | [OnNativeLoadCallback](arkts-arkui-xcomponent-comp-onnativeloadcallback-t.md) | 是 | Native加载完成时回调事件，用于获取XComponent实例对象的context。<br>**适用版本：** 18 |
