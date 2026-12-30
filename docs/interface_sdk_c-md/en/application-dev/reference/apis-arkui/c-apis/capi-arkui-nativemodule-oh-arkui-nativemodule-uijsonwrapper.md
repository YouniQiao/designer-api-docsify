# OH_ArkUI_NativeModule_UIJsonWrapper

```c
typedef struct OH_ArkUI_NativeModule_UIJsonWrapper OH_ArkUI_NativeModule_UIJsonWrapper
```

## Overview

Defines an immutable JSON data object whose internal structure is not exposed to the public. This object stores a JSON character string, which is used to carry UI-aware data transferred by the framework and UI control commands injected by applications. This object does not use reference counting. Copying object pointers only produces borrowed aliases and does not create independent objects or increase ownership. The owner of an object must destroy the object only once. After destruction, all aliases and data pointers are invalid and cannot be used or destroyed again.

<!--Device-typedef struct OH_ArkUI_NativeModule_UIJsonWrapper OH_ArkUI_NativeModule_UIJsonWrapper--><!--Device-typedef struct OH_ArkUI_NativeModule_UIJsonWrapper OH_ArkUI_NativeModule_UIJsonWrapper-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Related module**: [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

**Header file**: [ui_json_wrapper.h](capi-ui-json-wrapper-h.md)

