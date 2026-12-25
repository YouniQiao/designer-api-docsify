# timer.h

## 概述

声明定时器的C接口。<br> 提供基于QoS等级的定时器能力，支持在指定超时时间后执行回调函数，可用于延时任务调度等场景。

**库：** libffrt.z.so

**系统能力：** SystemCapability.Resourceschedule.Ffrt.Core

**起始版本：** 12

**相关模块：** [FFRT](capi-function-flow-runtime-kit-ffrt.md)

## 汇总

### 函数

| 名称 | 描述 |
| -- | -- |
| [FFRT_C_API ffrt_timer_t ffrt_timer_start(ffrt_qos_t qos, uint64_t timeout, void\* data, ffrt_timer_cb cb, bool repeat)](#ffrt_timer_start) | 在FFRT工作线程上启动定时器。<br> 避免在`cb`中调用`exit`或[ffrt_timer_stop()](capi-timer-h.md#ffrt_timer_stop)，以防止未定义行为或死锁。 |
| [FFRT_C_API int ffrt_timer_stop(ffrt_qos_t qos, ffrt_timer_t handle)](#ffrt_timer_stop) | 停止FFRT工作线程上的定时器。<br> 该接口为阻塞接口。请避免在回调函数内调用该接口，以防止死锁或同步问题。当`handle`对应的回调正在执行时， 该函数会等待回调完成后再返回。 |
| [FFRT_C_API int ffrt_timer_stop_async(ffrt_timer_t handle, ffrt_timer_cb clean_cb, void\* data)](#ffrt_timer_stop_async) | 在FFRT工作线程上异步停止定时器。<br> 该接口为非阻塞接口。如果当前正在执行与`handle`关联的回调， `clean_cb`将在正在运行的回调执行完成后被调用；否则，将在移除定时器数据后立即调用`clean_cb`。 与[ffrt_timer_stop()](capi-timer-h.md#ffrt_timer_stop)()不同，该函数可以在定时器回调内部安全调用，例如在重复定时器的回调中停止自身。<br> 约束条件： - `handle`必须来源于此前对[ffrt_timer_start()](capi-timer-h.md#ffrt_timer_start)()的调用。 - 同一个`handle`不得多次传入`ffrt_timer_stop_async()`。 - 请勿在该`handle`对应的`clean_cb`内部对该`handle`调用`ffrt_timer_stop_async()`。 |

## 函数说明

### ffrt_timer_start()

```c
FFRT_C_API ffrt_timer_t ffrt_timer_start(ffrt_qos_t qos, uint64_t timeout, void* data, ffrt_timer_cb cb, bool repeat)
```

**描述：**

在FFRT工作线程上启动定时器。<br> 避免在`cb`中调用`exit`或[ffrt_timer_stop()](capi-timer-h.md#ffrt_timer_stop)，以防止未定义行为或死锁。

<!--Device-FFRT_C_API ffrt_timer_t ffrt_timer_start(ffrt_qos_t qos, uint64_t timeout, void* data, ffrt_timer_cb cb, bool repeat)--><!--Device-FFRT_C_API ffrt_timer_t ffrt_timer_start(ffrt_qos_t qos, uint64_t timeout, void* data, ffrt_timer_cb cb, bool repeat)-End-->

**系统能力：** SystemCapability.Resourceschedule.Ffrt.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ffrt_qos_t qos | 运行定时器的工作线程的QoS等级。 |
| uint64_t timeout | 超时时间，单位是毫秒。 |
| void\* data | 传递给`cb`的用户数据。 |
| [ffrt_timer_cb](capi-type-def-h.md#ffrt_timer_cb) cb | 超时后执行的用户回调函数。 |
| bool repeat | 是否重复执行该定时器。`true`表示重复，`false`表示只执行一次。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| FFRT_C_API ffrt_timer_t | 定时器句柄；若回调函数为空指针或QoS映射未注册则返回`-1`。 |

**参考：**

[ffrt_timer_stop()](capi-timer-h.md#ffrt_timer_stop)


### ffrt_timer_stop()

```c
FFRT_C_API int ffrt_timer_stop(ffrt_qos_t qos, ffrt_timer_t handle)
```

**描述：**

停止FFRT工作线程上的定时器。<br> 该接口为阻塞接口。请避免在回调函数内调用该接口，以防止死锁或同步问题。当`handle`对应的回调正在执行时， 该函数会等待回调完成后再返回。

<!--Device-FFRT_C_API int ffrt_timer_stop(ffrt_qos_t qos, ffrt_timer_t handle)--><!--Device-FFRT_C_API int ffrt_timer_stop(ffrt_qos_t qos, ffrt_timer_t handle)-End-->

**系统能力：** SystemCapability.Resourceschedule.Ffrt.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ffrt_qos_t qos | 运行定时器的工作线程的QoS等级。必须与[ffrt_timer_start()](capi-timer-h.md#ffrt_timer_start)中使用的QoS等级一致。 |
| ffrt_timer_t handle | 目标定时器句柄，由[ffrt_timer_start()](capi-timer-h.md#ffrt_timer_start)返回。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| FFRT_C_API int | 操作成功时返回`0`；否则返回`-1`。 |

**参考：**

[ffrt_timer_start()](capi-timer-h.md#ffrt_timer_start)


### ffrt_timer_stop_async()

```c
FFRT_C_API int ffrt_timer_stop_async(ffrt_timer_t handle, ffrt_timer_cb clean_cb, void* data)
```

**描述：**

在FFRT工作线程上异步停止定时器。<br> 该接口为非阻塞接口。如果当前正在执行与`handle`关联的回调， `clean_cb`将在正在运行的回调执行完成后被调用；否则，将在移除定时器数据后立即调用`clean_cb`。 与[ffrt_timer_stop()](capi-timer-h.md#ffrt_timer_stop)()不同，该函数可以在定时器回调内部安全调用，例如在重复定时器的回调中停止自身。<br> 约束条件：

- `handle`必须来源于此前对[ffrt_timer_start()](capi-timer-h.md#ffrt_timer_start)()的调用。
- 同一个`handle`不得多次传入`ffrt_timer_stop_async()`。
- 请勿在该`handle`对应的`clean_cb`内部对该`handle`调用`ffrt_timer_stop_async()`。

<!--Device-FFRT_C_API int ffrt_timer_stop_async(ffrt_timer_t handle, ffrt_timer_cb clean_cb, void* data)--><!--Device-FFRT_C_API int ffrt_timer_stop_async(ffrt_timer_t handle, ffrt_timer_cb clean_cb, void* data)-End-->

**系统能力：** SystemCapability.Resourceschedule.Ffrt.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ffrt_timer_t handle | [in] 表示由[ffrt_timer_start()](capi-timer-h.md#ffrt_timer_start)()返回的目标定时器句柄。 |
| [ffrt_timer_cb](capi-type-def-h.md#ffrt_timer_cb) clean_cb | [in] 表示定时器停止后将执行的清理回调函数。 |
| void\* data | [in] 表示传入clean_cb的用户数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| FFRT_C_API int | 成功返回`0`；否则返回`-1`。 |

**参考：**

[ffrt_timer_start()](capi-timer-h.md#ffrt_timer_start)
[ffrt_timer_stop()](capi-timer-h.md#ffrt_timer_stop)



