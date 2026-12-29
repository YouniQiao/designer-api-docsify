# OH_NativeImage

## 概述

定义获取和使用NativeImage的相关函数。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 9

## 文件汇总

| 名称 | 描述 |
| -- | -- |
| [native_image.h](capi-native-image-h.md) | 定义获取和使用NativeImage的相关函数。NativeImage模块提供了Surface和OpenGL ES纹理之间的桥接能力，支持生产端-消费端的buffer流转机制。 开发者可以通过OH_NativeImage将Surface的内容绑定到OpenGL ES纹理进行渲染，或作为消费端获取buffer进行处理。 使用方法可参考[NativeImage开发指导 (C/C++)](../../../../graphics/native-image-guidelines.md)。 |
