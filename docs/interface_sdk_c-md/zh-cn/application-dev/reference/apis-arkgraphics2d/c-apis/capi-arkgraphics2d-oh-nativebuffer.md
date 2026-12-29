# OH_NativeBuffer

## 概述

提供NativeBuffer功能，通过提供的接口，可以实现共享内存的申请、使用、属性查询、释放等操作。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 9

## 文件汇总

| 名称 | 描述 |
| -- | -- |
| [buffer_common.h](capi-buffer-common-h.md) | 提供NativeBuffer模块的公共类型定义，包括颜色空间、元数据类型、像素格式、转换类型等枚举定义，用于图形处理中的缓冲区配置和管理。支持多种颜色空间标准（如BT601、BT709、BT2020、P3等）和像素格式（如RGB、YUV、RGBA等），适用于视频编解码、图像处理、相机预览等需要灵活配置缓冲区属性的图形场景，帮助开发者实现不同格式间的兼容转换和高效处理。 |
| [native_buffer.h](capi-native-buffer-h.md) | 定义获取和使用NativeBuffer的相关函数。提供NativeBuffer的创建分配、引用计数管理、ION内存映射、 属性配置查询、颜色空间与元数据设置及跨进程序列化传输等能力，适用于图形渲染、图像处理和跨进程共享缓冲区等场景， 帮助开发者高效管理图形数据并避免内存泄漏。 |
