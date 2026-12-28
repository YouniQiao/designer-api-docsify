# ArkUI_Context

```c
typedef struct ArkUI_Context ArkUI_Context
```

## 概述

ArkUI native UI 的上下文实例对象，用于表示组件所在页面的 UIContext。其指针类型为 [ArkUI_ContextHandle](capi-arkui-nativemodule-arkui-context8h.md)，开发者可通过 [OH_ArkUI_GetContextByNode()](capi-native-node-h.md#oh_arkui_getcontextbynode) 获取对应上下文，并将其作为拖拽操作、动画、UI 任务调度等接口的上下文入参。

<!--Device-typedef struct ArkUI_Context ArkUI_Context--><!--Device-typedef struct ArkUI_Context ArkUI_Context-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**相关模块：** [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

**所在头文件：** [common_type.h](capi-common-type-h.md)

