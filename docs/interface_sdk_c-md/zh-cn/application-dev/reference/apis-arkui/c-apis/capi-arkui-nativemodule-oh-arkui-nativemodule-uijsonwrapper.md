# OH_ArkUI_NativeModule_UIJsonWrapper

```c
typedef struct OH_ArkUI_NativeModule_UIJsonWrapper OH_ArkUI_NativeModule_UIJsonWrapper
```

## 概述

定义内部结构不对外公开的不可变JSON数据对象。<br> 该对象保存一个JSON字符串，既用于承载框架传递的UI感知数据，也用于承载应用注入的UI控制命令。<br> 该对象不使用引用计数。复制对象指针仅产生借用别名，不会创建独立对象或增加所有权。 对象的所有者必须且只能销毁该对象一次。销毁后，所有别名及数据指针均失效，不得再次使用或销毁。

<!--Device-typedef struct OH_ArkUI_NativeModule_UIJsonWrapper OH_ArkUI_NativeModule_UIJsonWrapper--><!--Device-typedef struct OH_ArkUI_NativeModule_UIJsonWrapper OH_ArkUI_NativeModule_UIJsonWrapper-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**相关模块：** [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

**所在头文件：** [ui_json_wrapper.h](capi-ui-json-wrapper-h.md)

