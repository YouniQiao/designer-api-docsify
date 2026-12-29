# NativeWindow

## 概述

定义错误码。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**起始版本：** 8

## 文件汇总

| 名称 | 描述 |
| -- | -- |
| [graphic_error_code.h](capi-graphic-error-code-h.md) | 定义错误码。 |
| [buffer_handle.h](capi-buffer-handle-h.md) | 定义NativeWindow模块使用的BufferHandle的结构体。 |
| [external_window.h](capi-external-window-h.md) | 定义获取和使用NativeWindow的相关函数。NativeWindow基于生产者-消费者模型，通过Buffer队列管理图形缓冲区的申请、写入和消费。 开发者通过OHNativeWindow申请OHNativeWindowBuffer，向缓冲区写入内容后送回Buffer队列供消费者使用，完成内容渲染流程。 使用方法可参考[NativeWindow开发指导（C/C++）](../../../../graphics/native-window-guidelines.md)。 |
