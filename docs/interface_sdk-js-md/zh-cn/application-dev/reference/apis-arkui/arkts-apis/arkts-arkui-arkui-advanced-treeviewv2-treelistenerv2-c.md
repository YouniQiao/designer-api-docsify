# TreeListenerV2

```TypeScript
export declare class TreeListenerV2
```

树视图组件的监听器，用于监听树视图节点的变化。将此对象绑定至树视图组件后使用，同一个树视图监听器不可以控制多个树视图组件。该监听器提供on和once两种事件注册方式：on方法持续监听事件直至取消，once方法监听一次后自动销毁。使用完毕后，需在组件销毁时调用offNodeClick、offNodeAdd等方法取消监听，避免内存泄漏。

**起始版本：** 26.0.0

<!--Device-unnamed-export declare class TreeListenerV2--><!--Device-unnamed-export declare class TreeListenerV2-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { CallbackParamV2, NodeParamV2, TreeControllerV2, TreeListenerV2, TreeListenerManagerV2, TreeViewV2 } from '@kit.ArkUI';
```

## offNodeAdd

```TypeScript
offNodeAdd(callback?: OnChangedCallback): void
```

取消节点添加事件监听。使用callback回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TreeListenerV2-offNodeAdd(callback?: OnChangedCallback): void--><!--Device-TreeListenerV2-offNodeAdd(callback?: OnChangedCallback): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 否 | 节点添加回调函数。传入时取消对应的监听，否则取消所有节点添加监听。 |

## offNodeClick

```TypeScript
offNodeClick(callback?: OnChangedCallback): void
```

取消节点点击事件监听。使用callback回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TreeListenerV2-offNodeClick(callback?: OnChangedCallback): void--><!--Device-TreeListenerV2-offNodeClick(callback?: OnChangedCallback): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 否 | 节点点击回调函数。传入时取消对应的监听，否则取消所有节点点击监听。 |

## offNodeDelete

```TypeScript
offNodeDelete(callback?: OnChangedCallback): void
```

取消节点删除事件监听。使用callback回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TreeListenerV2-offNodeDelete(callback?: OnChangedCallback): void--><!--Device-TreeListenerV2-offNodeDelete(callback?: OnChangedCallback): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 否 | 节点删除回调函数。传入时取消对应的监听，否则取消所有节点删除监听。 |

## offNodeModify

```TypeScript
offNodeModify(callback?: OnChangedCallback): void
```

取消节点修改事件监听。使用callback回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TreeListenerV2-offNodeModify(callback?: OnChangedCallback): void--><!--Device-TreeListenerV2-offNodeModify(callback?: OnChangedCallback): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 否 | 节点修改回调函数。传入时取消对应的监听，否则取消所有节点修改监听。 |

## offNodeMove

```TypeScript
offNodeMove(callback?: OnChangedCallback): void
```

取消节点移动事件监听。使用callback回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TreeListenerV2-offNodeMove(callback?: OnChangedCallback): void--><!--Device-TreeListenerV2-offNodeMove(callback?: OnChangedCallback): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 否 | 节点移动回调函数。传入时取消对应的监听，否则取消所有节点移动监听。 |

## onceNodeAdd

```TypeScript
onceNodeAdd(callback: OnChangedCallback): void
```

注册节点添加事件监听，监听一次后自动销毁。使用callback回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TreeListenerV2-onceNodeAdd(callback: OnChangedCallback): void--><!--Device-TreeListenerV2-onceNodeAdd(callback: OnChangedCallback): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 是 | 节点添加回调函数。 |

## onceNodeClick

```TypeScript
onceNodeClick(callback: OnChangedCallback): void
```

注册节点点击事件监听，监听一次后自动销毁。使用callback回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TreeListenerV2-onceNodeClick(callback: OnChangedCallback): void--><!--Device-TreeListenerV2-onceNodeClick(callback: OnChangedCallback): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 是 | 节点点击回调函数。 |

## onceNodeDelete

```TypeScript
onceNodeDelete(callback: OnChangedCallback): void
```

注册节点删除事件监听，监听一次后自动销毁。使用callback回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TreeListenerV2-onceNodeDelete(callback: OnChangedCallback): void--><!--Device-TreeListenerV2-onceNodeDelete(callback: OnChangedCallback): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 是 | 节点删除回调函数。 |

## onceNodeModify

```TypeScript
onceNodeModify(callback: OnChangedCallback): void
```

注册节点修改事件监听，监听一次后自动销毁。使用callback回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TreeListenerV2-onceNodeModify(callback: OnChangedCallback): void--><!--Device-TreeListenerV2-onceNodeModify(callback: OnChangedCallback): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 是 | 节点修改回调函数。 |

## onceNodeMove

```TypeScript
onceNodeMove(callback: OnChangedCallback): void
```

注册节点移动事件监听，监听一次后自动销毁。节点移动通过拖拽操作触发。使用callback回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TreeListenerV2-onceNodeMove(callback: OnChangedCallback): void--><!--Device-TreeListenerV2-onceNodeMove(callback: OnChangedCallback): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 是 | 节点移动回调函数。 |

## onNodeAdd

```TypeScript
onNodeAdd(callback: OnChangedCallback): void
```

注册节点添加事件监听，持续监听节点添加事件。使用callback回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TreeListenerV2-onNodeAdd(callback: OnChangedCallback): void--><!--Device-TreeListenerV2-onNodeAdd(callback: OnChangedCallback): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 是 | 节点添加回调函数。 |

## onNodeClick

```TypeScript
onNodeClick(callback: OnChangedCallback): void
```

注册节点点击事件监听，持续监听节点点击事件。使用callback回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TreeListenerV2-onNodeClick(callback: OnChangedCallback): void--><!--Device-TreeListenerV2-onNodeClick(callback: OnChangedCallback): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 是 | 节点点击回调函数。 |

## onNodeDelete

```TypeScript
onNodeDelete(callback: OnChangedCallback): void
```

注册节点删除事件监听，持续监听节点删除事件。使用callback回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TreeListenerV2-onNodeDelete(callback: OnChangedCallback): void--><!--Device-TreeListenerV2-onNodeDelete(callback: OnChangedCallback): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 是 | 节点删除回调函数。 |

## onNodeModify

```TypeScript
onNodeModify(callback: OnChangedCallback): void
```

注册节点修改事件监听，持续监听节点修改事件。使用callback回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TreeListenerV2-onNodeModify(callback: OnChangedCallback): void--><!--Device-TreeListenerV2-onNodeModify(callback: OnChangedCallback): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 是 | 节点修改回调函数。 |

## onNodeMove

```TypeScript
onNodeMove(callback: OnChangedCallback): void
```

注册节点移动事件监听，持续监听节点移动事件。节点移动通过拖拽操作触发。使用callback回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TreeListenerV2-onNodeMove(callback: OnChangedCallback): void--><!--Device-TreeListenerV2-onNodeMove(callback: OnChangedCallback): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 是 | 节点移动回调函数。 |
