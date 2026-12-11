# http_interceptor.h

## Overview

Defines the APIs of the HTTP global interceptor module. With interceptors, you can monitor HTTP mobile data and implement the logging feature.

**Library**: libhttp_interceptor.so

**System capability**: SystemCapability.Communication.NetStack

**Since**: 24

**Related module**: [netstack](capi-network-kit-netstack.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [int32_t OH_Http_AddReadOnlyInterceptor(struct OH_Http_Interceptor \*interceptor)](#oh_http_addreadonlyinterceptor) | Adds a global read-only HTTP interceptor. |
| [int32_t OH_Http_AddWritableInterceptor(struct OH_Http_Interceptor \*interceptor)](#oh_http_addwritableinterceptor) | add a writable http global interceptor for HTTP requests. |
| [int32_t OH_Http_RemoveInterceptor(struct OH_Http_Interceptor \*interceptor)](#oh_http_removeinterceptor) | Removes a specified global HTTP interceptor. |
| [int32_t OH_Http_RemoveAllInterceptors(int32_t groupId)](#oh_http_removeallinterceptors) | Removes all HTTP interceptors of a specified group ID. |
| [int32_t OH_Http_StartAllInterceptors(int32_t groupId)](#oh_http_startallinterceptors) | Enables all HTTP interceptors of a specified group ID. |
| [int32_t OH_Http_StopAllInterceptors(int32_t groupId)](#oh_http_stopallinterceptors) | Disables all HTTP interceptors of a specified group ID. |
| [int32_t OH_Http_GetResponsePerformanceTimingInfo(const struct OH_Http_Interceptor_Response \*response, struct OH_Http_PerformanceTimingInfo \*timingInfo)](#oh_http_getresponseperformancetiminginfo) | Gets the complete performance time information of the HTTP response in the interceptor processing function callback.<br> <br>-This interface can be invoked only in the callback of the interceptor in the response phase(OH_STAGE_RESPONSE), and the response must be the response pointer transferred in the callback. <br>response is held by the network kit and is valid only in the callback function. After the callback function is returned, the response is invalid and cannot be released by the caller. <br>- TimingInfo does not need to be initialized before invoking the interface. When the interface is successfully invoked, all fields are filled. If the interface fails to be invoked, the timingInfo remains unchanged. <br>- dnsTiming, tcpTiming, tlsTiming, firstSendTiming, firstReceiveTiming, totalFinishTiming, <br>redirectTiming is the same as the value of the performanceTiming field in the response structure. <br>responseHeaderTiming, responseBodyTiming, <br>totalTiming is timed by the Network Kit during callback. This parameter is valid only when an enabled response interceptor exists when the request is initiated. <br>The value is 0 when the response interceptor is not enabled when the request is initiated. <br>- This interface can only be invoked synchronously in the thread where the interceptor processing function callback is located. A new thread is started in the callback or <br>Invoke this interface asynchronously. As a result, the input parameter response pointer is null, and error code 401 is returned.<br> * |
| [int32_t OH_Http_GetResponseConnectionExtraInfo(const struct OH_Http_Interceptor_Response \*response, struct OH_Http_ConnectionExtraInfo \*info)](#oh_http_getresponseconnectionextrainfo) | Obtains the extended connection information of the HTTP response in the interceptor processing function callback.<br> <br>-This interface can be invoked only in the callback of the interceptor in the response phase(OH_STAGE_RESPONSE), and the response must be the response pointer transferred in the callback. <br>response is held by the network kit and is valid only in the callback function. After the callback function is returned, the response is invalid and cannot be released by the caller. <br>- The info does not need to be initialized before the invoking. When the invoking is successful, the fields are filled. The info remains unchanged when the call fails. <br>- This interface can only be invoked synchronously in the thread where the interceptor processing function callback is located. A new thread is started in the callback or <br>Invoke this interface asynchronously. As a result, the input parameter response pointer is null, and error code 401 is returned. <br>- For plaintext HTTP connections, the tlsVersion field in info is <br>[OH_HTTP_TLS_VERSION_DEFAULT](capi-http-interceptor-type-h.md#oh_http_tlsversion): The cipherSuite field is an empty string.<br> * |

## Function description

### OH_Http_AddReadOnlyInterceptor()

```c
int32_t OH_Http_AddReadOnlyInterceptor(struct OH_Http_Interceptor *interceptor)
```

**Description**

Adds a global read-only HTTP interceptor.

> **Note**:
>
> The interceptor remains active until it is explicitly removed by the developer. you must call [OH_Http_RemoveInterceptor](capi-http-interceptor-h.md#oh_http_removeinterceptor) to release a specific interceptor or [OH_Http_RemoveAllInterceptors](capi-http-interceptor-h.md#oh_http_removeallinterceptors) to release a group of interceptors.

<!--Device-int32_t OH_Http_AddReadOnlyInterceptor(struct OH_Http_Interceptor *interceptor)--><!--Device-int32_t OH_Http_AddReadOnlyInterceptor(struct OH_Http_Interceptor *interceptor)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Required permission**: ohos.permission.INTERNET

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct OH_Http_Interceptor](capi-netstack-oh-http-interceptor.md) \*interceptor | Http global interceptor configuration, Pointer to [OH_Http_Interceptor](capi-netstack-oh-http-interceptor.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | [OH_HTTP_RESULT_OK](capi-net-http-type-h.md#http_errcode) 0 -if the operation is successful. [OH_HTTP_PERMISSION_DENIED](capi-net-http-type-h.md#http_errcode) 201 -if permission is denied. |

### OH_Http_AddWritableInterceptor()

```c
int32_t OH_Http_AddWritableInterceptor(struct OH_Http_Interceptor *interceptor)
```

**Description**

add a writable http global interceptor for HTTP requests.

> **Note**:
>
> The interceptor remains active until it is explicitly removed by the developer. you must call [OH_Http_RemoveInterceptor](capi-http-interceptor-h.md#oh_http_removeinterceptor) to release a specific interceptor or [OH_Http_RemoveAllInterceptors](capi-http-interceptor-h.md#oh_http_removeallinterceptors) to release a group of interceptors.

<!--Device-int32_t OH_Http_AddWritableInterceptor(struct OH_Http_Interceptor *interceptor)--><!--Device-int32_t OH_Http_AddWritableInterceptor(struct OH_Http_Interceptor *interceptor)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Required permission**: ohos.permission.INTERNET

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct OH_Http_Interceptor](capi-netstack-oh-http-interceptor.md) \*interceptor | Http global interceptor configuration, Pointer to [OH_Http_Interceptor](capi-netstack-oh-http-interceptor.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | [OH_HTTP_RESULT_OK](capi-net-http-type-h.md#http_errcode) 0 -if the operation is successful. [OH_HTTP_PERMISSION_DENIED](capi-net-http-type-h.md#http_errcode) 201 -if permission is denied. |

### OH_Http_RemoveInterceptor()

```c
int32_t OH_Http_RemoveInterceptor(struct OH_Http_Interceptor *interceptor)
```

**Description**

Removes a specified global HTTP interceptor.

<!--Device-int32_t OH_Http_RemoveInterceptor(struct OH_Http_Interceptor *interceptor)--><!--Device-int32_t OH_Http_RemoveInterceptor(struct OH_Http_Interceptor *interceptor)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Required permission**: ohos.permission.INTERNET

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct OH_Http_Interceptor](capi-netstack-oh-http-interceptor.md) \*interceptor | Http global interceptor configuration, Pointer to [OH_Http_Interceptor](capi-netstack-oh-http-interceptor.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | [OH_HTTP_RESULT_OK](capi-net-http-type-h.md#http_errcode) 0 -if the operation is successful. [OH_HTTP_PERMISSION_DENIED](capi-net-http-type-h.md#http_errcode) 201 -if permission is denied. |

### OH_Http_RemoveAllInterceptors()

```c
int32_t OH_Http_RemoveAllInterceptors(int32_t groupId)
```

**Description**

Removes all HTTP interceptors of a specified group ID.

> **Note**:
>
> The groupId is allocated and managed by the application itself when creating interceptors. If multiple modules within the application need to use interceptors, the application must properly allocate and manage groupId to avoid conflicts. Conflicts in groupId between internal modules may lead to accidental deletion of interceptors when calling this function.

<!--Device-int32_t OH_Http_RemoveAllInterceptors(int32_t groupId)--><!--Device-int32_t OH_Http_RemoveAllInterceptors(int32_t groupId)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Required permission**: ohos.permission.INTERNET

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| int32_t groupId | http global interceptor group id |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | [OH_HTTP_RESULT_OK](capi-net-http-type-h.md#http_errcode) 0 -if the operation is successful. [OH_HTTP_PERMISSION_DENIED](capi-net-http-type-h.md#http_errcode) 201 -if permission is denied. |

### OH_Http_StartAllInterceptors()

```c
int32_t OH_Http_StartAllInterceptors(int32_t groupId)
```

**Description**

Enables all HTTP interceptors of a specified group ID.

<!--Device-int32_t OH_Http_StartAllInterceptors(int32_t groupId)--><!--Device-int32_t OH_Http_StartAllInterceptors(int32_t groupId)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Required permission**: ohos.permission.INTERNET

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| int32_t groupId | http global interceptor group id |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | [OH_HTTP_RESULT_OK](capi-net-http-type-h.md#http_errcode) 0 -if the operation is successful. [OH_HTTP_PERMISSION_DENIED](capi-net-http-type-h.md#http_errcode) 201 -if permission is denied. |

### OH_Http_StopAllInterceptors()

```c
int32_t OH_Http_StopAllInterceptors(int32_t groupId)
```

**Description**

Disables all HTTP interceptors of a specified group ID.

<!--Device-int32_t OH_Http_StopAllInterceptors(int32_t groupId)--><!--Device-int32_t OH_Http_StopAllInterceptors(int32_t groupId)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Required permission**: ohos.permission.INTERNET

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| int32_t groupId | http global interceptor group id |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | [OH_HTTP_RESULT_OK](capi-net-http-type-h.md#http_errcode) 0 -if the operation is successful. [OH_HTTP_PERMISSION_DENIED](capi-net-http-type-h.md#http_errcode) 201 -if permission is denied. |

### OH_Http_GetResponsePerformanceTimingInfo()

```c
int32_t OH_Http_GetResponsePerformanceTimingInfo(const struct OH_Http_Interceptor_Response *response, struct OH_Http_PerformanceTimingInfo *timingInfo)
```

**Description**

Gets the complete performance time information of the HTTP response in the interceptor processing function callback.<br>-This interface can be invoked only in the callback of the interceptor in the response phase(OH_STAGE_RESPONSE), and the response must be the response pointer transferred in the callback. <br>response is held by the network kit and is valid only in the callback function. After the callback function is returned, the response is invalid and cannot be released by the caller.<br>

- TimingInfo does not need to be initialized before invoking the interface. When the interface is successfully invoked, all fields are filled. If the interface fails to be invoked, the timingInfo remains unchanged.<br>
- dnsTiming, tcpTiming, tlsTiming, firstSendTiming, firstReceiveTiming, totalFinishTiming, <br>redirectTiming is the same as the value of the performanceTiming field in the response structure. <br>responseHeaderTiming, responseBodyTiming, <br>totalTiming is timed by the Network Kit during callback. This parameter is valid only when an enabled response interceptor exists when the request is initiated. <br>The value is 0 when the response interceptor is not enabled when the request is initiated.<br>
- This interface can only be invoked synchronously in the thread where the interceptor processing function callback is located. A new thread is started in the callback or <br>Invoke this interface asynchronously. As a result, the input parameter response pointer is null, and error code 401 is returned.<br> *

<!--Device-int32_t OH_Http_GetResponsePerformanceTimingInfo(const struct OH_Http_Interceptor_Response *response, struct OH_Http_PerformanceTimingInfo *timingInfo)--><!--Device-int32_t OH_Http_GetResponsePerformanceTimingInfo(const struct OH_Http_Interceptor_Response *response, struct OH_Http_PerformanceTimingInfo *timingInfo)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Http_Interceptor_Response](capi-netstack-oh-http-interceptor-response.md) \*response | [in] Pointer to the [OH_Http_Interceptor_Response](capi-netstack-oh-http-interceptor-response.md) structure for the HTTP response transferred by the interceptor in function callback. The value cannot be NULL. This pointer is held by the network kit and is valid only in the callback function. After the callback function is returned, it becomes invalid and cannot be released by the caller. |
| [struct OH_Http_PerformanceTimingInfo](capi-netstack-oh-http-performancetiminginfo.md) \*timingInfo | [out] Pointer to the [OH_Http_PerformanceTimingInfo](capi-netstack-oh-http-performancetiminginfo.md) structure for receiving performance time information. The value cannot be NULL. You do not need to initialize the parameters before invoking the interface. If the interface is successfully invoked, the fields are filled in. If the interface fails to be invoked, the structure remains unchanged. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>If the return value is 0, the execution is successful. </li> <li>If the return value is 401, it indicates that the parameter is incorrect. For example, if the pointer is NULL, it is not invoked in the callback of the interceptor processing function, The response is not created by the network kit, or the performance time information in the input parameter of the response is unavailable. For details about the error codes, see [OH_HTTP_RESULT_OK](capi-net-http-type-h.md#http_errcode) and [OH_HTTP_PARAMETER_ERROR](capi-net-http-type-h.md#http_errcode). </li></ul> |

### OH_Http_GetResponseConnectionExtraInfo()

```c
int32_t OH_Http_GetResponseConnectionExtraInfo(const struct OH_Http_Interceptor_Response *response, struct OH_Http_ConnectionExtraInfo *info)
```

**Description**

Obtains the extended connection information of the HTTP response in the interceptor processing function callback.<br>-This interface can be invoked only in the callback of the interceptor in the response phase(OH_STAGE_RESPONSE), and the response must be the response pointer transferred in the callback. <br>response is held by the network kit and is valid only in the callback function. After the callback function is returned, the response is invalid and cannot be released by the caller.<br>

- The info does not need to be initialized before the invoking. When the invoking is successful, the fields are filled. The info remains unchanged when the call fails.<br>
- This interface can only be invoked synchronously in the thread where the interceptor processing function callback is located. A new thread is started in the callback or <br>Invoke this interface asynchronously. As a result, the input parameter response pointer is null, and error code 401 is returned.<br>
- For plaintext HTTP connections, the tlsVersion field in info is <br>[OH_HTTP_TLS_VERSION_DEFAULT](capi-http-interceptor-type-h.md#oh_http_tlsversion): The cipherSuite field is an empty string.<br> *

<!--Device-int32_t OH_Http_GetResponseConnectionExtraInfo(const struct OH_Http_Interceptor_Response *response, struct OH_Http_ConnectionExtraInfo *info)--><!--Device-int32_t OH_Http_GetResponseConnectionExtraInfo(const struct OH_Http_Interceptor_Response *response, struct OH_Http_ConnectionExtraInfo *info)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const struct OH_Http_Interceptor_Response](capi-netstack-oh-http-interceptor-response.md) \*response | [in] Pointer to the [OH_Http_Interceptor_Response](capi-netstack-oh-http-interceptor-response.md) structure for the HTTP response transferred by the interceptor in function callback. The value cannot be NULL. This pointer is held by the network kit and is valid only in the callback function. After the callback function is returned, it becomes invalid and cannot be released by the caller. |
| [struct OH_Http_ConnectionExtraInfo](capi-netstack-oh-http-connectionextrainfo.md) \*info | [out] Pointer to the [OH_Http_ConnectionExtraInfo](capi-netstack-oh-http-connectionextrainfo.md) structure for receiving connection information. The value cannot be NULL. You do not need to initialize the parameters before invoking the interface. If the interface is successfully invoked, the fields are filled in. If the interface fails to be invoked, the structure remains unchanged. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>If the return value is 0, the execution is successful. </li> <li>If the return value is 401, it indicates that the parameter is incorrect. For example, if the pointer is NULL, it is not invoked in the callback of the interceptor processing function, or the response was not created by the Network Kit, or the connection information is not available). For details about error codes, see. [OH_HTTP_RESULT_OK](capi-net-http-type-h.md#http_errcode) and [OH_HTTP_PARAMETER_ERROR](capi-net-http-type-h.md#http_errcode). </li></ul> |


