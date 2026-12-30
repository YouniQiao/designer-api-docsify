# @ohos.arkui.advanced.TreeViewV2

## 导入模块

```TypeScript
import { CallbackParamV2, NodeParamV2, TreeControllerV2, TreeListenerV2, TreeListenerManagerV2, TreeViewV2 } from '@kit.ArkUI';
```

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [TreeControllerV2](arkts-arkui-arkui-advanced-treeviewv2-treecontrollerv2-c.md) | 树视图组件的控制器，可以将此对象绑定至树视图组件，然后通过它控制树的节点信息，同一个控制器不可以控制多个树视图组件。 |
| [TreeListenerManagerV2](arkts-arkui-arkui-advanced-treeviewv2-treelistenermanagerv2-c.md) | 树视图组件的监听管理器，用于管理树视图监听器的变化。将此对象绑定至树视图组件后使用，同一个监听管理器不可以控制多个树视图组件。该管理器采用单例模式设计，通过getInstance获取全局唯一实例，再通过getTreeListener获取监听器实例。 |
| [TreeListenerV2](arkts-arkui-arkui-advanced-treeviewv2-treelistenerv2-c.md) | 树视图组件的监听器，用于监听树视图节点的变化。将此对象绑定至树视图组件后使用，同一个树视图监听器不可以控制多个树视图组件。该监听器提供on和once两种事件注册方式：on方法持续监听事件直至取消，once方法监听一次后自动销毁。使用完毕后，需在组件销毁时调用offNodeClick、offNodeAdd等方法取消监听，避免内存泄漏。 |

### 结构体

| 名称 | 说明 |
| --- | --- |
| [TreeViewV2](arkts-arkui-arkui-advanced-treeviewv2-treeviewv2-s.md) | 树视图V2组件。树视图作为一种分层显示的列表，适合显示嵌套结构。拥有父列表项和子列表项，可展开或折叠。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [CallbackParamV2](arkts-arkui-arkui-advanced-treeviewv2-callbackparamv2-i.md) | 节点回调参数接口，用于传递节点事件回调的参数信息。 |
| [NodeParamV2](arkts-arkui-arkui-advanced-treeviewv2-nodeparamv2-i.md) | 节点参数接口，用于配置树节点的属性。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [OnChangedCallback](arkts-arkui-onchangedcallback-t.md) | 节点事件回调函数类型。 |
| [OnContainerCallback](arkts-arkui-oncontainercallback-t.md) | 容器回调函数类型，用于定义绑定在树节点上的子组件回调。 |
