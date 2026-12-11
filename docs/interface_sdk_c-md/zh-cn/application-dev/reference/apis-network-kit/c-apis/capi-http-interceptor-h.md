# http_interceptor.h

## 概述

定义HTTP全局拦截器模块的接口，分为只读拦截器与可修改拦截器两类。通过全局只读拦截器，开发者可以监控应用内部通过所支持的系统网络组件发起的所有HTTP请求，实现日志记录功能，也可以在全局可修改拦截器中添加自定义逻辑， 修改应用内部通过所支持的系统网络组件发起的HTTP请求的请求头、响应头、响应体。

**库：** libhttp_interceptor.so

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 24

**相关模块：** [netstack](capi-network-kit-netstack.md)

## 汇总

### 函数

| 名称 | 描述 |
| -- | -- |
| [int32_t OH_Http_AddReadOnlyInterceptor(struct OH_Http_Interceptor \*interceptor)](#oh_http_addreadonlyinterceptor) | 添加一个HTTP全局只读拦截器。 |
| [int32_t OH_Http_AddWritableInterceptor(struct OH_Http_Interceptor \*interceptor)](#oh_http_addwritableinterceptor) | 添加一个HTTP全局可修改拦截器。 |
| [int32_t OH_Http_RemoveInterceptor(struct OH_Http_Interceptor \*interceptor)](#oh_http_removeinterceptor) | 删除指定的HTTP全局拦截器。 |
| [int32_t OH_Http_RemoveAllInterceptors(int32_t groupId)](#oh_http_removeallinterceptors) | 删除指定组ID的所有HTTP拦截器。 |
| [int32_t OH_Http_StartAllInterceptors(int32_t groupId)](#oh_http_startallinterceptors) | 启用指定组ID的所有HTTP拦截器。 |
| [int32_t OH_Http_StopAllInterceptors(int32_t groupId)](#oh_http_stopallinterceptors) | 停用指定组ID的所有HTTP拦截器。 |
| [int32_t OH_Http_GetResponsePerformanceTimingInfo(const struct OH_Http_Interceptor_Response \*response, OH_Http_PerformanceTimingInfo \*timingInfo)](#oh_http_getresponseperformancetiminginfo) | 获取拦截器处理函数回调中HTTP响应的完整性能时间信息。<br> <br>- 该接口仅支持在响应阶段（OH_STAGE_RESPONSE）拦截器回调中调用，且response必须为回调传入的响应指针。 <br>response由Network Kit持有，仅在回调函数内部有效，回调返回后失效，调用方不得释放。 <br>- 调用前无需初始化timingInfo，调用成功时会填充各字段；调用失败时timingInfo保持不变。 <br>- timingInfo返回的dnsTiming、tcpTiming、tlsTiming、firstSendTiming、firstReceiveTiming、totalFinishTiming、 <br>redirectTiming与响应结构体response的performanceTiming字段中同名项的取值相同； <br>responseHeaderTiming、responseBodyTiming、 <br>totalTiming在回调时由Network Kit自行计时，仅当请求发起时已存在启用的响应拦截器时才有意义； <br>未在请求发起时启用响应拦截器时为0。 <br>- 该接口只能在拦截器处理函数回调所在线程内同步调用，在回调内另起新线程或 <br>异步调用该接口会导致入参response指针为空，返回401错误码。 |
| [int32_t OH_Http_GetResponseConnectionExtraInfo(const struct OH_Http_Interceptor_Response \*response, OH_Http_ConnectionExtraInfo \*info)](#oh_http_getresponseconnectionextrainfo) | 获取拦截器处理函数回调中HTTP响应的扩展连接信息。<br> <br>- 该接口仅支持在响应阶段（OH_STAGE_RESPONSE）拦截器回调中调用，且response必须为回调传入的响应指针。 <br>response由Network Kit持有，仅在回调函数内部有效，回调返回后失效，调用方不得释放。 <br>- 调用前无需初始化info，调用成功时会填充各字段；调用失败时info保持不变。 <br>- 该接口只能在拦截器处理函数回调所在线程内同步调用，在回调内另起新线程或 <br>异步调用该接口会导致入参response指针为空，返回401错误码。 <br>- 对于明文HTTP连接，info中的tlsVersion字段为 <br>[OH_HTTP_TLS_VERSION_DEFAULT](capi-http-interceptor-type-h.md#oh_http_tlsversion)，cipherSuite字段为空字符串。 |

## 函数说明

### OH_Http_AddReadOnlyInterceptor()

```c
int32_t OH_Http_AddReadOnlyInterceptor(struct OH_Http_Interceptor *interceptor)
```

**描述：**

添加一个HTTP全局只读拦截器。

> **说明：**
>
> The interceptor remains active until it is explicitly removed by the developer. you must call [OH_Http_RemoveInterceptor](capi-http-interceptor-h.md#oh_http_removeinterceptor) to release a specific interceptor or [OH_Http_RemoveAllInterceptors](capi-http-interceptor-h.md#oh_http_removeallinterceptors) to release a group of interceptors.

<!--Device-int32_t OH_Http_AddReadOnlyInterceptor(struct OH_Http_Interceptor *interceptor)--><!--Device-int32_t OH_Http_AddReadOnlyInterceptor(struct OH_Http_Interceptor *interceptor)-End-->

**系统能力：** SystemCapability.Communication.NetStack

**需要权限：** ohos.permission.INTERNET

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct OH_Http_Interceptor](capi-netstack-oh-http-interceptor.md) \*interceptor | 待添加的拦截器，指向OH_Http_Interceptor结构体的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功；返回值为201表示权限被拒绝；返回值为401表示参数错误。 |

### OH_Http_AddWritableInterceptor()

```c
int32_t OH_Http_AddWritableInterceptor(struct OH_Http_Interceptor *interceptor)
```

**描述：**

添加一个HTTP全局可修改拦截器。

> **说明：**
>
> The interceptor remains active until it is explicitly removed by the developer. you must call [OH_Http_RemoveInterceptor](capi-http-interceptor-h.md#oh_http_removeinterceptor) to release a specific interceptor or [OH_Http_RemoveAllInterceptors](capi-http-interceptor-h.md#oh_http_removeallinterceptors) to release a group of interceptors.

<!--Device-int32_t OH_Http_AddWritableInterceptor(struct OH_Http_Interceptor *interceptor)--><!--Device-int32_t OH_Http_AddWritableInterceptor(struct OH_Http_Interceptor *interceptor)-End-->

**系统能力：** SystemCapability.Communication.NetStack

**需要权限：** ohos.permission.INTERNET

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct OH_Http_Interceptor](capi-netstack-oh-http-interceptor.md) \*interceptor | 待添加的拦截器，指向OH_Http_Interceptor结构体的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功；返回值为201表示权限被拒绝；返回值为401表示参数错误。 |

### OH_Http_RemoveInterceptor()

```c
int32_t OH_Http_RemoveInterceptor(struct OH_Http_Interceptor *interceptor)
```

**描述：**

删除指定的HTTP全局拦截器。

<!--Device-int32_t OH_Http_RemoveInterceptor(struct OH_Http_Interceptor *interceptor)--><!--Device-int32_t OH_Http_RemoveInterceptor(struct OH_Http_Interceptor *interceptor)-End-->

**系统能力：** SystemCapability.Communication.NetStack

**需要权限：** ohos.permission.INTERNET

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct OH_Http_Interceptor](capi-netstack-oh-http-interceptor.md) \*interceptor | 待删除的拦截器，指向OH_Http_Interceptor结构体的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功；返回值为201表示权限被拒绝；返回值为401表示参数错误。 |

### OH_Http_RemoveAllInterceptors()

```c
int32_t OH_Http_RemoveAllInterceptors(int32_t groupId)
```

**描述：**

删除指定组ID的所有HTTP拦截器。

> **说明：**
>
> The groupId is allocated and managed by the application itself when creating interceptors. If multiple modules within the application need to use interceptors, the application must properly allocate and manage groupId to avoid conflicts. Conflicts in groupId between internal modules may lead to accidental deletion of interceptors when calling this function.

<!--Device-int32_t OH_Http_RemoveAllInterceptors(int32_t groupId)--><!--Device-int32_t OH_Http_RemoveAllInterceptors(int32_t groupId)-End-->

**系统能力：** SystemCapability.Communication.NetStack

**需要权限：** ohos.permission.INTERNET

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t groupId | 拦截器组ID。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功；返回值为201表示权限被拒绝；返回值为401表示参数错误。 |

### OH_Http_StartAllInterceptors()

```c
int32_t OH_Http_StartAllInterceptors(int32_t groupId)
```

**描述：**

启用指定组ID的所有HTTP拦截器。

<!--Device-int32_t OH_Http_StartAllInterceptors(int32_t groupId)--><!--Device-int32_t OH_Http_StartAllInterceptors(int32_t groupId)-End-->

**系统能力：** SystemCapability.Communication.NetStack

**需要权限：** ohos.permission.INTERNET

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t groupId | http global interceptor group id |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | [OH_HTTP_RESULT_OK](capi-net-http-type-h.md#http_errcode) 0 -if the operation is successful. [OH_HTTP_PERMISSION_DENIED](capi-net-http-type-h.md#http_errcode) 201 -if permission is denied. |

### OH_Http_StopAllInterceptors()

```c
int32_t OH_Http_StopAllInterceptors(int32_t groupId)
```

**描述：**

停用指定组ID的所有HTTP拦截器。

<!--Device-int32_t OH_Http_StopAllInterceptors(int32_t groupId)--><!--Device-int32_t OH_Http_StopAllInterceptors(int32_t groupId)-End-->

**系统能力：** SystemCapability.Communication.NetStack

**需要权限：** ohos.permission.INTERNET

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t groupId | http global interceptor group id |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | [OH_HTTP_RESULT_OK](capi-net-http-type-h.md#http_errcode) 0 -if the operation is successful. [OH_HTTP_PERMISSION_DENIED](capi-net-http-type-h.md#http_errcode) 201 -if permission is denied. |

### OH_Http_GetResponsePerformanceTimingInfo()

```c
int32_t OH_Http_GetResponsePerformanceTimingInfo(const struct OH_Http_Interceptor_Response *response, OH_Http_PerformanceTimingInfo *timingInfo)
```

**描述：**

获取拦截器处理函数回调中HTTP响应的完整性能时间信息。<br>

- 该接口仅支持在响应阶段（OH_STAGE_RESPONSE）拦截器回调中调用，且response必须为回调传入的响应指针。 <br>response由Network Kit持有，仅在回调函数内部有效，回调返回后失效，调用方不得释放。<br>
- 调用前无需初始化timingInfo，调用成功时会填充各字段；调用失败时timingInfo保持不变。<br>
- timingInfo返回的dnsTiming、tcpTiming、tlsTiming、firstSendTiming、firstReceiveTiming、totalFinishTiming、 <br>redirectTiming与响应结构体response的performanceTiming字段中同名项的取值相同； <br>responseHeaderTiming、responseBodyTiming、 <br>totalTiming在回调时由Network Kit自行计时，仅当请求发起时已存在启用的响应拦截器时才有意义； <br>未在请求发起时启用响应拦截器时为0。<br>
- 该接口只能在拦截器处理函数回调所在线程内同步调用，在回调内另起新线程或 <br>异步调用该接口会导致入参response指针为空，返回401错误码。

<!--Device-int32_t OH_Http_GetResponsePerformanceTimingInfo(const struct OH_Http_Interceptor_Response *response, OH_Http_PerformanceTimingInfo *timingInfo)--><!--Device-int32_t OH_Http_GetResponsePerformanceTimingInfo(const struct OH_Http_Interceptor_Response *response, OH_Http_PerformanceTimingInfo *timingInfo)-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Http_Interceptor_Response](capi-netstack-oh-http-interceptor-response.md) \*response | [in] 拦截器处理函数回调中传入的HTTP响应，指向 [OH_Http_Interceptor_Response](capi-netstack-oh-http-interceptor-response.md)结构体的指针，不能为NULL。该指针由Network Kit持有， 仅在回调函数内部有效，回调返回后失效，调用方不得释放。 |
| [OH_Http_PerformanceTimingInfo](capi-netstack-oh-http-performancetiminginfo.md) \*timingInfo | [out] 指向用于接收性能时间信息的 [OH_Http_PerformanceTimingInfo](capi-netstack-oh-http-performancetiminginfo.md)结构体的指针，不能为NULL。调用前无需初始化， 调用成功时会填充各字段，调用失败时结构体保持不变。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>返回值为0表示执行成功。</li> <li>返回值为401表示参数错误（如指针为NULL，不在拦截器处理函数回调中调用，或响应并非由Network Kit创建，或response入参中的性能时间信息不可用）。详细错误码请参考[OH_HTTP_RESULT_OK](capi-net-http-type-h.md#http_errcode)和[OH_HTTP_PARAMETER_ERROR](capi-net-http-type-h.md#http_errcode)。</li></ul> |

### OH_Http_GetResponseConnectionExtraInfo()

```c
int32_t OH_Http_GetResponseConnectionExtraInfo(const struct OH_Http_Interceptor_Response *response, OH_Http_ConnectionExtraInfo *info)
```

**描述：**

获取拦截器处理函数回调中HTTP响应的扩展连接信息。<br>

- 该接口仅支持在响应阶段（OH_STAGE_RESPONSE）拦截器回调中调用，且response必须为回调传入的响应指针。 <br>response由Network Kit持有，仅在回调函数内部有效，回调返回后失效，调用方不得释放。<br>
- 调用前无需初始化info，调用成功时会填充各字段；调用失败时info保持不变。<br>
- 该接口只能在拦截器处理函数回调所在线程内同步调用，在回调内另起新线程或 <br>异步调用该接口会导致入参response指针为空，返回401错误码。<br>
- 对于明文HTTP连接，info中的tlsVersion字段为 <br>[OH_HTTP_TLS_VERSION_DEFAULT](capi-http-interceptor-type-h.md#oh_http_tlsversion)，cipherSuite字段为空字符串。

<!--Device-int32_t OH_Http_GetResponseConnectionExtraInfo(const struct OH_Http_Interceptor_Response *response, OH_Http_ConnectionExtraInfo *info)--><!--Device-int32_t OH_Http_GetResponseConnectionExtraInfo(const struct OH_Http_Interceptor_Response *response, OH_Http_ConnectionExtraInfo *info)-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct OH_Http_Interceptor_Response](capi-netstack-oh-http-interceptor-response.md) \*response | [in] 拦截器处理函数回调中传入的HTTP响应，指向 [OH_Http_Interceptor_Response](capi-netstack-oh-http-interceptor-response.md)结构体的指针，不能为NULL。该指针由Network Kit持有， 仅在回调函数内部有效，回调返回后失效，调用方不得释放。 |
| [OH_Http_ConnectionExtraInfo](capi-netstack-oh-http-connectionextrainfo.md) \*info | [out] 指向用于接收连接信息的 [OH_Http_ConnectionExtraInfo](capi-netstack-oh-http-connectionextrainfo.md)结构体的指针，不能为NULL。调用前无需初始化， 调用成功时会填充各字段，调用失败时结构体保持不变。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>返回值为0表示执行成功。</li> <li>返回值为401表示参数错误（如指针为NULL，不在拦截器处理函数回调中调用，或响应并非由Network Kit创建，或连接信息不可用）。详细错误码请参考[OH_HTTP_RESULT_OK](capi-net-http-type-h.md#http_errcode)和[OH_HTTP_PARAMETER_ERROR](capi-net-http-type-h.md#http_errcode)。</li></ul> |


