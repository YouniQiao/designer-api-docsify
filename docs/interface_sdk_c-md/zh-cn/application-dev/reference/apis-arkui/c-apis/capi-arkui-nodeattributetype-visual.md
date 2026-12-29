# 视效属性

## 概述

定义ArkUI在Native侧可以设置的属性样式集合。

**起始版本：** 12

**相关模块：** [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

**所在头文件：** [native_node.h](capi-native-node-h.md)

### NODE_TRANSFORM

```c
NODE_TRANSFORM
```

**描述：**

矩阵变换功能，可对图形进行平移、旋转和缩放等，支持属性设置，属性重置和属性获取接口。 属性设置方法参数[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md)格式： .value[0...15].f32：4x4变换矩阵的16个浮点数，矩阵按列优先排列，即value[0]~value[3]为第1列，value[4]~value[7]为第2列， value[8]~value[11]为第3列，value[12]~value[15]为第4列。 .size：取值须大于0。当size<16时，缺失的元素按下标用单位阵的对应元素填充（对角线位置value[0]、value[5]、value[10]、value[15]填1，其余填0）。 建议传入16个值，避免因隐式填充产生歧义。 属性获取方法返回值[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md)格式： .value[0...15].f32：4x4矩阵变换的16个浮点数元素值，与矩阵各列的对应关系同设置接口（按列优先）。

<!--Device-NODE_TRANSFORM--><!--Device-NODE_TRANSFORM-End-->

**起始版本：** 12

### NODE_TRANSFORM_3D

```c
NODE_TRANSFORM_3D = 128
```

**描述：**

定义3D变换属性，用于设置组件的3D变换矩阵。当涉及带透视效果的3D变换时，[NODE_TRANSFORM](capi-arkui-nodeattributetype.md#arkui_nodeattributetype)的显示效果可能不正确， 此时推荐使用此属性。支持属性设置，属性重置和属性获取接口。如果重置此属性，组件将恢复为单位矩阵（无变换）。<br> **属性设置方法参数[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md)格式：** <ul> <li>.value[0...15].f32：16个浮点数，表示4x4变换矩阵。此时[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md)中的size取值必须为16。</li> <li>.object：指向[ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)对象的指针，表示4x4变换矩阵。使用.value或.object之一来设置矩阵，如果同时设置，.value优先。</li> </ul> **属性获取方法返回值[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md)格式：** <ul> <li>.value[0...15].f32：16个浮点数，表示当前3D变换矩阵。</li> </ul>

<!--Device-NODE_TRANSFORM_3D = 128--><!--Device-NODE_TRANSFORM_3D = 128-End-->

**起始版本：** 26.0.1


